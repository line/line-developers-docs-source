# Respond to suspected channel credential leaks

This page explains what to do if you suspect that channel access tokens, channel secrets, or other [credentials](https://developers.line.biz/en/docs/basics/credential-leak-overview/#credentials-covered) have leaked from servers, source code repositories, logs, or other environments you manage.

For more information about the types of credentials and the impact of leaks, see [Channel credentials and the impact of leaks](https://developers.line.biz/en/docs/basics/credential-leak-overview/).

If you suspect a credential leak, follow these steps:

<!-- table of contents -->

## 1. Identify the affected credentials and services 

First, identify the following:

- Channels that use the potentially leaked credentials
- Types of credentials that may have leaked
- Applications and external services that use those credentials

Reissuing or invalidating credentials may cause API calls, webhook signature verification, or other operations to fail in services that still use the old credentials.

If multiple services use the same credentials, work with the people responsible for each service to coordinate credential replacement and check the impact on each service.

Investigate the cause of the leak while invalidating the credentials. To prevent another leak, store new credentials in an environment where you've addressed the cause of the leak.

<!-- warning start -->

**You must take action if you suspect a credential leak**

Removing potentially leaked credentials from your source code, logs, or systems doesn't invalidate them. To prevent unauthorized operations on the channel, invalidate or reissue the credentials as described in [2. Respond according to the credential type](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/#respond-to-affected-credentials).

<!-- warning end -->

## 2. Respond according to the credential type 

Take action on all credentials that may have leaked, according to their type.

If a channel secret or the private key of an assertion signing key leaks, a third party may issue new channel access tokens. You must take action even if existing channel access tokens haven't leaked.

| Credential that may have leaked | Action |
| --- | --- |
| Channel secret | See [Respond to suspected third-party issuance of channel access tokens](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/). |
| Private key of an assertion signing key | See [Respond to suspected third-party issuance of channel access tokens](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/). |
| Channel access token | See [Revoke and reissue channel access tokens](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/#revoke-and-reissue-channel-access-tokens) on this page. |

### Revoke and reissue channel access tokens 

If you suspect a channel access token leak, take the following action based on the token type:

| Channel access token type | Action |
| --- | --- |
| [Short-lived channel access token](https://developers.line.biz/en/docs/basics/channel-access-token/#short-lived-channel-access-token) | Call the [Revoke short-lived or long-lived channel access token](https://developers.line.biz/en/reference/messaging-api/#revoke-longlived-or-shortlived-channel-access-token) endpoint to revoke all channel access tokens that may have leaked. |
| [Long-lived channel access token](https://developers.line.biz/en/docs/basics/channel-access-token/#long-lived-channel-access-token) | Call the [Revoke short-lived or long-lived channel access token](https://developers.line.biz/en/reference/messaging-api/#revoke-longlived-or-shortlived-channel-access-token) endpoint to revoke the channel access token that may have leaked. Alternatively, [reissue the channel access token in the LINE Developers Console](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/#reissue-longlived-channel-access-tokens) to invalidate the currently active token. |
| [Channel access token with a user-specified expiration (channel access token v2.1)](https://developers.line.biz/en/docs/basics/channel-access-token/#user-specified-expiration) | Call the [Revoke channel access token v2.1](https://developers.line.biz/en/reference/messaging-api/#revoke-channel-access-token-v2-1) endpoint to revoke all channel access tokens that may have leaked. |
| [Stateless channel access token](https://developers.line.biz/en/docs/basics/channel-access-token/#stateless-channel-access-token) | [Issue a new stateless channel access token](https://developers.line.biz/en/reference/messaging-api/#issue-stateless-channel-access-token) and replace the old one in the services that use it. You can't revoke the old channel access token. It expires 15 minutes after issuance. |

After revoking the channel access tokens, issue new ones. Then replace the old channel access tokens with the new ones in the services that use them.

#### Reissue a long-lived channel access token 

Long-lived channel access tokens can only be issued in the [LINE Developers Console](https://developers.line.biz/console/). If you suspect a leak or misuse, reissue the token from the Messaging API channel's **Messaging API** tab. Reissuing the token invalidates the currently active token, even if you don't have its value.

You can specify how long the old channel access token remains valid when you reissue it. To prevent misuse, we strongly recommend invalidating the old channel access token immediately.

## 3. Review settings and login history 

Review the LINE Developers Console settings and your Business ID login history for unexpected setting changes or logins you don't recognize.

### Review LINE Developers Console settings 

Check the [LINE Developers Console](https://developers.line.biz/console/) for unexpected setting changes or added developers. Use the following examples as a guide and check the settings relevant to your channel type and features:

| Setting | What to check |
| --- | --- |
| **Roles** tabs for the provider and channel | Unexpected additions of developers or changes to their roles |
| The channel's **Basic settings** tab | Unexpected changes to **Email address** or any assertion signing keys you don't recognize |
| **Messaging API** tab for a Messaging API channel | Unexpected changes to **Webhook URL** or **Use webhook** |
| **LINE Login** tab for a LINE Login channel | Unexpected additions or changes to **Callback URL** |
| **LIFF** tab for a LINE Login channel | Unexpected additions or changes to LIFF apps |

For Messaging API channels, a channel access token can be used to call the [Set webhook endpoint URL](https://developers.line.biz/en/reference/messaging-api/#set-webhook-endpoint-url) endpoint. If you suspect a channel access token leak, also check that the webhook URL points to the intended destination.

If you find unexpected settings, check with the people responsible for the service, then remove permissions or correct the settings. For more information about changing roles, see [Managing roles](https://developers.line.biz/en/docs/line-developers-console/managing-roles/) in the LINE Developers Console documentation.

### Review your Business ID login history 

Review the login history for the Business ID you use to log in to the LINE Developers Console. Check for logins you don't recognize. After logging in to the [LINE Developers Console](https://developers.line.biz/console/), follow these steps to check your login history:

1. Click **Go to Business ID Profile** on the [profile screen](https://developers.line.biz/console/profile/) in the LINE Developers Console to open your Business ID profile page.
1. Click **Manage access and devices** under the "Access information" section at the bottom of the page.
1. Click **Login history** in the description on the "Manage access and devices" screen.

For more information about the items in your login history, see [Login history](https://help2.line.me/business_id/web/?lang=en&contentId=200000543) in the Business ID Help Center.

If you find a login you don't recognize, follow the instructions in [My Business ID may have been logged in to without my authorization](https://help2.line.me/business_id/web/?lang=en&contentId=200000840).

Your Business ID login history alone can't tell you whether a channel access token has been misused.

## 4. Verify the results 

After taking action on the credentials, verify that the old channel access tokens are invalid and that services work correctly with the new credentials.

### Verify that old channel access tokens are invalid 

If you have the old channel access tokens, verify their validity after revoking or reissuing them. Don't rely only on a successful revocation request.

The endpoint used for verification depends on the type of channel access token. For more information, see the following endpoints in the Messaging API reference:

| Channel access token type | Validity verification method |
| --- | --- |
| Channel access token v2.1 | [Verify the validity of the channel access token v2.1](https://developers.line.biz/en/reference/messaging-api/#verify-channel-access-token-v2-1) |
| Short-lived or long-lived channel access token | [Verify the validity of short-lived and long-lived channel access tokens](https://developers.line.biz/en/reference/messaging-api/#verify-channel-access-token) |

Specify the old channel access token value and confirm that the response indicates it's invalid or expired. For more information about interpreting the response, see [Notes on verifying channel access token invalidation](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/#notes-on-verifying-revocation).

<!-- note start -->

**Verifying that a stateless channel access token has expired**

You can't verify stateless channel access tokens using the validity verification endpoints. If you know when the token was issued, confirm that 15 minutes have passed since issuance.

If you suspect that a third party issued tokens and don't know when, [update all potentially leaked credentials used to issue tokens](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#update-issuance-credentials). Confirm that 15 minutes have passed since you stopped the third party from issuing new tokens.

<!-- note end -->

#### Notes on verifying channel access token invalidation 

- Validity verification endpoints also return HTTP status code `400` when the format of a channel access token is incorrect. Check both the channel access token value you specified and the error response.
- Revocation endpoints return a successful response with HTTP status code `200` even if the specified channel access token is already invalid.

### Verify that services work with the new credentials 

After replacing the credentials, verify that the following operations work for each service, as applicable:

- API calls using the new channel access token
- Webhook signature verification using the new channel secret
- JWT generation and channel access token issuance using the new private key and `kid`

If external services use the same credentials, replace those credentials and verify that the services work.
