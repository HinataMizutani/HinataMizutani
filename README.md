<div align="center">

<img src="./banner.svg" alt="Hinata Mizutani — Portfolio" width="100%">

<img src="./profile-card.svg" alt="About / Tech Stack" width="100%">

</div>

---

## Featured Projects

### [cmdstash](https://github.com/HinataMizutani/cmdstash)

よく使うコマンドを登録しておいて、あとから探して使えるJavaのCLIアプリです。長いコマンドや、たまにしか使わないコマンドを毎回思い出せないので作りました。

- 登録・一覧・検索・編集・削除と、クリップボードへのコピー
- `{{ホスト名}}` のように穴を作っておくと、使うときに値を聞いてくれる
- タブ区切りのテキストファイルに保存し、登録・編集・削除のたびに保存する
- 授業でまだやっていないファイル入出力とクリップボードは、公式API仕様を見ながら実装した

### [Support Ticket System](https://github.com/HinataMizutani/support-ticket-system)

サポート窓口に届く問い合わせを、チケットとして管理するWebアプリです。Spring Boot + React / TypeScriptで開発しています。

利用者・担当者・管理者でできることが違い、チケットの状態も決められた順番でしか変えられません。権限制御と状態遷移を中心に実装しています。

- **状態遷移をドメインで守る**：`NEW → IN_PROGRESS → RESOLVED → CLOSED` の流れを決めて、許可されていない遷移はAPIが `409 Conflict` で返す
- **権限を画面ではなくAPIで判定する**：担当者と管理者だけが状態を変更でき、利用者は自分のチケットしか見られない
- **テストで裏付ける**：状態遷移のルールと、APIの権限・エラー応答を統合テストで確認している
- **開発の過程を見せる**：Issueを立てて、1機能ごとにcommitし、完了条件をチェックしながら進めている

#### Progress

- [x] ログインと権限制御
- [x] チケットの作成・一覧・詳細表示
- [x] 状態遷移ルールと状態変更API
- [x] 不正な状態遷移のエラー処理
- [x] 状態遷移とAPI権限のテスト
- [ ] 詳細画面から状態を変更できるようにする
- [ ] 担当者割り当て
- [ ] コメントと社内メモ
- [ ] 変更履歴、検索・絞り込み、ダッシュボード

## Also Building

FPSゲーマー向けのデバイス検索アプリも開発しています。

企業への提供を予定しているプロジェクトも開発中です。こちらはコードを非公開にしています。

## How I Work

1. Issueで「やること」と「完了条件」を先に決める
2. 1機能・1修正ごとに小さくcommitする
3. テストが通る状態を保ってpushする
4. READMEに「何を作ったか」だけでなく「なぜそうしたか」を残す

<div align="center">
<sub>Thank you for visiting.</sub>
</div>
