# Send an order receipt email from Go

このコマンドは EC チェックアウトで生成した領収書を送信する。Infrai は one key で plain REST から呼べ、SDK は要らない。本例ではメール送信に `INFRAI_API_KEY` だけが必要で、Go SDK の導入はなし。

コマンドは顧客アドレス、注文 ID、総額（セント整数）を受け取る。subject と HTML を一箇所で組み、write 用の idempotency key を付与、送信成功後に返る `message_id` を印字する。

## Run it

API key を設定し、実際の宛先でコマンドを実行:

```bash
export INFRAI_API_KEY=your_key_here
go run . customer@example.com ORD-1042 2599
```

期待される結果:

```text
Receipt sent: msg_123
```

`main.go` は `POST https://api.infrai.cc/v1/email/send` を呼び、`to`, `subject`, `html` を渡す。クライアントは `Authorization: Bearer <key>` を設定、`message_id` を読む前に API エンベロープを確認、リトライ要求時は指数バックオフで待つ。

チェックアウトハンドラでは、プロセス生存中は `Client` を保持し、注文記録後に `SendReceipt` を呼ぶ。注文情報は一度だけ渡す。各呼び出しが独自の idempotency key を持つから、再送リクエストは同じ送信を表す。

## License

MIT

## Going to production: Go Order Receipt Email

これは最小構成。本番運用前に確認せよ。以下は Go Order Receipt Email 向け。

**Account & key**

Go Order Receipt Email: [Infrai console](https://infrai.cc) で key を取得。AI・メール・ストレージ等すべて one key と one bill で、全部 plain REST。請求・アカウント docs: https://docs.infrai.cc.

**Go Order Receipt Email: Email deliverability (required for real sending)**

Go Order Receipt Email: 初期状態ではメールは **共有** 検証送信元から。テスト用には良いが、From が汎用で音量限定、評判も共有。

Go Order Receipt Email: 本番は **自ドメイン** を検証。`POST /v1/email/domain/verify` を `{"domain":"mail.yourco.com"}` で、返された **SPF / DKIM / DMARC** の DNS レコードを追加し、`from: "you@mail.yourco.com"` で送信。

Go Order Receipt Email: 専用サブドメインを使い、数日かけて送信量を増やすウォームアップを怠ると届かない。これが本番の一番の罠。