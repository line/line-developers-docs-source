# チャネルの認証情報の漏えいが疑われる場合の対応

このページでは、開発者が管理するサーバー、ソースコードのリポジトリ、ログなどから、チャネルアクセストークンやチャネルシークレットなどの[認証情報](https://developers.line.biz/ja/docs/basics/credential-leak-overview/#credentials-covered)が漏えいした疑いがある場合の対応を説明します。

認証情報の種類と漏えいした場合の影響について詳しくは、「[チャネルの認証情報の種類と漏えいした場合の影響](https://developers.line.biz/ja/docs/basics/credential-leak-overview/)」を参照してください。

認証情報の漏えいが疑われる場合は、以下の手順に沿って対処してください。

<!-- table of contents -->

## 1. 影響範囲を確認する 

まず、以下の情報を確認してください。

- 漏えいが疑われる認証情報を使用しているチャネル
- 漏えいが疑われる認証情報の種類
- その認証情報を使用しているアプリケーションや外部サービス

認証情報を再発行または無効化すると、古い認証情報を使用しているサービスでは、APIの呼び出しやWebhookの署名検証などが失敗する可能性があります。

同じ認証情報を複数のサービスで使用している場合は、各サービスの担当者と連携し、差し替え作業とサービスへの影響を確認してください。

認証情報の無効化と並行して、漏えいの原因を調査してください。新しい認証情報が再び漏えいしないよう、漏えいの原因に対処した環境で管理してください。

<!-- warning start -->

**漏えいが疑われる認証情報への対応は必須です**

ソースコードやログ、システム等から漏えいが疑われる認証情報を削除しても、漏えいの可能性がある認証情報は引き続き有効です。第三者がチャネルを不正に操作するのを防ぐには、「[2. 認証情報の種類に応じて対処する](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/#respond-to-affected-credentials)」などに記載の対応を行い、認証情報を無効化したり、再発行したりする必要があります。

<!-- warning end -->

## 2. 認証情報の種類に応じて対処する 

漏えいが疑われるすべての認証情報について、種類に応じた対応を行ってください。

チャネルシークレットやアサーション署名キーの秘密鍵が漏えいすると、第三者がチャネルアクセストークンを新たに発行する可能性があります。発行済みのチャネルアクセストークンが漏えいしていない場合でも、対応が必要です。

| 漏えいが疑われる認証情報 | 対応方法 |
| --- | --- |
| チャネルシークレット | 「[第三者によるチャネルアクセストークンの発行が疑われる場合の対応](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/)」を参照してください。 |
| アサーション署名キーの秘密鍵 | 「[第三者によるチャネルアクセストークンの発行が疑われる場合の対応](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/)」を参照してください。 |
| チャネルアクセストークン | このページの「[チャネルアクセストークンを取り消し、再発行する](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/#revoke-and-reissue-channel-access-tokens)」を参照してください。 |

### チャネルアクセストークンを取り消し、再発行する 

チャネルアクセストークンの漏えいが疑われる場合は、種類に応じて以下のとおり対処してください。

| チャネルアクセストークンの種類 | 対応方法 |
| --- | --- |
| [短期のチャネルアクセストークン](https://developers.line.biz/ja/docs/basics/channel-access-token/#short-lived-channel-access-token) | [短期または長期のチャネルアクセストークンを取り消す](https://developers.line.biz/ja/reference/messaging-api/#revoke-longlived-or-shortlived-channel-access-token)エンドポイントを呼び出し、漏えいが疑われるチャネルアクセストークンをすべて取り消します。 |
| [長期のチャネルアクセストークン](https://developers.line.biz/ja/docs/basics/channel-access-token/#long-lived-channel-access-token) | [短期または長期のチャネルアクセストークンを取り消す](https://developers.line.biz/ja/reference/messaging-api/#revoke-longlived-or-shortlived-channel-access-token)エンドポイントを呼び出し、漏えいが疑われるチャネルアクセストークンを取り消します。または、[LINE Developersコンソールで再発行](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/#reissue-longlived-channel-access-tokens)することでも無効化できます。 |
| [任意の有効期間を指定できるチャネルアクセストークン（チャネルアクセストークンv2.1）](https://developers.line.biz/ja/docs/basics/channel-access-token/#user-specified-expiration) | [チャネルアクセストークンv2.1を取り消す](https://developers.line.biz/ja/reference/messaging-api/#revoke-channel-access-token-v2-1)エンドポイントを呼び出し、漏えいが疑われるチャネルアクセストークンをすべて取り消します。 |
| [ステートレスチャネルアクセストークン](https://developers.line.biz/ja/docs/basics/channel-access-token/#stateless-channel-access-token) | [新しいステートレスチャネルアクセストークンを発行](https://developers.line.biz/ja/reference/messaging-api/#issue-stateless-channel-access-token)し、利用先のサービスで差し替えます。古いチャネルアクセストークンは取り消せず、発行から15分で失効します。 |

チャネルアクセストークンの取り消しが完了したら、新しいものを発行してください。発行後に利用先のサービスで、古いチャネルアクセストークンを新しいものに差し替えてください。

#### 長期のチャネルアクセストークンを再発行する 

長期のチャネルアクセストークンは、[LINE Developersコンソール](https://developers.line.biz/console/)でのみ発行できます。漏えいや不正利用が疑われる場合は、Messaging APIチャネルにある［**Messaging API設定**］タブで再発行してください。現在有効なチャネルアクセストークンが手元になくても、再発行することで無効化できます。

再発行時は、古いチャネルアクセストークンを無効化するまでの時間を指定できます。不正利用を防ぐため、即時無効化を強く推奨します。

## 3. 設定とログイン履歴を確認する 

意図しない設定変更や身に覚えのないログインがないか、LINE Developersコンソールの設定とビジネスIDのログイン履歴を確認してください。

### LINE Developersコンソールの設定を確認する 

[LINE Developersコンソール](https://developers.line.biz/console/)で、意図しない設定変更や開発者の追加がないか確認してください。以下の例を参考に、チャネルの種類や利用している機能に応じた項目を確認してください。

| 確認する設定 | 確認内容 |
| --- | --- |
| プロバイダーとチャネルの［**権限設定**］タブ | 意図しない開発者の追加や権限変更の有無 |
| チャネルの［**チャネル基本設定**］タブ | ［**メールアドレス**］の意図しない変更や、アサーション署名キーの意図しない登録の有無 |
| Messaging APIチャネルの［**Messaging API設定**］タブ | ［**Webhook URL**］や［**Webhookの利用**］の意図しない変更の有無 |
| LINEログインチャネルの［**LINEログイン設定**］タブ | ［**コールバックURL**］の意図しない追加や変更の有無 |
| LINEログインチャネルの［**LIFF**］タブ | LIFFアプリの意図しない追加や変更の有無 |

Messaging APIチャネルでは、チャネルアクセストークンを使って、[WebhookエンドポイントのURLを設定する](https://developers.line.biz/ja/reference/messaging-api/#set-webhook-endpoint-url)エンドポイントを呼び出すことができます。チャネルアクセストークンの漏えいが疑われる場合は、Webhook URLが意図した送信先になっていることも確認してください。

意図しない設定を見つけた場合は、サービスの担当者に確認したうえで、権限の削除や設定の修正を行ってください。権限の変更方法について詳しくは、『LINE Developersコンソールドキュメント』の「[権限を管理する](https://developers.line.biz/ja/docs/line-developers-console/managing-roles/)」を参照してください。

### ビジネスIDのログイン履歴を確認する 

LINE Developersコンソールへのログインに使用しているビジネスIDに、身に覚えのないログインがないか確認してください。[LINE Developersコンソール](https://developers.line.biz/console/)にログイン後、次の手順でログイン履歴を確認できます。

1. LINE Developersコンソールの[プロフィール画面](https://developers.line.biz/console/profile/)にある［**ビジネスIDプロフィールに移動**］ボタンをクリックし、ビジネスIDのプロフィールページを開きます。
1. ページ下部の「アクセス情報」にある［**アクセスとデバイスの管理**］をクリックします。
1. 「アクセスとデバイスの管理」画面の説明文にある［**ログイン履歴**］をクリックします。

ログイン履歴の各項目について詳しくは、ビジネスIDのヘルプセンターの「[ログイン履歴とは？](https://help2.line.me/business_id/web/?lang=ja&contentId=200000543)」を参照してください。

身に覚えのないログインを見つけた場合は、「[ビジネスIDに不正ログインされた可能性がある](https://help2.line.me/business_id/web/?lang=ja&contentId=200000840)」に従って対処してください。

ビジネスIDのログイン履歴だけでは、チャネルアクセストークンの不正利用の有無は確認できません。

## 4. 対応結果を確認する 

認証情報への対処後は、古いチャネルアクセストークンが無効になっていることと、新しい認証情報でサービスが正常に動作することを確認してください。

### 古いチャネルアクセストークンが無効になったことを確認する 

古いチャネルアクセストークンが手元にある場合は、取り消しや再発行の後に有効性を検証してください。取り消しリクエストの成功だけで判断しないでください。

検証に使用するエンドポイントは、チャネルアクセストークンの種類によって異なります。詳しくは、以下の『Messaging APIリファレンス』を参照してください。

| チャネルアクセストークンの種類 | 有効性の検証方法 |
| --- | --- |
| チャネルアクセストークンv2.1 | [チャネルアクセストークンv2.1の有効性を検証する](https://developers.line.biz/ja/reference/messaging-api/#verify-channel-access-token-v2-1) |
| 短期または長期のチャネルアクセストークン | [短期または長期のチャネルアクセストークンの有効性を検証する](https://developers.line.biz/ja/reference/messaging-api/#verify-channel-access-token) |

古いチャネルアクセストークンの値を指定し、無効または有効期限切れと判定されることを確認してください。レスポンスの確認について詳しくは、「[チャネルアクセストークンの無効化を確認するときの注意点](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/#notes-on-verifying-revocation)」を参照してください。

<!-- note start -->

**ステートレスチャネルアクセストークンの有効期限切れを確認するには**

ステートレスチャネルアクセストークンは、有効性を検証するエンドポイントでは検証できません。発行時刻が分かる場合は、発行から15分が経過したことを確認してください。

第三者による発行が疑われ、発行時刻が分からない場合は、漏えいが疑われる[発行用の認証情報をすべて更新](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#update-issuance-credentials)してください。第三者による新たな発行を止めてから15分が経過したことを確認してください。

<!-- note end -->

#### チャネルアクセストークンの無効化を確認するときの注意点 

- 有効性を検証するエンドポイントでは、チャネルアクセストークンの形式が誤っている場合にもHTTPステータスコード`400`が返されます。指定したチャネルアクセストークンの値とエラーレスポンスの内容も確認してください。
- 取り消しエンドポイントは、すでに無効なチャネルアクセストークンを指定した場合にも成功を示すHTTPステータスコード`200`のレスポンスを返します。

### 新しい認証情報でサービスが動作することを確認する 

認証情報を差し替えたサービスで、利用している機能に応じて以下が正常に動作することを確認してください。

- 新しいチャネルアクセストークンを使ったAPIの呼び出し
- 新しいチャネルシークレットを使ったWebhookの署名検証
- 新しい秘密鍵と`kid`を使ったJWTの生成とチャネルアクセストークンの発行

同じ認証情報を使用している外部サービスでも、差し替えと動作確認を行ってください。
