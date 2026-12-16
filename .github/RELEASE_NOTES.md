# EAD Enterprise Suite MCP v2.2.0

Dossier certification waits for its result over MCP, and the n8n connector loses a field
that never worked. **For the MCP server there is nothing to do**: the same 97 tools, the
same variables, the same Docker image and commands.

## Changed in the MCP server

**Certifying a dossier waits for the result.** `dossier_certify` and
`dossier_group_certify` used to return as soon as the platform accepted the call, and the
agent had to poll `dossier_get`. They now wait up to 45 seconds and return CERTIFIED, or
an error if the dossier went back to DRAFT. When the time runs out, the result says what
was last seen (CERTIFYING, or UNKNOWN) and the certification carries on. A client that
supports MCP Tasks gets them as tasks; any other client gets the outcome as the call's
own answer. After a server error from `dossier_group_certify`'s call, the tool checks
whether the dossier was created and says so, instead of advising a retry.

**Their descriptions tell a refused call from an outcome that is not known yet**, and say
what to do in each case.

**`dossier_group_certify` no longer says that `modelId` is required.** Without it the
deployment's default template is used, and the call is refused with 403 only if that
template lacks the requested language. The repository's API skill for Claude Code
(`gocertius-suite-api`) carries the same correction and is now 1.2.1.

## Changed in the n8n connector

**The File URL field is gone** from **Evidence → Create** and **Signature → Signature
Request Add Document**. Its description said the file would be downloaded and uploaded
for you. That is what the MCP server does, in its own code; the node sent the URL to the
API, which ignored it. The evidence or the document was registered and never received
its file, and a signature document left that way stays PENDING and blocks the activation.
To upload the file, PUT its exact bytes to the presigned URL the operation returns
(`uploadFileUrl`, or `URL` for a signature document) with an HTTP Request node, with the
header `x-amz-checksum-sha256` set to the base64 of the file's raw SHA-256 digest.

**Operations are named by their action under their resource.** Under Case File, "Create
Case File" is now "Create"; the same goes for Dossier, Dossier Evidence, Evidence, Identity Verification and Use Case, and "Login Session" is now
"Login". The actions list you see when adding a node keeps the full name ("Create case
file"), and saved workflows are not affected.

**Certify and Certify Dossier Group return at once, as before.** Only the MCP server
waits for the certificate. Their descriptions now say how to read the result: get the
dossier until its status is CERTIFIED (DRAFT means the certification failed).

**Certify Dossier Group no longer says that Model ID is required.** Without it the
deployment's default template is used, and the call is refused (403) only if that
template lacks the language.

**No description sends you to something the connector does not have.** Several texts
recommended a tool of the MCP server that is not an operation of the node; they now say
what to do in n8n.

**The icon follows n8n's light and dark themes.**

## Upgrading the n8n connector

<!-- N8N_UPGRADE -->
### From 2.1.2

**Your credential does not change, and your workflows keep working.** One thing to check:

**The File URL field is gone** from **Evidence → Create** and **Signature → Signature
Request Add Document**. It never uploaded anything: the API ignored it, so the evidence
or the document was registered without its file, and a signature document left that way
stays PENDING and blocks the activation. If one of your workflows filled it in, the step
still runs and the value is no longer sent. Add an HTTP Request node after it that PUTs
the file's exact bytes to the URL the operation returns (`uploadFileUrl`, or `URL` for a
signature document), with the header `x-amz-checksum-sha256` set to the base64 of the
file's raw SHA-256 digest.

**Operations are named by their action under their resource**: under Case File, "Create
Case File" is now "Create", and the same for Dossier, Dossier Evidence, Evidence, Identity Verification and Use Case; "Login Session" is now "Login".
Nothing to change in your workflows.

**Certify and Certify Dossier Group return as soon as the platform accepts the call**, as
before: to know the result, get the dossier until its status is CERTIFIED (DRAFT means
the certification failed).

**Certify Dossier Group works without Model ID**: the deployment's default template is
used, and the call is refused (403) only if that template lacks the language. The field
used to say "403 without it".

Some descriptions were reworded, and the icon follows the light and dark themes.

### From 2.1.1

**Check your Evidence nodes if you never chose their operation.** n8n does not store a
field you leave at the value it came with, so a node saved that way runs whatever the
installed version preselects. For **Evidence** that was **Complete Large Evidence
Upload** in 2.0.0 and, by accident, **Cancel Large Evidence Upload** in 2.1.0 and 2.1.1.
From 2.1.2:

| Node | Preselects |
|---|---|
| One you add from now on | **Create Evidence** |
| One already in a workflow | **Complete Large Evidence Upload**, as in 2.0.0 |

