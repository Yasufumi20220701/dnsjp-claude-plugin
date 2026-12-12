# DNSJP

担当するドメインのメール認証や証明書を会話で点検できます。メールを移転した後は、予定していた受信ホスト名が現在のMXレコードと一致するかを照合できます。有料会員は最大5件のドメインの運用記録をまとめて確認できます。

## 接続する

1. プラグインの接続先から DNSJP を開きます。端末の開発環境では `/mcp` から認証を開始できます。
2. メールアドレスを確認済みの DNSJP 一般会員でログインします。アプリ名と戻り先を確認してください。端末に戻る場合は、自分で接続操作を始めた端末であることを確かめます。
3. 自分が管理しているドメインを1〜20件指定します。サブドメインごとに許可が必要です。共有内容を確認して読み取りを許可します。会話にパスワードやAPIキーを入力する必要はありません。

## 最初に試す

- 「実際のサイトに接続せず、架空のメール認証の診断例を見せて」
- 「3件ずつ月20回確認すると、何回分のAPI枠が必要？」

どちらもAPI枠を消費しません。試算の結果は実際の残り回数とは異なります。

## 担当ドメインを調べる

対象のドメイン名を添えて、次のように依頼します。

- 「メール認証の公開設定を確認して。未確認の項目も教えて」
- 「このサイトの証明書はいつまで有効？」
- 「移転先のメール受信ホストがMXに含まれるか照合して」。予定した受信ホスト名も指定します。
- 「担当している2件の今週の警告と変更点を、記録がない項目と分けてまとめて」

実照会は1件・1機能ごとにAPI枠を1回分使用します。公開設定だけで個別のメールの到達や証明書の自動更新を確かめることはできません。全有料プランで利用できる運用レポートには、保存されている監視状況、直近7日間の変更や警告、DMARCの集計、同種の診断点数の推移が含まれます。

## 接続の管理

この連携は読み取り専用です。設定変更、監視の開始、契約変更は会員画面で行います。接続は最長30日間有効です。ログアウトやキーの再発行後は再接続してください。解除後も、接続先がすでに受け取った情報には接続先の保存設定が適用されます。

[接続手順](https://dnsjp.jp/api.html#remote-mcp)・[接続の確認と解除](https://dnsjp.jp/dashboard/connections)・[共有する情報](https://dnsjp.jp/privacy.html#remote-mcp)・[利用規約](https://dnsjp.jp/terms.html#remote-mcp)・[問い合わせ](https://dnsjp.jp/contact.html)

## Getting started

Use DNSJP to check email authentication, compare a planned mail host with published MX records, or check when a TLS certificate expires. Open the DNSJP connector and sign in with a verified member account. Review the destination and select only domains you manage. You can authorize up to twenty names per connection. Include subdomains individually.

Ask for a fictional example or estimate the quota needed for three checks per run and twenty runs per month. Both requests are free of quota charges. Live lookups consume one API call per domain and tool. Paid members can summarize available monitoring data for up to five domains at once. A report can distinguish missing observations from a period with no recorded alerts.

The connector is read-only. Reconnect after signing out or replacing your key. You can revoke access in the DNSJP dashboard at any time. Review the linked privacy policy before sharing data.
