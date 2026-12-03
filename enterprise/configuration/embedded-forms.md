---
title: Embedded Forms
description: Load Web Forms JS, Visual Forms JS, Signature Requests JS and the embedded template editor from a DocSpring Enterprise install, and point them at it.
sidebar:
  order: 3
---

The JavaScript libraries that put DocSpring forms and the template editor on a website talk to our hosted service by
default. On a page that uses your install, load them from it and tell them where it is.

## Load the libraries from your install

Your install serves the version of each library that matches it:

| Library                                                                  | Script                               | Stylesheet                      |
| ------------------------------------------------------------------------ | ------------------------------------ | ------------------------------- |
| [Web Forms JS](/docs/forms/js-libraries/web-forms-js/)                   | `/assets/embed/web_form.js`          | `/assets/embed/web_form.css`    |
| [Visual Forms JS](/docs/forms/js-libraries/visual-forms-js/)             | `/assets/embed/visual_form.js`       | `/assets/embed/visual_form.css` |
| [Signature Requests JS](/docs/forms/js-libraries/signature-requests-js/) | `/assets/embed/signature_request.js` |                                 |
| [Template Editor JS](/docs/guides/embedded-template-editor/)             | `/assets/embed/template_editor.js`   |                                 |

For example, `https://docspring.example.com/assets/embed/web_form.js`. Loading them from your install rather than our
CDN keeps them in step with your install's version, and works where visitors can't reach the internet. Your install's
own hosted forms load Web Forms JS from it.

## Point them at your install

Tell each library your install's address before it creates a form:

- **Visual Forms JS, Signature Requests JS and Template Editor JS:** pass `host` with your install's address, as in
  `DocSpring.createVisualForm('.form', { templateId: 'tpl_123456', host: 'https://docspring.example.com' })`. If your
  app and API have [separate host names](/docs/enterprise/configuration/domains-and-https/#separate-host-names), pass
  `appHost` with the app's instead.
- **Web Forms JS:** set `DocSpring.appHost = "docspring.example.com"` (your app's host name) before you call
  `DocSpring.createWebForm()`.

## Content Security Policy

If the page that embeds a form has a Content-Security-Policy, allow your install's host names wherever the
[Content Security Policy](/docs/forms/js-libraries/content-security-policy/) page lists `app.docspring.com`,
`api.docspring.com` and `cdn.docspring.com`.
