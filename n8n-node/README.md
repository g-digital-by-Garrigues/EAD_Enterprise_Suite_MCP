# EAD Enterprise Suite — n8n connector

**Digital Trust services for your n8n workflows and AI agents.** EAD Enterprise Suite is a 100% European platform that shields your business processes with legal validity: e-signature, certified notifications and certified evidence. Every step is a native n8n operation.

## What you can automate

- **E-signature.** Run a contract signing from start to finish, even in critical and highly confidential deals: simple, advanced or certificate-based signatures, all at once or in rounds, with validators who approve a document before it reaches the final signatory. Follow who has signed in real time and collect the signed documents with a certificate holding all the evidence of the process.
- **Certified notifications.** The digital alternative to registered mail. Send a notice by email, WhatsApp or SMS, to one recipient or to thousands, and prove its content, its sending and its delivery with a certificate for every recipient.
- **Certified evidence.** Deposit any critical file — an annex, source code, a data room, logs — and prove that it existed and has not changed since.
- **Dossiers.** Gather the evidence of a matter under a single certificate, ready to share.

Use the operations one by one in your own workflows, or hand the connector to an n8n AI Agent and let it run the whole process.

## Why EAD Enterprise Suite

- **Legal validity, not just a log.** Every step is accredited with qualified timestamps, regulated by the European eIDAS regulation, so you can stand behind a signature, a notice or a file if it is ever challenged.
- **A qualified provider behind it.** EAD Enterprise Suite is a product of [EADTrust](https://www.eadtrust.eu), a qualified trust service provider under eIDAS, designed by g-digital, the digital business of Garrigues.
- **Real European sovereignty.** European infrastructure designed for strict GDPR compliance, which protects your information from access requests coming from other jurisdictions.

[Discover EAD Enterprise Suite](https://www.eadtrust.eu/soluciones-legaltech/enterprise-suite/) and bring legal certainty into your automations.

## Install (self-hosted n8n)

```bash
npm install @g-digital/n8n-nodes-ead-enterprise-suite
```

Then restart n8n. The node will appear in the Nodes panel under "EAD Enterprise Suite".

## Using with n8n AI Agent

For AI-driven automation, configure an **n8n AI Agent node** with the following system prompt. It covers all lifecycle workflows: evidence creation, certified notifications, signature processes, dossier certification.

**→ Full system prompt and workflow guide:** [`docs/ai-agent-system-prompt.md`](./docs/ai-agent-system-prompt.md).

### Quick system prompt snippet

Paste this into your AI Agent node's **System Message**:

```
You are a Digital Trust assistant using the EAD Enterprise Suite n8n connector.
UUID generation: generate UUID v4 for all `id` fields you must supply.
IDs from responses: never invent path parameters — always use values returned by previous tool calls.
Async operations: after evidence_seal, dossier_certify, signature activation — poll the corresponding list/status tool until the terminal state is reached before proceeding.
File uploads: when a tool returns uploadFileUrl or url, PUT the file bytes there with a separate HTTP Request node before calling the next step.
See the full lifecycle guide at: https://github.com/g-digital-by-Garrigues/n8n-nodes-ead-enterprise-suite/blob/main/docs/ai-agent-system-prompt.md
```

## Operations

| Operation | Description |
|---|---|
| `evidence_create` | Registers a NEW evidence record in an evidence group. Requires: evidence_group_create → evidenceGroupId (a FILE group), case_file_create → caseFileId. Generate a UUID v4 for `ID`; compute the file's SHA-256 hex hash BEFORE calling. INTERNAL (default custodyType): the response returns uploadFileUrl, a presigned S3 URL that expires. PUT the exact bytes to it with header x-amz-checksum-sha256 set to the raw SHA-256 digest in base64 (not the hex), verify with evidence_get/evidence_list, and ONLY THEN call evidence_seal. If the URL expired or the upload failed, finish it with evidence_upload_url_create: do not register it again. EXTERNAL registers the hash only; use it only on purpose. WARNING: {code:'EvidenceCreateError'} can come back even when the evidence WAS persisted: check evidence_list before retrying, and never reuse an ID whose outcome is unknown. |
| `evidence_upload_url_create` | Finishes the upload of an evidence that is already registered and has no file yet: its uploadFileUrl expired, or the upload was cut short. Requires: the evidence's ID, evidenceGroupId and caseFileId, and the fileName and SHA-256 hex hash it was registered with (evidence_get shows them). Returns a new uploadFileUrl and its expiration: PUT the exact bytes there with header x-amz-checksum-sha256 = base64 of the same SHA-256. It does not change the registered hash: for another file, evidence_delete this one and register a new one. Then poll evidence_get until COMPLETED. A group left CLOSING because this file never arrived closes once it does. |
| `evidence_list` | Lists all evidence records in a specific evidence group. Requires: caseFileId and evidenceGroupId. Returns paginated list with IDs, titles, status, and timestamps. |
| `evidence_seal` | Seals (closes) an evidence group. Requires: caseFileId, evidenceGroupId, and EVERY evidence in the group COMPLETED: check evidence_list first. Sealed with one still IN_PROCESS, the group stays CLOSING until that one completes, and for ever if its file never arrives: finish it with evidence_upload_url_create, or evidence_delete it before sealing. Set evidencesCount to the number of evidences in the group. ASYNC: the group goes OPEN → CLOSING → CLOSED; poll evidence_group_list until CLOSED, then use dossier_group_certify or dossier_evidence_link. |
| `evidence_get` | Retrieves a specific evidence record. Requires: evidence_create → evidenceId, evidence_group_create → evidenceGroupId, case_file_create → caseFileId. Returns status (COMPLETED, IN_PROCESS or ERROR), hash, and tspTimestamp when certified. |
| `evidence_group_create` | Creates an evidence group inside a case file. Requires: case_file_create → caseFileId. Generate a UUID v4 for `ID`. Set evidenceType to FILE, for any file, images and videos included. Returns evidenceGroupId. One group can contain multiple evidence records. |
| `evidence_group_list` | Lists all evidence groups in a case file with their current status (OPEN, CLOSING, CLOSED). Use to find an existing group or check which groups are ready for sealing. Requires: caseFileId. |
| `evidence_group_get` | Reads one evidence group: name, description, type, status (OPEN, CLOSING or CLOSED), evidenceStats and who created it. Requires: case_file_create → caseFileId and evidence_group_create → evidenceGroupId, passed as ID. Use it to check whether a group is already sealed before linking it to a dossier or before trying evidence_group_delete. |
| `evidence_group_update` | Renames an evidence group or changes its description. Requires: case_file_create → caseFileId, evidence_group_create → evidenceGroupId passed as ID, and name (required even when unchanged); description is optional. Returns no body; confirm with evidence_group_get. |
| `evidence_group_delete` | Deletes (discards) an evidence group. Irreversible. The platform refuses it when the group is CLOSING or already discarded, when the group is OPEN and any of its evidences is COMPLETED, and when the group is CLOSED (sealed) and holds no evidence at all or any evidence other than capture-metadata records: in practice neither a sealed group with real evidence nor an empty sealed group can be deleted. When it succeeds, the group's evidences go with it. Requires: case_file_create → caseFileId and evidence_group_create → evidenceGroupId, passed as ID. Returns no body. |
| `evidence_download_url` | Returns a download URL for the file of one evidence, in the field downloadFileUrl. Requires: case_file_create → caseFileId, evidence_group_create → evidenceGroupId, and evidence_create → evidenceId passed as ID; the evidence must belong to that case file. Use it to hand the certified file back to your user. |
| `evidence_update` | Changes the title of one evidence, or its relevant flag. Evidences are created relevant (true); set relevant=false to leave one out of dossier_group_certify called without evidenceIds, which certifies only the group's relevant evidences. Requires: case_file_create → caseFileId, evidence_group_create → evidenceGroupId, and evidence_create → evidenceId passed as ID; title and relevant are both optional. Returns no body; confirm with evidence_get, which shows relevant. |
| `evidence_delete` | Deletes one evidence (a logical delete). Irreversible from this connector. The platform allows it only when the evidence is COMPLETED, is still waiting for its file (INTERNAL custody, bytes not uploaded yet), or a required timestamp ended in ERROR; it refuses while the evidence is being processed and when it is under, or entering, qualified archiving. Requires: case_file_create → caseFileId, evidence_group_create → evidenceGroupId, and evidence_create → evidenceId passed as ID. Returns no body. |
| `dossier_create` | Creates a DRAFT dossier, whose certificate (a PDF) covers the evidences you link to it. Requires: case_file_create → caseFileId. Generate a UUID v4 for `ID`: the API returns no body, so that `ID` IS the dossierId. Then link evidence with dossier_evidence_link (every linked evidence must be COMPLETED; the API does not require its group to be sealed, but sealing it first (evidence_seal) is advised) and certify with dossier_certify. For one evidence group, dossier_group_certify does all three in one call. |
| `dossier_update` | Updates the metadata of an existing dossier. Requires: dossier_create → dossierId, caseFileId. Only available while dossier is in DRAFT status. |
| `dossier_certify` | Certifies a DRAFT dossier, generating its certificate (403 if not DRAFT; also 403 if you are not the dossier's owner or lack the editor role on the case file). Requires: dossierId, caseFileId, and at least one evidence linked with dossier_evidence_link, all COMPLETED and no more than the platform's maximum, else 409. The dossier goes DRAFT → CERTIFYING → CERTIFIED within seconds, or back to DRAFT if certification fails. Read the result: status CERTIFIED means it is done, so download with dossier_document_url; an error saying the dossier is back in DRAFT means certification failed, and the call can be repeated; any other error means the call was refused: fix the cause before calling it again; any other answer means the outcome is not known yet, so poll dossier_get until CERTIFIED (DRAFT there means it failed) and do not certify again meanwhile. For one evidence group, dossier_group_certify creates and certifies in one call. |
| `dossier_list` | Lists all dossiers in a case file. Requires: caseFileId. Returns paginated list with IDs, names, status, and creation dates. Use to monitor certification progress — poll until status: CERTIFIED. |
| `dossier_list_by_user` | Lists every dossier belonging to a user, across all of their case files. Requires: userId (from session_login or profile_get). Use this when you do not know which case file a dossier is in; use dossier_list when you already have a caseFileId. Supports filter, order and page. Returns { data, meta.totalElements }. |
| `dossier_get` | Retrieves full details of a specific dossier including status, linked evidence, and download URLs. Requires: caseFileId and dossierId. |
| `dossier_template_list` | Lists available dossier templates. No prerequisites. Returns template IDs and their translations per language. Use the returned ID as dossierTemplateId in dossier_create. |
| `dossier_preview` | Returns an HTML preview URL of a dossier before certification. Requires: caseFileId and dossierId. |
| `dossier_document_url` | Returns the download URL for the certified dossier PDF. Requires: dossier_certify (CERTIFIED status), caseFileId, dossierId. |
| `dossier_package_url` | Returns the download URL for the full dossier package (PDF + evidence files). Requires: dossier_certify (CERTIFIED status), caseFileId, dossierId. |
| `dossier_visibility` | Updates the visibility (public/private) of a certified dossier. Anyone outside who has asked for the dossier to be withdrawn is emailed the answer: RECALLED accepts the request, ACCESSIBLE denies it. Requires: dossier_certify (CERTIFIED status), caseFileId, dossierId. |
| `dossier_delete` | Deletes a dossier. Available in DRAFT status (to discard before certification) or in CERTIFIED status (to permanently remove the certified dossier; anyone outside who had asked for its withdrawal is emailed that it was accepted). Irreversible. Requires: caseFileId and dossierId. |
| `dossier_group_certify` | Creates AND certifies a dossier from ONE evidence group in one call (express path). Requires: case_file_create → caseFileId, evidence_group_create → evidenceGroupId. Generate a UUID v4 for `ID`: the API returns no body, so that `ID` IS the dossierId. Without evidenceIds it certifies the group's relevant evidences: evidences are created relevant, so all of them unless evidence_update set relevant=false. Only COMPLETED evidences are certified: any other (still processing, or an ID not in the group) is left out without an error, and it answers 409 only if none remains, so call it once every evidence is COMPLETED. The API does not require the group to be sealed, but sealing it first (evidence_seal) is advised. On this deployment pass modelId, an editable template from dossier_template_list: without it the default template is used, and the call is refused (403) if that one lacks the language. The certificate embeds the evidence files as attachments. The dossier goes CERTIFYING → CERTIFIED within seconds, or to DRAFT if certification fails. Read the result: status CERTIFIED means it is done, so download with dossier_document_url; an error saying the dossier is back in DRAFT means certification failed: certify it again with dossier_certify, with that ID as dossierId; any other error means the call was refused and, unless the error says a dossier with that ID exists, nothing was created: fix the cause and call it again with the same ID; any other answer means the outcome is not known yet, so poll dossier_get until CERTIFIED (DRAFT there means it failed) and do not call this tool again meanwhile. For several groups use dossier_create, dossier_evidence_link and dossier_certify. |
| `dossier_evidence_link` | Links evidence to a DRAFT dossier. Requires: dossier_create → dossierId, caseFileId. caseFileToLinkId is the case file holding the evidence (often caseFileId); call once per such case file. Every ID in `IDs` must be evidence of that case file (else 403; also 403 if you are not the dossier's owner or lack the editor role on the case file); already-linked IDs are skipped. Certifying needs every linked evidence COMPLETED: dossier_evidence_list_to_link lists those. The API does not require the evidence group to be sealed, but sealing it first (evidence_seal) is advised. Then call dossier_certify. For one evidence group, dossier_group_certify creates and certifies in one call. |
| `dossier_evidence_list_to_link` | Lists the evidences that can be linked to a dossier: COMPLETED evidences of the case file (capture-metadata records excluded), whatever their group's status; already-linked ones come back flagged as linked. Requires: caseFileId and dossierId. |
| `dossier_evidence_list` | Lists the evidence items linked to ONE evidence group of a dossier. Requires: caseFileId, dossierId AND dossierEvidenceGroupId — all three are mandatory. For every evidence item in the dossier regardless of group, use dossier_evidence_list_by_dossier instead. Supports filter, order and page. |
| `dossier_evidence_list_by_dossier` | Lists every evidence item linked to a dossier, across all of its evidence groups. Requires: caseFileId and dossierId. This is the dossier-wide view; dossier_evidence_list is the narrower per-group one and additionally needs a dossierEvidenceGroupId. Supports filter, order and page. Returns { data, meta.totalElements }. |
| `dossier_evidence_get` | Retrieves details of a specific evidence item linked to a dossier. Requires: caseFileId, dossierId, evidenceId. |
| `dossier_evidence_delete` | Removes an evidence item from a dossier. Only available while dossier is in DRAFT status. Requires: caseFileId, dossierId, evidenceId. |
| `notification_document_add` | Attaches a document to a notification. Two steps: this call registers the file and returns { url }, a presigned upload URL, and you then PUT the raw bytes to that URL with an x-amz-checksum-sha256 header. Generate a UUID v4 for `ID`, and compute the file's SHA-256 hex hash BEFORE calling — it goes in `hash`. ORDER MATTERS AND GETTING IT WRONG FAILS THE SEND: add every document BEFORE adding recipients, and wait until each document reaches READY_TO_SEND (poll notification_document_list; roughly 8 seconds) before calling notification_request_send. Attaching after recipients, or sending while a document is still PENDING, returns 409/404 NOTIFICATION_NOT_FOUND. The maximum number of attachments is a per-subscription setting rather than a fixed API limit, so do not assume a number. Attachments can be bundled into the delivery certificate — see notification_certificate_package_url. |
| `notification_request_create` | Creates a certified notification request. Requires: case_file_create → caseFileId. Generate a UUID v4 for `ID`. Set language to en_GB or es_ES. Returns notificationRequestId. Add at least one receiver with notification_receiver_add before sending. IMPORTANT: The `content` field must be valid HTML — plain text without HTML tags will not render on the recipient landing page. Only the following HTML formats are supported: paragraphs (<p>), bold (<strong>), italic (<em>), unordered lists (<ul><li>), ordered lists (<ol><li>). Do not use other HTML tags or CSS. Avoid special typographic characters (em dashes, smart quotes) in `subject`; use standard ASCII equivalents (hyphen, straight quotes) instead. |
| `notification_request_send` | Sends a DRAFT certified notification to its receivers. Requires: notification_request_create → notificationRequestId, caseFileId and at least one receiver (notification_receiver_add). 403 if it is not DRAFT; 409 if no receiver is READY_TO_SEND, any is INVALID (see notification_receiver_invalid_purge) or the plan's receiver or document cap is exceeded. ASYNC: the status becomes IN_PROCESS; poll notification_request_status until SENT or beyond before calling notification_certificate_get. |
| `notification_request_status` | Checks the delivery status of a certified notification. Requires: notificationRequestId, caseFileId. Returns status (CREATING, DRAFT, IN_PROCESS, SENT, PARTIALLY_READ, FULLY_READ, PARTIALLY_ANSWERED, FULLY_ANSWERED). Poll until status is SENT or beyond. Do not call notification_certificate_get while status is CREATING, DRAFT, or IN_PROCESS. |
| `notification_receiver_add` | Adds a recipient to a notification request. Requires: notification_request_create → notificationRequestId, case_file_create → caseFileId. The `ID` can be a UUID v4 or custom string. Returns receiverId — save it for notification_certificate_get. Delivery is by email always; set sendWaUrl for a WhatsApp link, sendSmsUrl for an RCS/SMS link (the channel negotiates: RCS where the handset supports it, SMS otherwise), and otpRequired to challenge the recipient with a one-time code. Any of those three needs phonePrefix (with the +) and phoneNumber. Add all receivers before calling notification_request_send — but if the notification has attachments, add those FIRST (see notification_document_add). |
| `notification_certificate_get` | Creates or retrieves the delivery certificate for ONE receiver. Requires: notification_request_send, notification_receiver_add → receiverId, notificationRequestId, caseFileId. 403 while the notification is DRAFT or that receiver is still READY_TO_SEND (see notification_receiver_list). Generate a UUID v4 for `ID` once and reuse it when polling: the tool returns the existing certificate with that ID instead of creating a duplicate. CERTIFYING → CERTIFIED; poll until CERTIFIED, when documentUrl is included. partial: true means it was issued before the receiver READ (NO_RESPONSE type) or ANSWERED (other types); for the final one, call again with a new ID once it has. |
| `notification_request_list` | Lists the certified notifications visible to a user. Requires userId (from session_login or profile_get) — this listing is user-scoped, not case-file-scoped, so it spans every case file unless you filter. Use this to recover a notificationRequestId you no longer have; it is the only way to find one. Returns per notification: ID, code, subject, status, type, sentAt, receiverStats and the owning caseFile. Filter by `status` or `statuses` (CREATING, DRAFT, IN_PROCESS, SENT, PARTIALLY_READ, FULLY_READ, PARTIALLY_ANSWERED, FULLY_ANSWERED), by `caseFileIds`, by `search` over the subject, or by `receiversSearch` to find the notification sent to a given recipient. Paginated. |
| `notification_request_update` | Edits a notification that has not been sent: subject, content, type and language. Requires notificationRequestId and caseFileId. `content` must be valid HTML — plain text is accepted by the API but does NOT render on the recipient landing page. Supported tags only: <p>, <strong>, <em>, <ul><li>, <ol><li>; no other tags and no CSS. Keep `subject` to plain ASCII (no em dashes, no smart quotes), 100 characters maximum. TESTED: once the notification has been sent the API rejects this with 403 Forbidden, so editing only works before the send. To change which case file it belongs to use notification_request_case_file_move — this tool does not move it. |
| `notification_request_delete` | Deletes a notification. Requires notificationRequestId and caseFileId. There is no undo. TESTED: once the notification has been sent the API rejects this with 403 Forbidden — a sent notification is delivery evidence and cannot be removed. If you only want it filed elsewhere, use notification_request_case_file_move instead. |
| `notification_request_duplicate` | Creates a new DRAFT notification from an existing one, copying its content, its recipients and its attachments. Works whatever state the original is in, so this is how you resend to the same people or reuse a sent notification as a template. Generate a UUID v4 for `ID` and supply a new `subject`; pass `caseFileId` in the body to place the copy in a different case file, or omit it to keep it alongside the original. THE COPY IS BUILT ASYNCHRONOUSLY: it starts in CREATING with zero recipients and zero documents, and fills in afterwards, so reading it immediately shows an empty notification that is not empty. Poll notification_request_status until the status is DRAFT before inspecting or sending it. Because recipients ARE copied, review them with notification_receiver_list before calling notification_request_send — otherwise you will send to the original list again. |
| `notification_request_case_file_move` | Moves a notification to a different case file. Note the two caseFileId values: the one in the path is where the notification is NOW, and the one in the body is the destination. Notifications are grouped by case file, and this is the only way to change that grouping without duplicating. |
| `notification_receiver_list` | Lists a notification's recipients with their individual delivery state. Returns per recipient: ID, firstName, lastName, email, phonePrefix/phoneNumber, status (INVALID, READY_TO_SEND, SENT, READ, ANSWERED, ERROR), statusUpdatedAt, `answer` once they respond, emailBounced, and validationError (TAKEN, IS_DEFINED, IS_INVALID) for a rejected address. Worth calling before notification_request_send to see whether any address came back INVALID, and after sending to see who read or answered. Also the way to recover a receiverId for notification_certificate_get. Paginated; filterable by ID. |
| `notification_receiver_update` | Corrects a recipient's details: firstName, lastName, email, phonePrefix, phoneNumber. Requires receiverId, notificationRequestId and caseFileId. Use this to fix a mistyped address rather than deleting and re-adding, which would lose the receiverId. phonePrefix must include the + (for example +34). A phone number is required if the recipient is to receive the RCS/SMS link (sendSmsUrl), the WhatsApp link (sendWaUrl), or an OTP challenge (otpRequired). |
| `notification_receiver_delete` | Removes a recipient from a notification. Requires receiverId, notificationRequestId and caseFileId. To remove every address the platform rejected in one call, use notification_receiver_invalid_purge rather than deleting them one by one. |
| `notification_receiver_add_bulk` | Adds several recipients in one call instead of one notification_receiver_add per person. Pass `receivers` as an array; each entry needs `ID` (you generate it), firstName, lastName and email, and may carry phonePrefix (with the +) and phoneNumber. Note this bulk form does NOT accept the per-recipient otpRequired, sendWaUrl or sendSmsUrl flags that the single-recipient tool does — set the defaults on the request instead (otpByDefault, sendWaUrlByDefault, sendSmsUrlByDefault). The maximum number of recipients is a per-subscription setting, not a fixed API limit: it varies by tenant and platform, so do not assume a number — add them and read the error if the tenant's cap is exceeded. Add every recipient before calling notification_request_send, then check the result with notification_receiver_list, since a rejected address appears with status INVALID. |
| `notification_receiver_invalid_purge` | Removes every recipient whose status is INVALID — addresses the platform rejected as malformed or duplicated — from a notification in a single call. Requires notificationRequestId and caseFileId. Recipients in any other status are left untouched. AN INVALID RECIPIENT BLOCKS THE SEND, so run this (or fix the addresses with notification_receiver_update) before notification_request_send, or the notification will not go out. Use notification_receiver_list first to see what will go. |
| `notification_document_list` | Lists the documents attached to a notification with their processing status, and it is what you poll after notification_document_add: a newly registered document starts at PENDING and reaches READY_TO_SEND in roughly 8 seconds. Calling notification_request_send while any document is still PENDING fails with 409/404 NOTIFICATION_NOT_FOUND. Poll with a bounded retry — every few seconds, a dozen attempts at most. Requires notificationRequestId and caseFileId. Paginated. |
| `notification_document_delete` | Removes an attachment from a notification. Requires documentId (from notification_document_list), notificationRequestId and caseFileId. |
| `notification_document_download_url` | Returns { downloadUrl }, a temporary link to an attachment as it was sent. Requires documentId (from notification_document_list), notificationRequestId and caseFileId. Use it to retrieve a file you attached or to verify what a recipient received. The URL is presigned and expires — fetch it when you need it rather than storing it. |
| `notification_certificate_list` | Lists the delivery certificates already generated for one recipient, so you can reuse one instead of generating a duplicate. Requires receiverId, notificationRequestId and caseFileId. Returns per certificate: ID, status (DRAFT, CERTIFYING, CERTIFIED), language, createdAt, certifiedAt, `partial` — whether it is an intermediate certificate issued before the recipient finished responding — and `embeddedDocuments`. Do not read `embeddedDocuments` as "the package contains the attachments": in a tested run it was false on a notification that had an attachment, and notification_certificate_package_url still returned a ZIP carrying that attachment. Once a certificate is CERTIFIED, download it with notification_certificate_document_url (the certificate alone) or notification_certificate_package_url (a ZIP that also carries the attachments). |
| `notification_certificate_document_url` | Returns { documentUrl } for the certificate PDF on its own, WITHOUT the attachments. Requires certificateId, receiverId, notificationRequestId and caseFileId. Wait until the certificate is CERTIFIED: generation is asynchronous and the first call can 404 or come back empty while it is still CERTIFYING, so poll a few times with a bounded retry rather than hammering it. If you want the attachments bundled in, use notification_certificate_package_url instead. |
| `notification_certificate_package_url` | Returns { packageUrl } for a ZIP containing the certificate AND the notification's attachments — the "with annexes" form. There is no separate preview flag anywhere in the API: the package carries the annexes, the document is the certificate alone. Requires certificateId, receiverId, notificationRequestId and caseFileId. Same preconditions as notification_certificate_document_url — wait for CERTIFIED, and expect the first call to fail while generation is still running. |
| `case_file_create` | Creates a case file, the top-level container for evidence, signatures, notifications and dossiers. Generate a UUID v4 for `ID`: the API returns no body, so that `ID` IS the caseFileId later calls need. Take `useCaseId` from use_case_list (not the Personal use case: each account has one personal case file already, so it answers 422 personalCaseFileAlreadyExists); it must be enabled for your company. |
| `case_file_list` | Lists all case files in your EAD Enterprise Suite account. Pass userId (from session_login or profile_get) to scope results to your account. Returns paginated list with IDs, names, and status. |
| `case_file_get` | Retrieves details of a specific case file. Requires: caseFileId. Use to verify a case file exists before creating evidence groups, dossiers, or signature requests. |
| `case_file_update` | Renames a case file or changes its reference, description or status (OPEN or CLOSED). Every field is optional: send only what changes. A CLOSED case file refuses new evidence groups and evidences (evidence_group_create, evidence_create) until it is set back to OPEN. Large evidence uploads are not checked against it. Needs the editor role or higher on the case file; the user's personal case file cannot be updated (403). Requires: case_file_create → caseFileId. Returns no body; confirm with case_file_get. |
| `session_login` | Signs in with the credential's User Key and returns your user ID and when the session expires. Every operation already signs in on its own: use this one only to read those two values. |
| `profile_get` | Returns the authenticated user's own profile. It identifies the caller from the session token alone — no email or any other input needed — so it works on every deployment, including a per-request Bearer one. Its `ID` field IS your userId (UUID): the value required by case_file_list and every /users/{userId}/... operation. Also returns companyId (needed to subscribe to the notifications SSE stream) and defaultCaseFileId. Also returns `permit`, a set of booleans — { evidences, idVerifications, notifications, chats, signatures } — that says which tool families this account may use at all: a false entry means every tool in that family returns 403 regardless of inputs, and no retry or different argument will help. Read it before calling into a family for the first time. No parameters. |
| `use_case_list` | Lists available use cases for the account. Use cases define the allowed signature workflows and document types. Returns useCaseId values needed for signature_request_create. |
| `signature_group_create` | Creates a signing-order group for a CONFIGURABLE signature request in DRAFT (403 otherwise). type: Document (a round of documents; its ID is the groupId for signature_request_add_document), Signatory (a round of signatories; the groupId for signature_participant_create) or DocumentSignatory (links one document to a round; needs documentId). Creating a CONFIGURABLE request pre-creates a Document and a Signatory group at index 1: use them for the first document and signatory (read their IDs with signature_group_list) and create only the additional rounds (index 2, 3…). Add participants with linkToAllDocuments:true (signature_participant_create; the bulk call links them itself) so DocumentSignatory groups are generated at the right index; without it they stay unlinked to documents and signature_coordinate_set fails with 'Signatory not found'. |
| `signature_group_list` | Lists all signing order groups of a CONFIGURABLE signature request (403 for any other sequence). Returns ID, type (Document/Signatory/DocumentSignatory), index, and documentId for each group. On a CONFIGURABLE request, call it right after signature_request_create to retrieve the pre-created index:1 group IDs before adding documents or participants. |
| `signature_request_create` | Creates a signature request in DRAFT status. Requires: case_file_create → caseFileId. YOU generate `ID` (UUID v4): the call returns HTTP 201 with NO body, so that ID is the requestId. name: up to 64 characters. deadline: ISO 8601 date-time, in the future and at most 31 days ahead. signatureType: INTERPOSITION (simple signature through a link), ADVANCED (the signer confirms with a one-time code sent to their mobile, so each signatory needs a phone) or WITH_CERTIFICATE (the signer's own digital certificate). sequence: PARALLEL (everyone signs at once) or CONFIGURABLE (signing rounds; see signature_group_list), only if your company's plan allows it (else 409 SignatureSequenceNotAllowed). closeCondition: ALL_REQUIRED (completes when everyone has signed) or PARTIAL_ALLOWED (completes once nothing is pending; a rejection does not block the others). dashboardUrl: ANONYMIZED (the default) or NONE, whether signers get a link to the co-signer dashboard. Then add documents with signature_request_add_document and participants with signature_participant_create, and send it with activate_signature_request. |
| `signature_request_get` | Retrieves one signature request: its status (CREATING, DRAFT, ACTIVE, PARTIALLY_SIGNED, FULLY_SIGNED, COMPLETED, COMPLETED_MANUAL, CLOSING, REJECTED or CANCELLED), name, deadline, signature type, close condition and signatory/observer/validator counts. It does NOT include the documents or their processing status — use signature_document_list — nor the people — use signature_participant_list. Requires: signature_request_create → requestId, case_file_create → caseFileId. |
| `signature_request_cancel` | Cancels a signature request that is ACTIVE, PARTIALLY_SIGNED or REJECTED (refused with 403 in any other status, DRAFT included): it becomes CANCELLED at once, the signing stops and every signatory, validator and observer is emailed that it was cancelled. Nothing can be downloaded afterwards: signed documents and certificates exist only for COMPLETED or COMPLETED_MANUAL requests. Irreversible: confirm with your user first. To end the signing early but keep what was already signed, use signature_request_close instead. Requires: case_file_create → caseFileId, signature_request_create → requestId. Returns no body. |
| `signature_request_add_document` | Adds a document to a DRAFT signature request. Requires: signature_request_create → requestId, case_file_create → caseFileId. Give the document a new UUID as `ID` (it is the documentId for coordinates and certificates) and the SHA-256 hex `hash` of its exact bytes. It returns `url`, a presigned upload URL: PUT the exact bytes there with header x-amz-checksum-sha256 = base64 of the same SHA-256. Processing is asynchronous: poll signature_document_list until the document is READY_TO_SIGN (ERROR: the bytes or the registration failed). A registered document that never receives its bytes stays PENDING and blocks activation. convertToPdf only for a file name ending in .docx. Not after activate_signature_request. For CONFIGURABLE sequence: `groupId` must reference a Document type group (not Signatory or DocumentSignatory) — a wrong group type returns 'Signature group not found'. |
| `signature_document_list` | Lists the documents of a signature request with a document-level status and per-document statistics. Requires: signature_request_create → requestId, case_file_create → caseFileId. Items are { ID, requestId, groupId, status, title, fileName, fileSize, convertToPdf, participantStats, signatoryStatusStats, signatoryCoordinatesStats } — for example status PARTIALLY_SIGNED with signatoryStatusStats { pending: 0, readyToSign: 1, signed: 1, rejected: 0 } and signatoryCoordinatesStats { defined: 2, missing: 0 } (live-read on INT 2026-09-07). signatoryCoordinatesStats.missing === 0 is the direct check that every required signatory has coordinates before activate_signature_request. status is also the document's processing state: PENDING (including the conversion to PDF) until processed, then READY_TO_SIGN, or ERROR (the bytes did not match the hash, or the registration failed) — poll it before activate_signature_request; once sent, PARTIALLY_SIGNED, SIGNED, or REJECTED when a signatory declines. For the signatories of one document use signature_document_signatory_list. |
| `signature_document_signatory_list` | Lists the SIGNATORIES of one document in a signature request, with each signatory's status on that document. Requires: signature_request_add_document → documentId, signature_request_create → requestId, case_file_create → caseFileId. Items are { ID, groupId, email, firstName, lastName, status, coordinates, uniqueValidator, phonePrefix, phoneNumber, participantStats } and status is PENDING, READY_TO_SIGN, VALIDATING, SIGNED or REJECTED. Each `ID` is the participant ID — the one signature_coordinate_set takes. For the DOCUMENT's own processing status (READY_TO_SIGN before activation) use signature_document_list. Certificates are available once the whole request is COMPLETED (signature_request_get). |
| `signature_document_observer_list` | Lists the OBSERVERS of one document in a signature request — participants created with role OBSERVER, who receive a copy but never sign. Requires: signature_request_add_document → documentId, signature_request_create → requestId, case_file_create → caseFileId. Items carry only { ID, email, firstName, lastName }: there is deliberately no status field, because an observer has nothing to complete. For the signers of the same document use signature_document_signatory_list. |
| `signature_signatory_progress_list` | Lists the documents assigned to ONE signatory of a signature request, with that signatory's progress on each. Requires: caseFileId, requestId and signatoryId. The signatoryId is the `ID` of a participant whose role is SIGNATORY — read it from signature_participant_list or signature_document_signatory_list. Passing a participant ID whose role is not SIGNATORY returns 404 'Signatory not found' — observed on INT 2026-09-07 with a VALIDATOR ID; it is one ID space, but the signatory-scoped endpoints accept only the IDs of SIGNATORY participants. Returns { data, meta.totalElements } with items { ID, fileName, fileSize, status }, where status is PENDING, READY_TO_SIGN, SIGNED or REJECTED. |
| `signature_participant_create` | Adds one participant to a DRAFT signature request. This is the ONLY participant create endpoint: `role` selects SIGNATORY (must sign), OBSERVER (receives a read-only copy) or VALIDATOR (must approve before its signatory can sign; only if your company's plan allows validators, else 409 SignatureValidatorsNotAllowed). Requires: signature_request_create → requestId, case_file_create → caseFileId, plus role, firstName, lastName and email. YOU generate `ID` (UUID v4) and the call returns HTTP 201 with NO body, so nothing is handed back — the ID you generated IS the participantId, and it is the signatoryId if you passed role SIGNATORY or the validatorId if you passed role VALIDATOR. Keep it. For ADVANCED signatures phonePrefix and phoneNumber are mandatory because the signer receives the OTP there, and WhatsApp delivery is NOT supported for ADVANCED; for INTERPOSITION and WITH_CERTIFICATE the phone is optional, and sendWaUrl (WhatsApp) or sendSmsUrl (SMS, where the platform enables it) also sends the link there. Add at least one SIGNATORY before activating. For role VALIDATOR do NOT include groupId or linkToAllDocuments — link it afterwards with assign_validator_to_signatory. Use signature_participant_add_bulk to add many at once, and signature_participant_list to re-read what exists. |
| `signature_participant_add_bulk` | Adds many participants to a DRAFT signature request in one call. Requires: signature_request_create → requestId, case_file_create → caseFileId, and a `participants` array; each entry takes the `ID` you mint, `role` (SIGNATORY, OBSERVER or VALIDATOR), firstName, lastName, email and a phone (phonePrefix with the +, phoneNumber), REQUIRED for every SIGNATORY of an ADVANCED request. The platform links every valid signatory and observer to all documents itself, so there is no groupId or linkToAllDocuments; in a CONFIGURABLE request all signatories go to round 1 (use signature_participant_create with groupId for later rounds), and validators are linked afterwards with assign_validator_to_signatory. A bad entry (for example an ADVANCED signatory without a phone) is NOT refused: the call still returns 201 with no body and stores it invalid and unlinked, which blocks activation, so re-read with signature_participant_list and remove invalid ones with signature_participant_invalid_purge. A SIGNATORY with a phone in an INTERPOSITION or WITH_CERTIFICATE request is ALSO invited by WhatsApp (and by SMS where the platform enables it): leave the phone out to invite by email only. One VALIDATOR on a plan without validators rejects the whole call (409 SignatureValidatorsNotAllowed). |
| `signature_participant_list` | Lists every participant of a signature request with the role each was created under — SIGNATORY, OBSERVER or VALIDATOR — plus contact details and validity. Requires: signature_request_create → requestId, case_file_create → caseFileId. Items are { ID, requestId, groupId, role, firstName, lastName, email, phonePrefix, phoneNumber, createdAt, editable, emailBounced, valid, validationError, participantStats, documentStats }. This is the tool that resolves IDs: an item's `ID` is the participantId, and it is also the signatoryId when role is SIGNATORY and the validatorId when role is VALIDATOR. Supports filter, order and page. |
| `signature_participant_update` | Corrects a participant's details, while the request is a DRAFT or during the signing. During the signing, whoever had a message pending is sent it again at the new email or phone, and whoever has already signed or validated cannot be changed (409). Requires: signature_participant_create → participantId, signature_request_create → requestId, case_file_create → caseFileId. Any of groupId, firstName, lastName, email, phonePrefix and phoneNumber may be sent. The role CANNOT be changed, so to turn a signatory into an observer, delete it and create it again. Use this to repair a bounced or mistyped email — signature_participant_list reports emailBounced and validationError. Returns no body; confirm with signature_participant_list. |
| `signature_participant_delete` | Removes one participant from a signature request. Requires: signature_participant_create → participantId, signature_request_create → requestId, case_file_create → caseFileId. Use it to drop someone added by mistake, or to change a role (delete, then create again with the new role, since role is not updatable). Returns no body; confirm with signature_participant_list. To drop every invalid participant at once use signature_participant_invalid_purge instead. |
| `signature_participant_invalid_purge` | Removes every participant of a signature request that the platform has marked invalid, in one call. Requires: signature_request_create → requestId, case_file_create → caseFileId. signature_participant_list identifies them via `valid: false` and `validationError` — typically an undeliverable email or a malformed phone number. Returns no body; confirm with signature_participant_list. Prefer signature_participant_update when the detail can be repaired rather than the person dropped. |
| `assign_validator_to_signatory` | Assigns one or more validators to a specific signatory in a signature request. The validator must approve before the signatory can sign. Requires: signature_participant_create (validator) → validatorId in validatorIds array, signature_participant_create (signatory) → signatoryId, signature_request_create → requestId, case_file_create → caseFileId. |
| `signature_validator_list` | Lists the validators currently linked to ONE signatory of a signature request. Requires: signature_participant_create (signatory) → signatoryId, signature_request_create → requestId, case_file_create → caseFileId. Items carry { ID, email, firstName, lastName }, where each `ID` is a validatorId. Note the two-step model: creating a participant with role VALIDATOR does not attach it to anyone, so a validator can exist on the request and not appear here until assign_validator_to_signatory links it — an empty list means nothing is linked yet, not that no validator exists. |
| `signature_validator_unassign` | Unlinks one validator from one signatory, reversing assign_validator_to_signatory. Requires: signature_validator_list → validatorId, signature_participant_create (signatory) → signatoryId, signature_request_create → requestId, case_file_create → caseFileId. This removes the LINK only: the validator remains a participant of the request, so use signature_participant_delete to remove the person entirely. Returns no body; confirm with signature_validator_list. |
| `activate_signature_request` | Sends a DRAFT signature request to its signers (DRAFT → ACTIVE): every signatory receives the invitation. IRREVERSIBLE — confirm with your user first; no documents or participants can be added afterwards. The platform checks: at least one SIGNATORY; every document READY_TO_SIGN (signature_document_list — a document still PENDING or in ERROR makes activation fail with an opaque 504); every PDF, and every .docx sent with convertToPdf, has a position for every signatory linked to it, whatever the signature type (else 409 SignatoriesWithoutCoordinates; signature_document_list's signatoryCoordinatesStats.missing shows it); no participant marked invalid (409 InvalidParticipants). INTERPOSITION may also send the link by WhatsApp/SMS; ADVANCED sends a one-time code to each signatory's mobile. Follow it with signature_signatory_progress_list or signature_document_signatory_list; once the request is COMPLETED, get each document's certificate with signature_certificate_get. Requires: signature_request_create → requestId, case_file_create → caseFileId. |
| `signature_coordinate_set` | Sets where a signatory signs on one document: coordinates is an array of {page (from 1), x, y} — x/y in PDF points from the page's bottom-left corner, (x, y) being the bottom-left corner of the signature stamp, which occupies x+15..x+104 by y..y+66.5 (measured live 2026-11-26; see the signature guide). A page the PDF does not have is not refused: a blank page is appended and signed. Required at activation on every PDF, and every .docx sent with convertToPdf, for every signatory linked to it — whatever the signature type; other files need none. signatoryId is the participant ID (the ID you gave signature_participant_create); the call replaces that signatory's positions on that document, so it is safe to repeat, and works any time while the request is DRAFT once the signatory is linked to the document. Requires: signature_request_add_document → documentId, signature_request_create → requestId, case_file_create → caseFileId. |
| `signature_certificate_get` | Retrieves the signature certificate of one document: documentUrl, a temporary link to the certificate PDF. Available only once the WHOLE request is COMPLETED (or COMPLETED_MANUAL) — check with signature_request_get; before that the platform refuses (403). Requires: signature_request_add_document → documentId, signature_request_create → requestId, case_file_create → caseFileId. |
| `signature_request_list` | Lists the signature requests of one case file. Requires: case_file_create → caseFileId. Optional filters: filter.status (one status) or filter.statuses (several), each one of CREATING, DRAFT, ACTIVE, PARTIALLY_SIGNED, FULLY_SIGNED, CANCELLED, COMPLETED, REJECTED, CLOSING or COMPLETED_MANUAL; filter.createdFrom and filter.createdUntil (ISO 8601 date-time); filter.search (free text); filter.ID. order.createdAt sorts ASC or DESC; page paginates. Returns { data, meta }; use an item's ID as requestId in signature_request_get and the other signature tools. |
| `signature_document_signed_url` | Returns the download URL of the SIGNED PDF of one document of a signature request, in the field signedDocumentUrl. Only works once the whole signature request is COMPLETED or COMPLETED_MANUAL: before that the API rejects the call, so check the status with signature_request_get first. Requires: case_file_create → caseFileId, signature_request_create → requestId, signature_document_list → documentId. For the completion certificate use signature_certificate_get; for the evidential package (a ZIP) use signature_certificate_package_url. |
| `signature_certificate_package_url` | Returns the download URL of the evidential package (a ZIP) of one document of a signature request, in the field packageUrl. Only works once the whole signature request is COMPLETED or COMPLETED_MANUAL: before that the API rejects the call, so check the status with signature_request_get first. Requires: case_file_create → caseFileId, signature_request_create → requestId, signature_document_list → documentId. For the signed PDF alone use signature_document_signed_url; for the completion certificate use signature_certificate_get. |
| `signature_request_resend` | Sends the signing invitation again to every signatory and validator of a signature request that is ACTIVE, PARTIALLY_SIGNED or REJECTED (observers are not messaged again) and clears their bounced-email flag. Use it when signers have lost the invitation; not after signature_participant_update, which already sends it again to the person corrected. This messages real people: confirm with your user before calling it. Requires: case_file_create → caseFileId, signature_request_create → requestId. Returns no body. |
| `signature_request_close` | Closes a signature request that is ACTIVE, PARTIALLY_SIGNED or REJECTED, ending the signing process before every signatory has signed. Irreversible: confirm with your user first. Asynchronous: the request moves to CLOSING and the platform finishes the close afterwards, so poll signature_request_get until the status is no longer CLOSING; every participant is then emailed that the process has ended, with the signed copies if there are any. Requires: case_file_create → caseFileId, signature_request_create → requestId. Returns no body. |
| `large_evidence_upload_complete` | Files a request to CLOSE THE WHOLE EVIDENCE GROUP; it does not finish, upload or seal any single upload. Fields: ID (new UUID v4 for the request), userAgent (optional). Returns nothing. The request stays pending until a large upload in the group ends — finishes, is cancelled, or has its evidence deleted — and the platform then closes the group as evidence_seal does, if the group holds at least one evidence. So call it only while another large upload in the group is still running; with none running, close the group with evidence_seal instead (a request filed then would close the group later, unasked, when the next large upload in it ends). Closing is irreversible: confirm with your user first. Requires: caseFileId and evidenceGroupId of a group you created. |
| `large_evidence_upload_get` | Reports how much of a large evidence upload the platform has received. Requires: caseFileId, evidenceGroupId and, as ID, the EVIDENCE ID of the large upload. Returns ID (the upload ID), evidenceId, fileName, totalSizeMB, chunkSizeMB and biggestUploadedOffset (highest chunk index received, from 0; -1 = none yet). Answers 404 once the platform has finished the evidence (it then removes the upload record — check the evidence with evidence_get) or after the upload was cancelled. |
| `large_evidence_upload_cancel` | Cancels a large evidence upload that has not finished: discards its pending chunks, aborts the file upload on the platform and removes the upload. IRREVERSIBLE. Takes, as ID, the UPLOAD ID (of a large upload started outside n8n) — not the evidenceId. Requires: caseFileId and evidenceGroupId of a group you created. Refused with 409 if the evidence is already linked to a dossier; 404 once the platform has finished the evidence (the upload no longer exists). If this was the last large upload in the group and a close request is pending (large_evidence_upload_complete), the group is closed then. Returns no body (204). |

### Retired operations

These are no longer offered when you add the node to a workflow. A node you saved while they existed keeps them: n8n runs every node on the node version it was built with.

| Operation | Kept up to node version | Description |
|---|---|---|
| `case_file_delete` | 1 | Deletes a case file and everything filed inside it — evidence groups, dossiers, notifications and their certificates. Irreversible, with no confirmation step and no recycle bin. Requires: caseFileId. Returns no body (HTTP 204); confirm with case_file_list. Do not call it to 'clean up' unless the user asked for that case file to be destroyed. |
| `id_verification_contract_url` | 1 | Retrieves the signed identity-verification contract for one completed verification. Requires: verificationId — the ID you generated for id_verification_video_create, or an ID from id_verification_list. NOTE: the OpenAPI specification declares a 200 response with NO body for this operation, so the exact payload is undeclared and has not been observed against a working deployment; inspect what comes back rather than assuming a particular field. PERMIT-GATED: returns 403 with code NoIdVerificationsPermit when profile_get reports permit.idVerifications === false. Signing the contract requires two live OTPs and is deliberately not exposed as a tool. |
| `id_verification_list` | 1 | Lists the identity verifications belonging to a user, with the outcome of each. Requires: userId (from profile_get). Items are { ID, email, name, firstSurname, secondSurname, status, identificationType, createdAt, createdBy, rejectedReason, rejectedContext }, so this is where you read whether a verification succeeded and, when it did not, why. Supports filter, order and page. This is the only way to observe an id_verification_video_create, which returns no body. PERMIT-GATED: returns 403 with code NoIdVerificationsPermit when profile_get reports permit.idVerifications === false. |
| `id_verification_video_create` | 1 | Starts a REMOTE VIDEO identity verification for one person: the platform contacts them and runs the identification session. Requires: ID (UUID v4 you generate), name, firstSurname, email, phonePrefix and phoneNumber. phonePrefix must include the leading + (for example '+34'). secondSurname is optional. Returns HTTP 201 with NO body, so keep the ID you generated — it is the verificationId, and id_verification_list is the only way to read the outcome. PERMIT-GATED: call profile_get first and check permit.idVerifications; if it is false every call here returns 403 with code NoIdVerificationsPermit and no argument change will help, so report it rather than retrying. Presential (in-person) identity verification is deprecated upstream and deliberately not exposed. |
| `large_evidence_upload_initiate` | 1 | Performs the large_evidence_upload_initiate operation against the GoCertius API. Review the API documentation for full field details. |

## Credentials

This node requires a "EAD Enterprise Suite API" credential with the following fields:

| Field | Description | Required? | Secret? |
|---|---|---|---|
| `API Base URL` | The EAD Enterprise Suite API root. Pre-filled with the production host; change it only to reach another environment. | yes | no |
| `User Key` | Long-lived EAD Enterprise Suite user key, exchanged automatically for a short-lived session token. Use it for headless or automated access instead of an account password. (See https://www.eadtrust.eu/soluciones-legaltech/enterprise-suite/ for credential acquisition.) | yes | yes |
> **Need credentials?** Sign up or log in at [https://www.eadtrust.eu/soluciones-legaltech/enterprise-suite/](https://www.eadtrust.eu/soluciones-legaltech/enterprise-suite/).

## Upgrading

### From 3.0.0

**Nothing to do.** Your credential and your workflows keep working.

**New operation: Evidence → Create Evidence Upload Url.** It gives a new upload URL for an
evidence that is already registered and whose file never arrived. Use the file name and the
hash the evidence was registered with, and add an HTTP Request node after it that PUTs the
file's exact bytes to `uploadFileUrl`, with the header `x-amz-checksum-sha256` set to the base64 of
the file's raw SHA-256 digest. A different file is refused at the upload.

**Some ID fields said that the node fills them in, and it does not.** Their descriptions now
ask you for the ID. What the operations do has not changed.

### From 2.3.0

**Check the nodes that create an evidence group.** The evidence type now offers only
**File**. **Photo**, **Video** and **Web Plugin** are gone: that evidence has to be captured
in the EAD Enterprise Suite app or plugin. If one of your nodes has one of those three, open it, choose
**File** and save. **File** takes any file, images and videos included.

If none of your nodes uses them, there is nothing to do. The credential and the operations do
not change.

### From 2.2.0

The same as from 2.3.0: nothing else changed in the connector.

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

## Use as an AI Agent tool

This node is flagged `usableAsTool: true`, so any n8n AI Agent (n8n ≥ 1.79.0) can consume it dynamically: drag it into the workflow and wire its main output to an AI Agent's "Tool" input.

For best results pair with an AI Agent node running **V2** — V3 has a known empty-tool-response bug in some recent n8n versions (see [n8n issue #26202](https://github.com/n8n-io/n8n/issues/26202)).

## License

MIT. See [LICENSE](./LICENSE).
