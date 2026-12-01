# チャネルの認証情報の種類と漏えいした場合の影響

このページでは、保護が必要となる重要なチャネルの認証情報の種類と、それらが漏えいした場合の影響について説明します。

認証情報の漏えいが疑われる場合の対応について詳しくは、「[チャネルの認証情報の漏えいが疑われる場合の対応](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/)」を参照してください。

<!-- table of contents -->

## 保護が必要な認証情報 

「チャネルの認証情報の漏えい対策」では、保護が必要となる以下の情報を「認証情報」と呼びます。

- [チャネルアクセストークン](https://developers.line.biz/ja/glossary/#channel-access-token)
- [チャネルシークレット](https://developers.line.biz/ja/glossary/#channel-secret)
- JSON Web Token（JWT）の署名に使用する[アサーション署名キーの秘密鍵](https://developers.line.biz/ja/docs/messaging-api/generate-json-web-token/)

<!-- tip start -->

**チャネルIDについて**

チャネルIDは[LINEログインの認可リクエスト](https://developers.line.biz/ja/docs/line-login/integrate-line-login/#making-an-authorization-request)の`client_id`や、LIFFアプリやLINEミニアプリの[LIFF URL](https://developers.line.biz/ja/docs/liff/opening-liff-app/#create-a-liff-url)に含まれ、ユーザーに公開される値です。そのため、「チャネルの認証情報の漏えい対策」で扱われる認証情報には含めません。

なお、チャネルIDを後から変更することはできません。

<!-- tip end -->

## チャネルの認証情報が漏えいした場合の影響 

チャネルの認証情報が漏えいすると、重大な影響が生じるおそれがあります。

### チャネルアクセストークンが漏えいした場合の影響 

チャネルアクセストークンが漏えいすると、第三者がそのチャネルアクセストークンを用いて、チャネルを不正に操作できるようになります。たとえば、以下のような意図しない操作が行われる可能性があります。

- Messaging APIチャネルの場合
  - LINE公式アカウントから、友だちに不審なメッセージが一斉送信される。
  - Webhook URLが変更され、ユーザーからのメッセージなどの情報が第三者のサーバーに送信される。
  - APIで取得可能なユーザーのプロフィール情報や、画像、動画などのコンテンツが取得される。
  - リッチメニューが意図しない内容に差し替えられたり、削除されたりする。
- LINEログインチャネルの場合
  - 第三者が作成したLIFFアプリが追加される。
  - LIFFアプリが削除される。
- LINEミニアプリチャネルの場合
  - アプリ内課金におけるWebhookイベント履歴が取得される。

上記以外にも重大な影響が生じる可能性があります。

### チャネルシークレットが漏えいした場合の影響 

チャネルシークレットが漏えいすると、第三者が短期のチャネルアクセストークンやステートレスチャネルアクセストークンを発行し、APIを不正に利用する可能性があります。

### アサーション署名キーの秘密鍵が漏えいした場合の影響 

アサーション署名キーの秘密鍵が漏えいすると、第三者がチャネルアクセストークンv2.1やステートレスチャネルアクセストークンを発行し、APIを不正に利用する可能性があります。

## 漏えいが疑われる場合の対応 

認証情報の漏えいが疑われる場合は、「[チャネルの認証情報の漏えいが疑われる場合の対応](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/)」に従って対処してください。
