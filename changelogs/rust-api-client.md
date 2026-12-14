---
title: Rust API Client
description: Changelog and version history for the DocSpring Rust API client
editUrl: false
sidebar:
  order: 18
---

<!-- Generated from api_clients/changelogs/CHANGELOG.rust.md in the DocSpring repo. Don't edit this page: change the changelog, then run scripts/generate_api_client_changelog_pages. -->

New versions of the DocSpring Rust API client. To install it, see
[Install an API Client](/docs/api-guide/install-api-client/). You can also
[get these release notes by email](https://app.docspring.com/email/subscribe?list=api_client_rust).

## Changelog

### 4.11.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Dec 14, 2026</div>

- **BREAKING CHANGE**: `Field`'s `shape_border_color` can be null, so its type is now `Option<String>`. A shape whose
  border was cleared in the template editor, which is drawn with no border, was listed with the default blue border
  color (`4A90E2`). update_template_fields, add_template_fields and a submission's field_overrides (create_submission,
  create_submission_batch) take null to clear it.
- New: XFA Forms, templates for XFA forms (Adobe LiveCycle and AEM forms, such as IRCC's and USCIS's), filled as Adobe
  Acrobat Reader fills them. `template_type` can be `xfa_form`, in `Template`, `Submission` and create_template.
  A PDF holding a dynamic XFA form makes an XFA Form with upload_template or create_template, whichever
  `template_type` you send; create_template makes one from a static XFA form when `template_type` is `xfa_form`. A template's `document.state` can be
  `not_xfa_form` (an XFA Form's PDF has no XFA form) or `unreadable_xfa_form` (its XFA form is incomplete or damaged).
- New: `cancel_submission` cancels a submission's signature requests before everyone has signed, with an optional
  `reason` that the signers' email shows. The submission's `state` becomes `cancelled`, and `Submission` has
  `cancelled_at` and `cancellation_reason`. Nothing is deleted, and a `submission.cancelled` webhook event is sent to
  webhooks that subscribe to it.
- New: `send_signature_request` emails a signer their signing link again, with a new link, at most once every 10
  minutes (a 429 with the new `sent_recently` error code before that). `update_signature_request` takes `name` and
  `email` until the signer has signed: after a change of address the old links stop working.
- New: signer access codes. A signature request takes `access_code` (in create_submission and
  update_signature_request), a code that the signing page asks the signer for before it shows the document. You give
  it to them yourself, and `SignatureRequest` has `access_code_required`.
- New: `Template` has `single_use`, whether it's a document sent for signature once (outside the templates list and
  your plan's templates), and `signature_request_disclosure_url`, your own electronic records and signatures
  disclosure for the signing page to link to. create_template and update_template take both.
- Changed: `editable` on a signature or initials field leaves an empty PDF signature field where there's no
  signature, so the person who gets an editable PDF can sign it in their PDF reader.

### 4.10.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Dec 8, 2026</div>

- New: Slack notifications, which post to a Slack channel when a submission fails, a document is generated or someone
  signs. `list_account_slack_notifications`, `create_account_slack_notification`, `get_account_slack_notification`,
  `update_account_slack_notification` and `delete_account_slack_notification` manage the account's, which post for
  every template or for the templates and folders they list. `list_slack_notifications`, `create_slack_notification`,
  `get_slack_notification`, `update_slack_notification` and `delete_slack_notification` manage one template's, and
  `update_slack_notification_customization` and `delete_slack_notification_customization` turn an account
  notification off or change its settings for that template only. `send_account_slack_notification_test_message` and
  `send_slack_notification_test_message` post a test message. A notification's webhook URL is never returned. See
  [Slack notifications](https://docspring.com/docs/template-editor/slack-notifications/).
- **BREAKING CHANGE**: `Template` no longer has `slack_webhook_url` or `has_slack_webhook_url`, and create_template
  and update_template don't take `slack_webhook_url`. Slack notifications replace it: each template's URL is now one
  of your account's Slack notifications, posting the same message.

### 4.9.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Dec 4, 2026</div>

- New: the PDF tools, which run on files you send, with no template. `split_pdf`, `extract_pages`,
  `rotate_pages`, `encrypt_pdf`, `decrypt_pdf`, `watermark_pdf`, `add_page_numbers`, `compress_pdf`, `flatten_pdf`,
  `pdf_to_images`, `images_to_pdf` and `pdf_to_text` each start a job on a PDF (or images) you give as a URL, an upload,
  base64 or a file already in DocSpring. `html_to_pdf` and `markdown_to_pdf` convert HTML or Markdown you send to a PDF.
  Each returns a job with links to the files it made: `get_job` reads it again, `list_jobs` lists your jobs and
  `delete_job` deletes one and its files. See [PDF Tools API](https://docspring.com/docs/api-guide/pdf-tools/).
- New: `Template` has `page_list`, a PDF template's pages in the order its generated PDFs have them (`TemplatePageList`: `source_pages`, the `pages` in order, and the `blank_pages` added), which update_template takes too. Null puts the PDF's pages back in order. Fields' `page` numbers and get_template_page_images follow it, and a blank page's `PageImage` has a null `download_url`.

### 4.8.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Nov 18, 2026</div>

- New: support for AI agents that use DocSpring. `ask_support_help` puts a question to DocSpring's AI help, which
  answers from the documentation (`get_support_help` gets the answer again). `send_support_feedback` tells us what got
  in the way, and nobody replies to it. `open_support_ticket` opens a ticket that a person on our team answers, with
  `list_support_tickets`, `get_support_ticket` and `reply_to_support_ticket` to follow it, and each ticket's
  `watch_url` says when it changes. Every API token can call them, whatever its scopes. See
  [Support for AI agents](https://docspring.com/docs/api-guide/support-for-ai-agents/).

### 4.7.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Nov 17, 2026</div>

- New: `Field` has `comb_fill_from_right`, `comb_pad_with_zeros` and `print_digits_only`, which set how a comb
  field's value fills its boxes: from the right, padded with zeros, or with only its digits (so `123-45-6789` fills an
  SSN's 9 boxes). `FieldOverride` takes `comb_fill_from_right` and `comb_pad_with_zeros`.
- New: `Field` has `number_part`, which part of a number the field prints: `all`, `whole` or `decimals`, so one amount
  fills a dollars field and a cents field. `FieldOverride` takes it too.
- New: `Field` has `option_labels`, the label forms show for each of its options, keyed by the option, such as
  `{"married_filing_jointly": "Married filing jointly"}` (the data keeps the option), and `print_option_labels`, which
  prints the chosen option's label on the PDF instead of the option. `FieldOverride` takes both, and `PredefinedField`
  takes `option_labels`.
- New: `Template` has `override_account_expiry`, which create_template and update_template take too: whether the
  template's own expiry (`expire_submissions`, `expire_after` and `expiration_interval`) decides when its submissions
  are deleted, or your account's data retention settings do. Creating a template with `expire_submissions` turns it on.
- New: `SubmissionFiles` has `signing_manifest`, the audit data behind a signed submission's audit trail, as JSON.
- Changed: without `expires_in`, a submission follows its template's expiry, or your account's data retention settings
  when the template doesn't override them, and a combined PDF follows your account's settings.
- New: `Template` has `markdown`, whether an HTML template's body is written in Markdown (GitHub Flavored Markdown,
  which can also hold HTML), which create_template and update_template take too.
- New: `Template` has `html_engine`, what renders an HTML template's PDFs: `standard` (DocSpring's own renderer, much
  faster) or `chromium` (headless Chrome, which runs JavaScript), which create_template and update_template take too.
  Other values are refused.
- New: `Template` has `form_sections_in_order`, whether a web form with sections makes people fill them out in order, which create_template and update_template take too.
- New: `Template` has `continue_before_optional_fields`, whether visual forms and signature requests show Continue
  next to Next as soon as the required fields are filled in (on by default), which create_template and update_template take too.
  `allow_skipping_optional_fields` is now only for pages on Visual Forms JS 2.16.0 to 2.23.0.
- New: signature requests on HTML templates, Word templates and page designs. DocSpring makes the document when you
  create the signature requests, and signers fill in its form fields. See [how they
  work](https://docspring.com/docs/forms/signature-requests/#html-templates-word-templates-and-page-designs).
- **BREAKING CHANGE**: a signature request's `fields` is optional: `SignatureRequestInput::new()` takes no arguments,
  and `fields` is an `Option<Vec<String>>`. A signature request with a `role` gets the fields the template gives that
  role, and a submission's only signature request can leave out both: it gets every field without a role that `data`
  doesn't fill in.
- New: `Template` has `signer_roles`, the people who sign its submissions (`TemplateSignerRole`: an `id`, a `key`, a
  `name`, and a `name_expression` and an `email_expression` for a signature request that doesn't give a name or email
  address), and `signature_request_cc`, who gets a copy of the completed document. create_template and update_template
  take them too.
- New: a field has `signer_role`, the key of the signer role that fills it in or signs it, or `sender` for a field that
  `data` fills in. add_template_fields and update_template_fields take it too.
- New: create_template, upload_template, update_template, update_template_document and upload_template_document take
  `sync_fields` (default true): an HTML template's code, a Word template's document or a page design's layout adds a
  field for each value it reads for the first time. A Word template takes it with its document
  (update_template_document and upload_template_document), not update_template.

### 4.6.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Nov 7, 2026</div>

- **BREAKING CHANGE**: Each operation's parameters struct (`docspring::CreateSubmissionParams`) is `#[non_exhaustive]`,
  so it can only be built with its builder (`CreateSubmissionParams::builder()`), not a struct literal. A new optional
  parameter no longer breaks your code.
- Changed: the request validator refuses a `filename` that's blank or only whitespace (create_template,
  update_template_document), and an empty `field_groups` list in update_template.
- New: a 409 `idempotency_key_in_use` error names what the first request with the key did: the email action
  (`email_action_id`) or email domain (`email_domain_id`) it created, or the template whose fields it changed or whose
  version it published (`template_id`).
- New: `Template` has `form_sections`, the web form's sections in order (`TemplateFormSection`: an `id`, a `title`, a
  `description` and the `field_ids` in it), which update_template takes too. Setting them replaces all of the sections.
- New: `Template` has `success_title`, `success_message` and `show_fill_again_button`, what the web form shows once
  it's submitted, which create_template and update_template take too.
- New: create_template and upload_template take `include_office_use_fields`: with `detect_fields`, whether AI field
  setup keeps the fields that only the office receiving the form fills in, such as a "For office use only" box. It
  leaves them out by default (your account's template settings).

### 4.5.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Nov 3, 2026</div>

- Response models keep fields added to the API after this version in `additional_properties`, a `serde_json::Map`,
  instead of dropping them. The objects defined inside a model, such as a template's `document`, still drop them. If
  you build a response model in your own code (a mock's return value), end it with `..Default::default()`, so a field
  added later doesn't break your code. `new()` takes every required field, so a required field added later breaks a
  call to it.

### 4.4.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Nov 1, 2026</div>

- New: list_email_actions, create_email_action, get_email_action, update_email_action and delete_email_action manage a
  template's email actions (`EmailAction`), which email each processed submission's files as attachments or a download
  link. `to`, `cc` and `bcc` take addresses, and tags for an address in the submission's fields
  (`{{ data.client_email }}`) or metadata (`{{ metadata.agent_email }}`). `send_when` sends only for the submissions
  that meet its conditions. `file_name` names the attached files, and `file_formats` chooses them: a Word template's
  Word document (`docx`), OpenDocument file (`odt`) or PDF (`pdf`), or every file the submission made (`all`). Attached
  files over `max_attachment_mb` together (7 MB unless you raise it, up to 25) go as a link instead.
  send_email_action_test_email sends one to you to check how it looks (`EmailActionTestEmail`). Without a paid plan
  (Starter or higher), email actions only email your team: test emails, and test submissions' emails.
- New: list_account_email_actions, create_account_email_action, get_account_email_action, update_account_email_action
  and delete_account_email_action manage your account's email actions, which send for every template, or for the
  templates and folders they list (`template_ids`, `folder_ids`). send_account_email_action_test_email sends one to you
  for one of its templates.
- New: list_email_actions also lists your account's email actions that send for the template, with the template's
  changes in `customization` (`EmailActionCustomization`). update_email_action_customization changes one for that
  template only, or turns it off there (`enabled`), and delete_email_action_customization removes the template's
  changes.
- New: list_email_domains, create_email_domain, get_email_domain, verify_email_domain and delete_email_domain manage the
  domains your email actions send from (`EmailDomain`), with the DNS records to add to each one (`EmailDomainDnsRecord`).
- A submission's `actions` include the emails its email actions sent (its template's and your account's), with each
  recipient and what happened to their email, and a new `email_action_id`.
- New: a field's `string_condition_type` can be `not_equals`, `not_contains`, `not_starts_with`, `not_ends_with`,
  `not_regex`, `blank` or `not_blank`, and a `regex` condition uses RE2 syntax (no lookarounds or backreferences).
- create_submission: DocSpring now emails the signers of a submission's `signature_requests` a link to sign, any
  reminders, and the signed PDF once everyone has signed. Set `send_email` to false, for the submission or for one
  signature request, when you send the links yourself or show the signing form in your app. A signature request that
  DocSpring emails needs an `email`, and its `auth_type` is optional (`email_link`). Before anyone is emailed, the
  request can be refused with a 402 (`insufficient_credits_to_send`), a 403 or a 429 (`daily_email_limit_reached`), and
  nothing is saved.
- New create_submission properties for these emails: `signing_order` (`SigningOrder`) with each signature request's
  `signing_step`, `email_subject`, `email_message`, `cc`, `reply_to`, `notification_emails`, `notify_when_signed` and
  `reminders` (`SignatureRequestReminders`).
- A signature request has `send_email`, `signing_step`, `sent_at` and `email_status` (`SignatureRequestEmailStatus`),
  and a submission has `signing_order`.
- Templates have new settings for these emails: `signature_request_from_name`, `signature_request_from_address`,
  `signature_request_signing_url`, `signature_request_include_signing_token`, `signature_request_reply_to`,
  `signature_request_notification_emails` and `signature_request_email_attachments`
  (`SignatureRequestEmailAttachments`).
- New webhook event types: `signature_request.sent` and `signature_request.email_bounced`.
- New: page designs (`template_type` `page_designer`), PDFs designed in the Page Designer from a JSON layout, with no
  document to start from. create_template makes one from its `layout`, or with an empty page when `layout` is left
  out, and update_template replaces its layout. DocSpring adds a field for each value the layout reads. A template's
  `layout` is in the [Page Designer layout format](https://docspring.com/docs/page-designer/layout-format/) (its
  [JSON Schema](https://docspring.com/schemas/page-designer/layout.v1.json)), and is null for other templates.
- New: every method that creates, changes or deletes something takes an `Idempotency-Key` header, in its params'
  `idempotency_key` field. Send the same key when you send a request again after a timeout or a network error: within 24
  hours, DocSpring returns the first response instead of running the request twice. The params' builders need no
  change, but a params struct written as a struct literal needs `idempotency_key: None`.
- Changed: the request validator checks what API v2 now refuses: an ID, a query value or a template name that's blank or
  only whitespace, an update with nothing to change, a version with a leading zero (`01`), a `filename` with a slash, a
  signer `email` that isn't an email address, and an HTML template's `scale` outside 0.1 to 2.

### 4.3.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Oct 31, 2026</div>

- New: Word templates (`template_type` `docx`). create_template makes one from a Word document (.docx, up to 50 MB)
  that you upload and pass as a `cache_id`, or pass as a `document_url` or `document_base64`; upload_template takes the
  file itself. update_template_document and upload_template_document replace its document the same ways. Each tag in
  the document, such as `{{ customer.name }}`, becomes a field. Each of them takes an OpenDocument text file (.odt)
  too, which DocSpring converts to a Word document.
- New: a Word template's `output_format`, what its submissions make unless they set `output_formats`: `docx` (a Word
  document), `odt` (an OpenDocument file) or `pdf`. create_template and upload_template require it, and
  update_template changes it. A Word template that encrypts its PDFs makes PDFs, because Word documents and
  OpenDocument files can't be password-protected.
- New: the `docx` and `odt` output formats, a Word template's filled-in Word document (`files.docx`) and OpenDocument
  file (`files.odt`, converted from the Word document). Add them to `output_formats` in create_submission or
  create_submission_batch to get more than one file, such as the Word document and the PDF.
- generate_submission_files takes `pdf`, the PDF of a Word template's submission that didn't make one (converted from
  its Word document), `docx`, the Word document of one that made only its PDF (made again from its data and the
  template version it used), and `odt`, its OpenDocument file. None of them uses credits again. Until the new file is
  ready, its `state` in `files` is `pending`, and when it couldn't be made, its `error_message` says why.
- A Word template's `document` is its Word document: `document.permanent_url` downloads it. Its `state` is `processed`
  once it's uploaded or downloaded (`downloading` or `download_failed` while a `document_url` downloads, `converting`
  or `conversion_failed` while an OpenDocument file is converted), and get_template_diff's `document_changed` says
  whether it was edited.
- get_template_page_images returns a 409 for a Word template, whose pages are only laid out when a document is made.
- create_template_preview previews Word templates too: images of the pages of the PDF that the template's Word
  document makes with your data. A DocSpring server that can't convert Word documents to PDF returns a 409.

### 4.2.0

<div class="mt-2.5 text-sm text-gray-500 dark:text-gray-400">Released on Oct 30, 2026</div>

- The first release of the Rust SDK, for API v2. `docspring::Client` has an async method for every operation (the
  `docspring::Api` trait), and each one takes its parameters from a builder, such as
  `docspring::CreateSubmissionParams::builder()`. Requires Rust 1.88 or later.
- `docspring::Client::builder()` takes the API token and the host or region, and `docspring::Client::from_env()` reads
  them from `DOCSPRING_TOKEN_ID`, `DOCSPRING_TOKEN_SECRET`, and `DOCSPRING_HOST` or `DOCSPRING_REGION` (`US` or `EU`).
- Every request is checked against the API's request schemas before it's sent: one the API would reject fails with
  `docspring::Error::RequestValidation`, which lists each problem. `validate_requests(false)` on the client builder
  turns this off.
- An error response is decoded into the operation's error type, by its status code.
- Enums are open: a value this version doesn't know yet, such as a new submission state, is read as `Unknown(String)`
  instead of failing the response.
- `docspring::verify_webhook_signature(payload, signature_header, secret)` checks a webhook request's
  `X-DocSpring-Signature` header. Pass it the request body exactly as it was received.
- The `mockall` feature adds `docspring::MockApi`, a mock of the `Api` trait for your tests. HTTPS uses rustls by
  default. For the system's TLS library, turn off the default features and turn on `native-tls`.
