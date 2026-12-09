---
title: Single Sign-On
description: Let people sign in to DocSpring Enterprise with Okta, Microsoft Entra ID, Google Workspace or another SAML or OpenID Connect provider, set up in an account's settings or for the whole install with environment variables.
sidebar:
  order: 4
---

DocSpring Enterprise can sign people in through your identity provider in two ways. You can use either or both.

|                        | In an account's settings                                               | For the whole install, with environment variables                   |
| ---------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Protocols              | SAML 2.0 or OpenID Connect                                             | OpenID Connect                                                      |
| Who sets it up         | The account's owner, under **Account settings** > **Single sign-on**   | Whoever runs the install, then a restart                            |
| Who can sign in        | People at the email domains the account has verified                   | People your provider lets in                                        |
| New users              | Created in that account when they first sign in (optional)             | Created in `DOCSPRING_OPENID_AUTOJOIN_ACCOUNT_ID`'s account, if set |
| Require single sign-on | Yes, for people at the verified domains                                | No: passwords keep working                                          |
| Admin dashboard        | **Other Resources** > **Single Sign-On** lists it, and can turn it off | Shown on the same page, read-only                                   |

Most installs should use the account's settings: it supports SAML, can require single sign-on, and your team can
change it without a restart. The environment variables suit an install that already uses them, or one that wants a
single provider for every account on it.

## In an account's settings

The account's owner sets it up the same way as on DocSpring's hosted service: follow
[Single Sign-On (SSO)](/docs/account/single-sign-on/). On an Enterprise install, also check these:

- **Your install's address.** The URLs DocSpring shows for your identity provider (the ACS URL, the metadata URL, the
  OpenID Connect redirect URI) use `DOCSPRING_APP_DOMAIN_NAME`, or `DOCSPRING_DOMAIN_NAME` when you haven't set it.
  If you change the domain later, update them in your provider too.
- **Verifying domains.** DocSpring looks up the domain's TXT record from your install, through its DNS resolver. If
  your install can't see your domain's public DNS records, an admin can mark the domain verified instead: in the
  [admin dashboard](/docs/enterprise/admin-users/), open **Other Resources** > **Single Sign-On**, then **SSO
  Domains**, open the domain and click **Mark verified**. Do this only for a domain your company owns: the account's identity provider
  can then sign in, and create, users at that domain.
- **SAML** needs no connection from your install to your identity provider: the provider's metadata is pasted in, and
  people's browsers carry each sign-in between the two. It works on an install without internet access.
- **OpenID Connect** needs your install to reach your provider's issuer URL over HTTPS, with a certificate it trusts.
  For a provider on your private network (your own Keycloak or AD FS), set
  `DOCSPRING_SSO_ALLOW_PRIVATE_ENDPOINTS=true` (it has no effect if you send outbound requests through
  `DOCSPRING_OUTBOUND_HTTP_LAMBDA_FUNCTION`). Without it, DocSpring only connects to public addresses, so an
  account's settings can't be used to reach the rest of your network.
- **If a provider stops working**, the account's owner can still sign in with their password and turn single sign-on
  off. An admin can also turn it off: open **Other Resources** > **Single Sign-On** in the admin dashboard, open the
  account's provider and click **Turn off**. The account's members then sign in with their passwords (people whom
  single sign-on created set one with **Forgot password**) until the owner turns it on again.

## For the whole install, with environment variables

The install-wide provider adds a button for it to the sign-in page, next to the email and password form. It works
with any OpenID Connect provider: Okta, Microsoft Entra ID, Google Workspace, Auth0, Keycloak and most others.

### Set up Okta

1. In the Okta Admin Console, go to **Applications** > **Applications** and click **Create App Integration**. Choose
   **OIDC - OpenID Connect**, then **Web Application**.
2. Set **Sign-in redirect URIs** to `https://<your DocSpring host>/users/auth/openid_connect/callback`. The host is
   `DOCSPRING_APP_DOMAIN_NAME` if you set one, otherwise `DOCSPRING_DOMAIN_NAME`.
3. Under **Assignments**, give the app to the people who use DocSpring, then save it. Copy the **Client ID** and
   **Client secret** from its **General** tab.
4. Set these environment variables on your install, then restart it:

| Setting                               | Value                                                                     |
| ------------------------------------- | ------------------------------------------------------------------------- |
| `DOCSPRING_OPENID_ISSUER`             | Your Okta URL, such as `https://example.okta.com`                         |
| `DOCSPRING_OPENID_CLIENT_ID`          | The app's client ID                                                       |
| `DOCSPRING_OPENID_CLIENT_SECRET`      | The app's client secret                                                   |
| `DOCSPRING_OPENID_REDIRECT_URI`       | The sign-in redirect URI from step 2                                      |
| `DOCSPRING_OPENID_CLIENT_AUTH_METHOD` | `basic`, which is how Okta expects the client secret by default           |
| `DOCSPRING_OPENID_PROVIDER_NAME`      | `Okta`, the name on the sign-in button and on each user's linked accounts |

If you use a custom authorization server in Okta, the issuer is its URL instead, such as
`https://example.okta.com/oauth2/default`.

### Other providers

Register DocSpring as a web application with your provider, using the same redirect URI, and set the same variables.
DocSpring asks for the `openid`, `profile` and `email` scopes and reads the provider's endpoints from its discovery
document at the issuer URL. `DOCSPRING_OPENID_CLIENT_AUTH_METHOD` is `basic` (an HTTP basic auth header), `jwt_bearer`
(a signed JWT), or unset to send the client ID and secret as request parameters: use the one your provider expects.

`DOCSPRING_OPENID_ICON_URL` adds your provider's logo to the button. For a provider without a discovery document, see
`DOCSPRING_OPENID_DISCOVERY` on the
[Environment variables](/docs/enterprise/configuration/environment-variables/#security-and-sign-in) page.

### How people sign in

DocSpring matches people by the email address your provider sends, and only uses an address the provider hasn't
marked as unverified.

- **Someone who already has a DocSpring user** signs in with their password the first time, then links your provider
  under **Your profile** > **Security** > **Linked accounts**. After that, the button signs them in. With
  `DOCSPRING_OPENID_AUTOLINK_ACCOUNTS=true`, the first sign-in with the button links them instead. People who use
  two-factor authentication still enter their code.
- **Someone new** who signs in with the button gets a user in your account when you set
  `DOCSPRING_OPENID_AUTOJOIN_ACCOUNT_ID` to your account's ID (`acc_...`, on the account's page in the
  [admin dashboard](/docs/enterprise/admin-users/)). Without it, the sign-in page's button doesn't create users:
  invite them to your account, and they link your provider once they've signed in.

People can still sign in with an email address and password as well: the install-wide provider can't require single
sign-on. To require it, set it up in the account's settings.

## Using both

The sign-in page then shows the install-wide provider's button, and **Sign in with SSO** for accounts that set up
their own. When an account requires single sign-on, people at its verified domains sign in only through the account's
provider: the install-wide button no longer signs them in.
