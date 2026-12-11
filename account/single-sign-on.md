---
title: Single Sign-On (SSO)
description: Let your team sign in to DocSpring through Okta, Microsoft Entra ID, Google Workspace or another SAML or OpenID Connect identity provider, require it for everyone at your company's email domains, and create their users when they first sign in.
---

Your team can sign in to DocSpring through your company's identity provider, with SAML 2.0 or OpenID Connect. Okta,
Microsoft Entra ID, Google Workspace, OneLogin, JumpCloud, Auth0 and most other providers support one or both.
Single sign-on is included on every plan, including the free Developer plan.

The account's owner sets it up under **Account settings** > **Single sign-on**. Changes there ask for your password again (or
a fresh sign-in with Google, GitHub or your identity provider) if you haven't entered it in the last 15 minutes.

## 1. Verify your email domains

Your identity provider can only sign in people whose email address is at a domain your account has verified, so it
can't sign anyone in as an address your company doesn't control.

1. Under **Domains**, add each domain your team's email addresses use, such as `example.com`.
2. Add the TXT record DocSpring shows to that domain's DNS. Its value looks like
   `docspring-verification=3f2a…`.
3. Click **Check**. DNS changes can take a few minutes, sometimes an hour, to be seen.

A domain can be verified by one DocSpring account at a time. Subdomains are separate domains: verify
`eu.example.com` as well if some of your team's addresses use it.

## 2. Connect your identity provider

Choose **SAML** or **OpenID Connect**, then click **Set up**. DocSpring shows the values to give your identity
provider.

### SAML

Create a SAML application in your identity provider (in Okta, **Applications** > **Create App Integration** >
**SAML 2.0**; in Microsoft Entra ID, **Enterprise applications** > **New application** > **Create your own
application**) with these settings:

| Setting in your provider                                  | Value                                                |
| --------------------------------------------------------- | ---------------------------------------------------- |
| Single sign-on URL, ACS URL or Reply URL                  | The **Single sign-on URL (ACS URL)** DocSpring shows |
| Audience URI, SP entity ID or Identifier                  | The **Audience URI (SP entity ID)** DocSpring shows  |
| Name ID format                                            | `EmailAddress`                                       |
| Application username, or the claim that holds the name ID | The person's email address                           |

If your provider can read a service provider's metadata, give it the **Metadata URL** instead. DocSpring reads the
person's email address from the name ID or from an `email` attribute, and their name from a `name` attribute, or
`firstName` and `lastName` (the claim names Microsoft Entra ID sends work too).

Then download your provider's SAML metadata (an XML file) and paste it into **Paste your SAML metadata**, which fills
in the sign-on URL, the issuer and the signing certificate. You can also fill those three in yourself. DocSpring
checks the signature of every response with that certificate, and accepts a response only to a sign-in it started:
sign-ins that start from the provider's app dashboard go through DocSpring's **Sign-in link**, which you can add as
the app's tile.

### OpenID Connect

Register DocSpring as a web application in your identity provider, with the **Redirect URI** DocSpring shows as its
sign-in redirect URI. Then fill in:

- **Issuer**: your provider's issuer URL, such as `https://example.okta.com` or
  `https://login.microsoftonline.com/<tenant ID>/v2.0`. DocSpring reads the provider's endpoints from its discovery
  document at that URL.
- **Client ID** and **Client secret** from the application you registered. DocSpring sends the secret as an HTTP
  basic auth header (`client_secret_basic`).

DocSpring asks for the `openid`, `email` and `profile` scopes, and doesn't use an email address that the provider has
marked as unverified.

## 3. Test it and turn it on

Click **Test sign-in**. DocSpring sends you to your identity provider, and shows what the provider sent back (the
email address, name and subject) without signing you out or in as anyone else. Once a test sign-in works for an email
address at one of your verified domains, you can turn on **Turn on single sign-on**.

Changing the provider's settings later turns single sign-on off again until a new test sign-in works.

Your team then signs in with **Sign in with SSO** on the sign-in page, where they enter their work email address, or
with the **Sign-in link** from your provider's app dashboard. The link first shows which DocSpring account it signs
in to, and continues to your identity provider when they click **Continue**.

## Options

- **Create users when they first sign in**: anyone your identity provider lets in, with an email address at one of
  your verified domains, gets a DocSpring user in your account the first time they sign in. When it's off, invite
  people from **Team** first. Users count toward your plan's user limit either way: when you're at the limit, a new
  person can't sign in until you upgrade or remove someone. Someone who already has a user in another DocSpring
  account can't sign in to yours through your provider.
- **Require single sign-on**: people at your verified domains can only sign in through your identity provider. They
  can't sign in with a password, Google or GitHub, and any session they started another way ends. API tokens keep
  working. The account's owner can still sign in with their password, so a problem with your identity provider
  can't lock you out of the account.

Someone who signs in through your identity provider has already proven who they are there, so DocSpring doesn't ask
them for a two-factor code, even when the account requires two-factor authentication. Use your provider's
multi-factor authentication instead.

## Removing single sign-on

**Remove single sign-on** deletes the connection, and your team signs in with their passwords, Google or GitHub again.
People whom single sign-on created have no password yet: they can set one with **Forgot password** on the sign-in
page. Your domains stay verified.
