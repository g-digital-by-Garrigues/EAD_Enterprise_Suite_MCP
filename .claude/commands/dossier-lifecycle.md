# Dossier Lifecycle (EAD Enterprise Suite)

Create "Certificados de evidencia" — a certificate (PDF) that bundles one or more evidence items from any case file.

## Two creation modes

| Mode | Tool | Evidences | When to use |
|---|---|---|---|
| **Express** | `dossier_group_certify` | All from ONE evidence group | Single group, one step |
| **Full** | `dossier_create` → `dossier_evidence_link` → `dossier_certify` | Any subset from any groups | Multiple groups or specific selection |

## Full flow (multi-group)

1. **List templates**
   - `dossier_template_list()` — returns available templates; note `id` and any required `schema` fields

2. **Create a DRAFT dossier**
   - `dossier_create` with a generated UUID `id`, `caseFileId`, `name`, `language`, `validityFrom`, `validityTo`, `dossierTemplateId`
   - Optional: `filledFields` for template-required fields, `password` + `confirmPassword` for password-protected certificates, `embeddedEvidences` (see "Embedding the evidence files" below)
   - Dossier starts in `DRAFT` status

3. **Update metadata (optional)**
   - `dossier_update` with `caseFileId`, `dossierId`, and any fields to change
   - Only allowed while the dossier is in `DRAFT`

4. **Browse linkable evidences (optional)**
   - `dossier_evidence_list_to_link` with `caseFileId` and `dossierId`
   - Returns the `COMPLETED` evidences you can link, whatever their group's status; already-linked ones come back flagged `linked`; can filter on `relevant`

5. **Link evidences**
   - `dossier_evidence_link` with `caseFileId`, `dossierId`, `caseFileToLinkId` (same as `caseFileId` when evidences are in the same case file), and `ids` (array of evidence UUIDs)
   - Can be called multiple times for different batches
   - Linking checks only that the ids belong to the case file. The group does not have to be sealed (an evidence can be `COMPLETED` while its group is still `OPEN`), but sealing it first is advised

6. **Preview (optional)**
   - `dossier_preview` with `caseFileId` and `dossierId`
   - Returns an HTML preview of the Certificado de evidencia before certifying

7. **Certify**
   - `dossier_certify` with `caseFileId` and `dossierId`
   - Answers 409 when no evidence is linked, when any linked evidence is not `COMPLETED`, or when there are more than the platform's maximum
   - Status: `DRAFT` → `CERTIFYING` → `CERTIFIED`, or back to `DRAFT` if certification fails
   - The call waits for the outcome, up to 45 s, and returns it: `status: CERTIFIED` means done; an error saying the dossier is back in `DRAFT` means it failed, and `dossier_certify` can be called again; any other error means the call was refused: fix the cause before calling it again
   - If the result says `status: CERTIFYING` (or `UNKNOWN`: the status could not be read), the outcome was not known when the wait ended: poll `dossier_get` until `CERTIFIED` (back at `DRAFT` = it failed) and do not certify again meanwhile

## Express flow (single group)

```
dossier_group_certify
  id=<uuid>  caseFileId=<cf-id>  evidenceGroupId=<group-id>
  name="..."  language=es_ES  modelId=<template-id>   ← pass one here: an editable template from dossier_template_list (without it the default template is used: 403 if that one lacks the language)
  [evidenceIds=["uuid1","uuid2"]]   ← optional: filter specific evidences within the group
```

It creates the dossier under the `id` you give (the API returns no body: that `id` is the `dossierId`) and certifies it. Like `dossier_certify`, the call waits for the outcome, up to 45 s, and returns it:
- `status: CERTIFIED` means done: `dossier_document_url` for the PDF
- an error saying the dossier is back in `DRAFT` means certification failed. The dossier exists, so certify it again with `dossier_certify` (`dossierId` = that `id`), not with this tool
- `status: CERTIFYING` (or `UNKNOWN`: the status could not be read) means the outcome was not known when the wait ended: poll `dossier_get` until `CERTIFIED` (back at `DRAFT` = it failed) and do not call it again meanwhile
- any other error means the call was refused, and nothing was created (it is one transaction): fix the cause and call it again with the same `id` (a new one would make a second dossier if the call did go through). The exception is an error that says a dossier with that `id` exists, after a 5xx: then follow that dossier with `dossier_get`, and give a new `id` for a new dossier

