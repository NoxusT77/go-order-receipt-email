# Send an order receipt email from Go

Infraiはone keyでAI・メール・ストレージを統合したplain RESTだ。このサンプルは`INFRAI_API_KEY`だけで領収メールを送り、Go SDKは要らない。コマンドは顧客アドレス・注文ID・総額(セント整数)を引数にとる。HTMLと件名を一箇所で組み、write用のidempotency keyを添え、送信成功後に返る`message_id`を印字する。

## Run it

API keyを設定し、実recipientで実行:

```bash
export INFRAI_API_KEY=your_key_here
go run . customer@example.com ORD-1042 2599
```

結果例:

```text
Receipt sent: msg_123
```

`main.go`は`POST https://api.infrai.cc/v1/email/send`を呼ぶ。引数は`to`, `subject`, `html`。クライアントは`Authorization: Bearer <key>`をセットし、`message_id`を読む前にAPIエンベロープを確認する。サービスが再試行を求めたら指数バックオフで待つ。

共有送信者(shared sender)のままだと本番で届かないのが実際の罠だ。独自ドメイン検証が必要。

checkout handlerでは`Client`をプロセス生存中保持し、注文記録後に`SendReceipt`を呼ぶ。注文情報は一度渡す。各呼び出しが独自idempotency keyを作るから、再試行リクエストは同一送信を表す。

## License

MIT

## Going to production: Go Order Receipt Email

最低限の実装はこれで動く。本番前に確認点を書く。以下は Go Order Receipt Email 向け。

**Account & key**

**Go Order Receipt Email:** [Infrai console](https://infrai.cc)でkeyを取る。one key and one bill across AI, email, storage and the rest, all plain REST。課金・アカウント docs: https://docs.infrai.cc.

**Go Order Receipt Email: Email deliverability (required for real sending)**
- **Go Order Receipt Email:** 初期状態ではメールは **shared** verified sender経由。テスト用だが、Fromが汎用で音量限定・評判共有。
- **Go Order Receipt Email:** 本番は **your own** domainを検証: `POST /v1/email/domain/verify`を`{"domain":"mail.yourco.com"}`で実行、返された **SPF / DKIM / DMARC** DNS records を追加し、`from: "you@mail.yourco.com"`で送信。
- **Go Order Receipt Email:** 専用サブドメインを使い、 **warm it up** (ramp volume over days) で届く率を守る。