You have something to do only if you added an Evidence node on 2.1.0 or 2.1.1, wanted
**Cancel Large Evidence Upload** and left the operation as it came: open the node, choose
the operation again and save. A node set to any other operation is not affected.

**The node has two versions and n8n chooses between them for you**: a node already in
one of your workflows stays on version 1, and a node you add from now on is version 2.
The difference is five operations that version 1 has and version 2 does not offer:
**Case File → Delete Case File**, the three of **Identity Verification**, and
**Evidence → Initiate Large Evidence Upload**.

If one of your workflows had one of them, 2.1.0 and 2.1.1 showed the node as invalid.
From 2.1.2 it is valid again. What the operations do has not changed since 2.0.0 — see
"From 2.0.x" below.

**Session → Login Session works.** Since 2.0.0 it stopped with "Authorization failed -
please check your credentials" even with a valid credential. It now returns your user ID
and when your session expires. You do not need it to sign in: every operation does that
by itself.

A few descriptions were reworded, and the documentation links on the node and on the
credential now open this README.

### From 2.1.0

**Nothing to do.** JSON fields you type into the node — list filter, order and page,
signature coordinates, the evidence IDs of a dossier, bulk receivers or participants —
now reach the API as JSON; in 2.1.0 a typed value was refused. Values written as
expressions keep working as before.

### From 2.0.x

**Nothing to do for your credential.**

**90 operations, up from 82.** New: get an evidence group; update and delete evidences
and evidence groups; an evidence download URL; update a case file; and, for signatures,
the signed-document URL, the certificate package URL, list requests, resend the
invitations and close a request.

**Five operations are no longer offered on new nodes.** EAD Enterprise Suite refuses the
first four to User Key credentials, which is the only kind this connector has used since
2.0.0, so they could not succeed. The fifth could start an upload that nothing in n8n
can finish. A node you already saved with one of them keeps the operation, and it
behaves as it did in 2.0.0.

| Operation | Instead |
|---|---|
| **Case File → Delete Case File** | Delete the case file in the EAD Enterprise Suite web app. |
| The whole **Identity Verification** resource (its three operations) | The EAD Enterprise Suite web app. |
| **Evidence → Initiate Large Evidence Upload** | Large evidence uploads cannot be started from n8n: use the EAD Enterprise Suite web app. |

**Not in the connector, by design:** the large-file upload and the one-call signature
helper (both take a file, which this connector does not handle) and the two one-call
notification helpers. For signatures and notifications, chain the individual steps
instead — every one of them is present.

### From 1.x

Everything below changed in 2.0.0. Read it as well if you are upgrading from 1.x.

**If you already sign in with a User Key, there is nothing to do for your credential.**
The credential type has not changed — it keeps its name, and the **API Base URL** and
**User Key** fields keep theirs along with the values you already stored.

**If you sign in with an e-mail and password, that pair is gone.** Password sign-in now
requires 2FA / biometric verification, which cannot complete in an unattended workflow,
so no version of this connector can keep it working. Open the **EAD Enterprise Suite
API** credential, fill in **User Key**, and save. Editing the credential in place is
enough: you do not need to delete it, and you do not need to touch the nodes that use
it. Both fields are required:

| Field | Value |
|---|---|
| **API Base URL** | The EAD Enterprise Suite API root you connect to. |
| **User Key** | Your long-lived user key. Replaces the e-mail/password pair. |

**Two operations changed target, and both lost their Document Id input.** This one is
not fixed by updating the credential — any saved workflow using either operation has
to be re-pointed by hand:

| Operation | Now lists | Use instead, for the old behaviour |
|---|---|---|
| **Signature Document List** | the documents of a signature request | **Signature Document Signatory List** |
| **Signature Participant List** | the participants of a signature request | **Signature Document Observer List** |

The **Document Id** field is gone from both. The two replacements still take it.

**Signature Participant Create hands back a different field.** The call answers 201 with
no body, so the connector injects the id you supplied into the output item. It used to
inject it as `signatoryId` whatever Role you had selected — which was only ever true for
a signatory. It now injects `participantId` for every role, and adds the role-specific
name on top:

| Role you select | Fields on the output item |
|---|---|
| **Signatory** | `participantId` and `signatoryId` |
| **Validator** | `participantId` and `validatorId` |
| **Observer** | `participantId` |

A saved workflow that reads `$json.signatoryId` after creating a **Signatory** is
unaffected. One that reads it after creating a **Validator** or an **Observer** now
reads nothing: re-point it at `$json.participantId`, or at `$json.validatorId` for a
validator.
<!-- /N8N_UPGRADE -->
