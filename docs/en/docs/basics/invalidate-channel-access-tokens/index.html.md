# Respond to suspected third-party issuance of channel access tokens

This page explains how to stop a third party from issuing new channel access tokens and handle tokens that may already have been issued.

If you suspect that a channel secret or the private key of an assertion signing key has leaked, follow the steps below even if you haven't confirmed that a third party has issued channel access tokens. You must also take action on channel access tokens that legitimate services don't use if you suspect that a third party has issued them.

After taking action, follow the instructions in [4. Verify the results](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/#verify-service-operation-and-credential-management) to check the validity of old channel access tokens and verify that services work with the new credentials.

<!-- table of contents -->

## Respond according to the credential that may have leaked 

Follow one of the procedures below according to the credential that may have leaked. If you suspect that both the channel secret and the private key of an assertion signing key have leaked, or if you can't identify the leaked credential, follow the [procedure for both credentials](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#respond-to-unknown-credential-leak).

### If you suspect a channel secret leak 

If a channel secret leaks, a third party may issue short-lived or stateless channel access tokens.

Follow these steps to update the channel secret and handle channel access tokens that may already have been issued. Reissuing the channel secret also invalidates all channel access tokens v2.1 used by legitimate services.

1. [Reissue the channel secret](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#reissue-channel-secret) to stop a third party from issuing new channel access tokens.
1. [Invalidate all previously issued short-lived channel access tokens](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#revoke-unknown-shortlived-channel-access-tokens).
1. [Replace channel access tokens used by legitimate services](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#replace-service-channel-access-tokens).

### If you suspect that the private key of an assertion signing key has leaked 

If the private key of an assertion signing key leaks, a third party may issue channel access tokens v2.1 or stateless channel access tokens.

Follow these steps to update the assertion signing key and handle channel access tokens that may already have been issued. To invalidate all issued channel access tokens v2.1, you must reissue the channel secret even if you don't suspect a channel secret leak.

1. [Delete the assertion signing key and switch to a new key pair](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#check-jwt-signing-private-key) to stop a third party from issuing new channel access tokens.
1. Reissue the channel secret to [invalidate all issued channel access tokens v2.1](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#limitations-of-channel-access-token-v2-1).
1. [Replace channel access tokens used by legitimate services](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#replace-service-channel-access-tokens).

### If both the channel secret and the private key of an assertion signing key may have leaked or you can't identify the leaked credential 

If you suspect that both the channel secret and the private key of an assertion signing key have leaked, or you can't identify the credential used by a third party to issue channel access tokens, follow these steps:

1. If you have registered assertion signing keys, [delete the assertion signing keys and switch to new key pairs](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#check-jwt-signing-private-key). If you can't identify the leaked private key, delete all registered assertion signing keys.
1. [Reissue the channel secret](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#reissue-channel-secret) to stop a third party from issuing new channel access tokens and invalidate all issued channel access tokens v2.1.
1. [Invalidate all previously issued short-lived channel access tokens](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#revoke-unknown-shortlived-channel-access-tokens).
1. [Replace channel access tokens used by legitimate services](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#replace-service-channel-access-tokens).

## Update the credentials used for issuance 

Reissue the channel secret or switch to new assertion signing keys to stop a third party from issuing new channel access tokens.

### Reissue the channel secret 

You can view or reissue a channel secret in the LINE Developers Console. You need the [Admin role](https://developers.line.biz/en/docs/line-developers-console/managing-roles/#roles-for-channel) on the channel to reissue the channel secret. If you don't have this role, ask a developer who has the Admin role on the channel to reissue the channel secret.

In the Messaging API, a leaked channel secret may allow a third party to send forged webhooks with valid signatures to your bot server.

Reissuing a channel secret immediately invalidates the old channel secret.

<!-- warning start -->

**Reissuing a channel secret invalidates all issued channel access tokens v2.1**

Reissuing a channel secret immediately invalidates all issued channel access tokens v2.1, including those used by legitimate services.

Channel access tokens v2.1 invalidated by reissuing the channel secret still count toward the issuance limit of 30 tokens until their original expiration times. If the limit has been reached, you can't immediately issue new channel access tokens v2.1, which may affect service recovery.

<!-- warning end -->

Follow these steps to reissue the channel secret:

1. Log in to the [LINE Developers Console](https://developers.line.biz/console/) and open the channel.
1. On the **Basic settings** tab, click the **Issue** button in the channel secret section.
1. Set the new channel secret in the applications and external services that use the channel.

#### Actions after reissuing the channel secret 

After reissuing the channel secret, follow the instructions for the applicable token types in [Handle channel access tokens that a third party may have issued](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#respond-to-issued-channel-access-tokens).

If you use the Messaging API, also update the channel secret used to verify webhook signatures on your bot server. For more information, see [Verify webhook signature](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/) in the Messaging API documentation.

### Delete the assertion signing key and switch to a new key pair 

You need the [Admin role](https://developers.line.biz/en/docs/line-developers-console/managing-roles/#roles-for-channel) on the channel to delete or register assertion signing keys.

If you suspect that a private key used to sign a JWT for issuing channel access tokens v2.1 or stateless channel access tokens has leaked, follow these steps:

1. In the [LINE Developers Console](https://developers.line.biz/console/), open the channel's **Basic settings** tab. In the assertion signing key section, delete the key associated with the potentially leaked private key. If you can't identify the leaked private key, delete all registered assertion signing keys.
1. For each deleted key that a service still needs, [generate a new key pair and register the public key](https://developers.line.biz/en/docs/messaging-api/generate-json-web-token/#create-an-assertion-signing-key).
1. Update the private key and `kid` used by each service.

<!-- warning start -->

**Deleting an assertion signing key doesn't invalidate issued channel access tokens**

Deleting an assertion signing key stops new channel access tokens from being issued using the leaked private key. However, it doesn't invalidate channel access tokens v2.1 or stateless channel access tokens that have already been issued. You must take action on issued channel access tokens as described in [Handle channel access tokens that a third party may have issued](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#respond-to-issued-channel-access-tokens).

<!-- warning end -->

## Handle channel access tokens that a third party may have issued 

Take the following actions according to the channel access token type.

### Invalidate all previously issued short-lived channel access tokens 

Perform this procedure after reissuing the channel secret to stop a third party from issuing new channel access tokens.

When the number of short-lived channel access tokens exceeds the limit of 30 per channel, the oldest channel access token is revoked. You can therefore invalidate all previously issued short-lived channel access tokens by [issuing 30 new short-lived channel access tokens](https://developers.line.biz/en/reference/messaging-api/#issue-shortlived-channel-access-token) for the same channel, even if you don't know which channel access tokens to revoke.

Don't revoke any of the new channel access tokens until you've issued all 30.

This procedure also invalidates the short-lived channel access tokens currently used by your services.

### Invalidate all issued channel access tokens v2.1 

[Reissuing the channel secret](https://developers.line.biz/en/docs/basics/invalidate-channel-access-tokens/#reissue-channel-secret) immediately invalidates all issued channel access tokens v2.1, including those used by legitimate services. Deleting an assertion signing key alone doesn't invalidate issued channel access tokens v2.1.

Channel access tokens v2.1 invalidated by reissuing the channel secret still count toward the issuance limit of 30 tokens until their original expiration times. If the limit has been reached, you can't immediately issue new channel access tokens v2.1, which may affect service recovery.

### About issued stateless channel access tokens 

You can't revoke stateless channel access tokens that have already been issued. They remain valid for 15 minutes after issuance. Deleting assertion signing keys or reissuing the channel secret doesn't invalidate previously issued stateless channel access tokens.

## Replace channel access tokens used by legitimate services 

After updating the affected credentials and invalidating revocable channel access tokens, take the following action on channel access tokens used by legitimate services:

| Channel access token type | Action |
| --- | --- |
| Short-lived channel access token | If you issued 30 short-lived channel access tokens, select the ones to use in legitimate services and replace the old ones. |
| Channel access token v2.1 | [Issue new channel access tokens v2.1](https://developers.line.biz/en/reference/messaging-api/#issue-channel-access-token-v2-1), then replace the old tokens with the new ones in all services that use them. |
| Stateless channel access token | Use the updated channel secret, or the updated private key and `kid`, to [issue new stateless channel access tokens](https://developers.line.biz/en/reference/messaging-api/#issue-stateless-channel-access-token). Then replace the old tokens with the new ones in the services that use them. |

If you issued 30 short-lived channel access tokens, revoke any you no longer need, keeping those used by legitimate services.
