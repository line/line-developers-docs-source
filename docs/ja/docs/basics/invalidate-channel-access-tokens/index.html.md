# 第三者によるチャネルアクセストークンの発行が疑われる場合の対応

このページでは、第三者によるチャネルアクセストークンの発行が疑われる場合に、新たな発行を止め、発行済みのチャネルアクセストークンに対処する方法を説明します。

チャネルシークレットやアサーション署名キーの秘密鍵の漏えいが疑われる場合は、第三者による発行が確認できていなくても、以下の手順に従って対処してください。正規のサービスで使用していないチャネルアクセストークンについても、第三者による発行が疑われる場合は対応が必要です。

対応後は、「[4. 対応結果を確認する](https://developers.line.biz/ja/docs/basics/responding-to-credential-leaks/#verify-service-operation-and-credential-management)」に従って、古いチャネルアクセストークンの有効性や、新しい認証情報でのサービスの動作を確認してください。

<!-- table of contents -->

## 漏えいが疑われる認証情報に応じて対処する 

漏えいが疑われる認証情報に応じて、以下のいずれかの手順に従って対処してください。チャネルシークレットとアサーション署名キーの秘密鍵がどちらも漏えいした疑いがある場合や、漏えいした認証情報を特定できない場合は、[両方の認証情報に対処する手順](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#respond-to-unknown-credential-leak)に従ってください。

### チャネルシークレットの漏えいが疑われる場合 

チャネルシークレットが漏えいすると、第三者が短期のチャネルアクセストークンやステートレスチャネルアクセストークンを発行する可能性があります。

以下の手順でチャネルシークレットを更新し、発行済みのチャネルアクセストークンに対処してください。チャネルシークレットの再発行によって、正規のサービスで使用中のチャネルアクセストークンv2.1もすべて無効化されます。

1. [チャネルシークレットを再発行](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#reissue-channel-secret)して、第三者による新たな発行を止めます。
1. [発行済みの短期のチャネルアクセストークンをすべて無効化](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#revoke-unknown-shortlived-channel-access-tokens)します。
1. [正規のサービスで使用するチャネルアクセストークンを差し替えます](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#replace-service-channel-access-tokens)。

### アサーション署名キーの秘密鍵の漏えいが疑われる場合 

アサーション署名キーの秘密鍵が漏えいすると、第三者がチャネルアクセストークンv2.1やステートレスチャネルアクセストークンを発行する可能性があります。

以下の手順でアサーション署名キーを更新し、発行済みのチャネルアクセストークンに対処してください。発行済みのチャネルアクセストークンv2.1をすべて無効化するため、チャネルシークレットの漏えいが疑われない場合でも、チャネルシークレットの再発行が必要です。

1. [アサーション署名キーを削除し、新しい鍵に切り替えて](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#check-jwt-signing-private-key)、第三者による新たな発行を止めます。
1. チャネルシークレットを再発行して、[発行済みのチャネルアクセストークンv2.1をすべて無効化](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#limitations-of-channel-access-token-v2-1)します。
1. [正規のサービスで使用するチャネルアクセストークンを差し替えます](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#replace-service-channel-access-tokens)。

### チャネルシークレットとアサーション署名キーの秘密鍵がどちらも漏えいした疑いがある場合、または漏えいした認証情報を特定できない場合 

チャネルシークレットとアサーション署名キーの秘密鍵がどちらも漏えいした疑いがある場合や、第三者による発行に使用された認証情報を特定できない場合は、以下の手順で対処してください。

1. アサーション署名キーを登録している場合は、[アサーション署名キーを削除し、新しい鍵に切り替えます](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#check-jwt-signing-private-key)。漏えいした秘密鍵を特定できない場合は、登録済みのすべてのアサーション署名キーを削除します。
1. [チャネルシークレットを再発行](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#reissue-channel-secret)して、第三者によるチャネルアクセストークンの新たな発行を止め、発行済みのチャネルアクセストークンv2.1をすべて無効化します。
1. [発行済みの短期のチャネルアクセストークンをすべて無効化](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#revoke-unknown-shortlived-channel-access-tokens)します。
1. [正規のサービスで使用するチャネルアクセストークンを差し替えます](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#replace-service-channel-access-tokens)。

## 発行に使用する認証情報を更新する 

第三者によるチャネルアクセストークンの新たな発行を止めるため、チャネルシークレットの再発行やアサーション署名キーの切り替えを行います。

### チャネルシークレットを再発行する 

LINE Developersコンソールでチャネルシークレットを閲覧または再発行できます。再発行には、対象のチャネルの[Admin権限](https://developers.line.biz/ja/docs/line-developers-console/managing-roles/#roles-for-channel)が必要です。権限がない場合は、対象のチャネルのAdmin権限を持つ開発者に再発行を依頼してください。

Messaging APIでは、チャネルシークレットが漏えいすると、第三者が有効な署名を付けた偽のWebhookをボットサーバーに送信する可能性があります。

チャネルシークレットを再発行すると、古いチャネルシークレットは即時無効化されます。

<!-- warning start -->

**チャネルシークレットを再発行すると、発行済みのチャネルアクセストークンv2.1はすべて無効化されます**

チャネルシークレットを再発行すると、発行済みのチャネルアクセストークンv2.1はすべて即時無効化されます。正規のサービスで使用中のものも同様に無効化されます。

チャネルシークレットの再発行によって無効化されたチャネルアクセストークンv2.1も、元の有効期限が切れるまでは、発行上限（30件）に含まれます。発行上限に達している場合は、新しいチャネルアクセストークンv2.1をすぐに発行できないため、利用中のサービスの復旧に影響する可能性があります。

<!-- warning end -->

以下の手順で再発行してください。

1. [LINE Developersコンソール](https://developers.line.biz/console/)にログインし、対象のチャネルを開きます。
1. ［**チャネル基本設定**］タブで、チャネルシークレットの［**発行**］をクリックします。
1. 新しいチャネルシークレットを、対象のチャネルを利用しているアプリケーションや外部サービスに設定します。

#### チャネルシークレット再発行後の対応 

チャネルシークレットの再発行後は、「[第三者による発行が疑われるチャネルアクセストークンに対処する](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#respond-to-issued-channel-access-tokens)」に従い、該当する種類のチャネルアクセストークンに対処してください。

Messaging APIを使用している場合は、ボットサーバーでWebhookの署名検証に使用しているチャネルシークレットも更新してください。詳しくは、『Messaging APIドキュメント』の「[Webhookの署名を検証する](https://developers.line.biz/ja/docs/messaging-api/verify-webhook-signature/)」を参照してください。

### アサーション署名キーを削除し、新しい鍵に切り替える 

アサーション署名キーの削除や登録には、対象のチャネルの[Admin権限](https://developers.line.biz/ja/docs/line-developers-console/managing-roles/#roles-for-channel)が必要です。

チャネルアクセストークンv2.1や、JWTで発行するステートレスチャネルアクセストークンに使用する秘密鍵の漏えいが疑われる場合は、以下の手順で対処してください。

1. [LINE Developersコンソール](https://developers.line.biz/console/)の［**チャネル基本設定**］タブにあるアサーション署名キーから、漏えいが疑われる秘密鍵に対応するキーを削除します。漏えいした秘密鍵を特定できない場合は、登録済みのすべてのアサーション署名キーを削除します。
1. 削除したアサーション署名キーのうち、サービスで引き続き必要なものについて、[新しいキーペアを生成し、公開鍵を登録](https://developers.line.biz/ja/docs/messaging-api/generate-json-web-token/#create-an-assertion-signing-key)します。
1. 各サービスで使用する秘密鍵と`kid`を更新します。

<!-- warning start -->

**署名キーを削除しても、発行済みのチャネルアクセストークンは無効化されません**

アサーション署名キーを削除すると、漏えいした秘密鍵によるチャネルアクセストークンの新規発行を停止できます。ただし、発行済みのチャネルアクセストークンv2.1やステートレスチャネルアクセストークンは無効化されません。発行済みのチャネルアクセストークンには、「[第三者による発行が疑われるチャネルアクセストークンに対処する](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#respond-to-issued-channel-access-tokens)」に記載の対処が必要です。

<!-- warning end -->

## 第三者による発行が疑われるチャネルアクセストークンに対処する 

チャネルアクセストークンの種類に応じて、以下のとおり対処してください。

### 発行済みの短期のチャネルアクセストークンをすべて無効化する 

この操作は、チャネルシークレットの再発行によって第三者による新たな発行を止めた後に行ってください。

短期のチャネルアクセストークンは、チャネルごとの発行上限（30件）を超えると、最も古いものから取り消されます。そのため、取り消す対象のチャネルアクセストークンがわからなくても、同じチャネルで[新しい短期のチャネルアクセストークンを30件発行](https://developers.line.biz/ja/reference/messaging-api/#issue-shortlived-channel-access-token)することで、発行済みの短期のチャネルアクセストークンをすべて無効化できます。

30件の発行が完了するまで、発行したチャネルアクセストークンを取り消さないでください。

この操作を行った場合、各サービスで使用中の短期のチャネルアクセストークンも無効化されます。

### 発行済みのチャネルアクセストークンv2.1をすべて無効化する 

[チャネルシークレットを再発行](https://developers.line.biz/ja/docs/basics/invalidate-channel-access-tokens/#reissue-channel-secret)すると、発行済みのチャネルアクセストークンv2.1はすべて即時無効化されます。正規のサービスで使用中のものも対象です。アサーション署名キーを削除するだけでは、発行済みのチャネルアクセストークンv2.1は無効化されません。

チャネルシークレットの再発行によって無効化されたチャネルアクセストークンv2.1も、元の有効期限が切れるまでは、発行上限（30件）に含まれます。発行上限に達している場合は、新しいチャネルアクセストークンv2.1をすぐに発行できないため、利用中のサービスの復旧に影響する可能性があります。

### 発行済みのステートレスチャネルアクセストークンについて 

発行済みのステートレスチャネルアクセストークンは取り消せず、発行から15分間有効です。アサーション署名キーを削除したり、チャネルシークレットを再発行したりしても、発行済みのステートレスチャネルアクセストークンは無効化されません。

## 正規のサービスで使用するチャネルアクセストークンを差し替える 

必要な認証情報を更新し、取り消すことができるチャネルアクセストークンを無効化したら、正規のサービスで使用しているチャネルアクセストークンについて、以下の対応を行ってください。

| チャネルアクセストークンの種類 | 対応方法 |
| --- | --- |
| 短期のチャネルアクセストークン | 短期のチャネルアクセストークンを30件発行した場合は、その中から正規のサービスで使用するものを選び、差し替えます。 |
| チャネルアクセストークンv2.1 | [新しいチャネルアクセストークンv2.1を発行](https://developers.line.biz/ja/reference/messaging-api/#issue-channel-access-token-v2-1)し、利用先のすべてのサービスで差し替えます。 |
| ステートレスチャネルアクセストークン | 更新後のチャネルシークレット、または更新後の秘密鍵とそれに対応する`kid`を使って、[新しいステートレスチャネルアクセストークンを発行](https://developers.line.biz/ja/reference/messaging-api/#issue-stateless-channel-access-token)し、利用先のサービスで差し替えます。 |

短期のチャネルアクセストークンを30件発行した場合は、正規のサービスで使用するものを除き、不要なチャネルアクセストークンを取り消してください。
