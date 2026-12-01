# Channel credentials and the impact of leaks

This page explains which channel credentials must be protected and what can happen if they leak.

For more information about responding to a suspected credential leak, see [Respond to suspected channel credential leaks](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/).

<!-- table of contents -->

## Credentials that must be protected 

In "Channel credential leak response", "credentials" refers to the following information that must be protected:

- [Channel access tokens](https://developers.line.biz/en/glossary/#channel-access-token)
- [Channel secrets](https://developers.line.biz/en/glossary/#channel-secret)
- [Private keys of assertion signing keys](https://developers.line.biz/en/docs/messaging-api/generate-json-web-token/) used to sign a JSON Web Token (JWT)

<!-- tip start -->

**About channel IDs**

Channel IDs are publicly visible values included in the `client_id` parameter of [LINE Login authorization requests](https://developers.line.biz/en/docs/line-login/integrate-line-login/#making-an-authorization-request) and in [LIFF URLs](https://developers.line.biz/en/docs/liff/opening-liff-app/#create-a-liff-url) for LIFF apps and LINE MINI Apps. For this reason, channel IDs aren't included in the credentials covered in "Channel credential leak response".

You can't change a channel ID after the channel is created.

<!-- tip end -->

## Impact of channel credential leaks 

Channel credential leaks can have serious consequences.

### Impact of a channel access token leak 

If a channel access token leaks, a third party can use it to perform unauthorized operations on the channel. For example, the following unintended operations may be carried out:

- On a Messaging API channel:
  - Suspicious messages are sent in bulk from your LINE Official Account to users who have added it as a friend.
  - The webhook URL is changed, sending users' messages and other information to a third party's server.
  - User profile information and content such as images and videos that are accessible through the API are retrieved.
  - Rich menus are replaced with unintended content or deleted.
- On a LINE Login channel:
  - LIFF apps created by a third party are added.
  - LIFF apps are deleted.
- On a LINE MINI App channel:
  - Webhook event history related to in-app purchases is retrieved.

Other serious consequences are also possible.

### Impact of a channel secret leak 

If a channel secret leaks, a third party may issue short-lived or stateless channel access tokens and use APIs without authorization.

### Impact of a leak of an assertion signing key's private key 

If the private key of an assertion signing key leaks, a third party may issue channel access tokens v2.1 or stateless channel access tokens and use APIs without authorization.

## Respond to suspected credential leaks 

If you suspect a credential leak, follow the instructions in [Respond to suspected channel credential leaks](https://developers.line.biz/en/docs/basics/responding-to-credential-leaks/).