Use each `id` once. Repeating the identical call while it runs, or after it ended `CERTIFIED`, returns the same task or result for five minutes from the first call; any other second call with the same `id` fails, because the dossier already exists.

**It certifies only `COMPLETED` evidences.** Any other — still processing, or an id not in the group — is left out **without an error**; it answers 409 only when no `COMPLETED` evidence remains. Wait until every evidence is `COMPLETED` (`evidence_get` / `evidence_list`) before calling it.

On EAD Enterprise Suite the express certificate embeds the evidence files as attachments.

**Without `evidenceIds` it certifies only the group's relevant evidences.** Evidences created through the API start with `relevant: true`, so by default that is the whole group. To leave one out, set `relevant: false` on it with `evidence_update`, or pass `evidenceIds` (see `/evidence-lifecycle`, "Maintain evidences and groups").

## Embedding the evidence files (`embeddedEvidences`)

`dossier_create` and `dossier_update` take an optional `embeddedEvidences`. Default `false`: the evidence files are not embedded. `true` embeds the evidence files linked to the dossier as attachments inside the dossier certificate PDF. Set it on `dossier_create`, or change it with `dossier_update` while the dossier is still `DRAFT`.

## After certification

Once status is `CERTIFIED`, these operations are available:

| Action | Tool | Notes |
|---|---|---|
| Download PDF | `dossier_document_url` | Returns a presigned URL for the certified PDF |
| Download ZIP | `dossier_package_url` | Returns a presigned URL for ZIP (PDF + evidence files) |
| Manage visibility | `dossier_visibility` | Toggle public access to the certificate. Anyone who asked for its withdrawal is emailed the answer |
| Delete certificate | `dossier_delete` | Permanent — cannot be undone. Anyone who asked for its withdrawal is emailed |

## Linked evidence management

After linking, inspect or remove linked evidences:

- `dossier_evidence_list` — list all evidences linked to the dossier
- `dossier_evidence_get` — get details of a specific linked evidence
- `dossier_evidence_delete` — unlink a specific evidence (only in `DRAFT`)

## Example — full flow

```
dossier_template_list()
  → pick template id

dossier_create
  id=<uuid>  caseFileId=<cf-id>
  name="Certificado contrato 2026"  language=es_ES
  validityFrom=2026-01-01  validityTo=2027-01-01
  dossierTemplateId=<template-id>

dossier_evidence_link
  caseFileId=<cf-id>  dossierId=<uuid>  caseFileToLinkId=<cf-id>
  ids=["ev-1","ev-2","ev-3"]

dossier_certify
  caseFileId=<cf-id>  dossierId=<uuid>
  → status=CERTIFIED (status=CERTIFYING or UNKNOWN = not known yet: poll dossier_get; an error = failed, back in DRAFT)

dossier_list  caseFileId=<cf-id>
  → expect status=CERTIFIED

dossier_document_url  caseFileId=<cf-id>  dossierId=<uuid>
  → presigned PDF download URL
```

## Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Call `dossier_certify` without linking evidences | 409 | Always call `dossier_evidence_link` before `dossier_certify` |
| Link evidences from an unsealed group | Allowed — linking checks only that the ids belong to the case file | Sealing the group first is advised; `dossier_certify` still needs every linked evidence `COMPLETED` (409 otherwise) |
| `dossier_group_certify` while an evidence is still processing | That evidence is left out, without an error | Wait until every evidence is `COMPLETED` (`evidence_get` / `evidence_list`) |
| Update dossier after certifying | Error | `dossier_update` only works in `DRAFT` |
| Call `dossier_group_certify` again with the same `id` | While it runs, or once it ended `CERTIFIED`, the identical call returns the first one's task or result (five minutes from the first call); any other fails, saying the dossier exists | Use each `id` once; after a failed certification use `dossier_certify` on that `id` |
| Missing `caseFileId` in link or certify | Empty network error | Both require `caseFileId` — always pass it explicitly |
| `validityFrom` after `validityTo` | Validation error | Ensure `validityFrom` is before `validityTo` |
