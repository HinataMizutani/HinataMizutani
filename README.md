<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1200&color=3FB950&center=true&vCenter=true&width=520&lines=%24+whoami;%3E+Hinata+Mizutani;%3E+loading+main+quest..." alt="terminal" />

# Hinata Mizutani

情報系専門学生。Webサービスや業務システム側の開発に興味があり、  
認証・権限・DB・API・テストまで含めたWebアプリを作っています。

<img src="https://skillicons.dev/icons?i=java,spring,react,ts,postgres,python,git,github,docker&theme=dark" alt="Tech stack" />

</div>

```text
┌─ PLAYER STATUS ────────────────────────────────────────────┐
│  NAME     Hinata Mizutani                                  │
│  CLASS    Web Application Developer in training            │
│  MAIN     Java / Spring Boot                               │
│  SUB      React / TypeScript                               │
│  QUEST    Support Ticket System                            │
└────────────────────────────────────────────────────────────┘
```

## `> MAIN QUEST`

### [Support Ticket System](https://github.com/HinataMizutani/support-ticket-system)

サポート窓口の問い合わせを管理するWebアプリです。  
Issueを立てて、小さく実装して、テストしてpushする流れで開発しています。

- [x] ログインと権限制御
- [x] チケットの作成・一覧・詳細表示
- [x] 状態遷移ルール（`NEW → IN_PROGRESS → RESOLVED → CLOSED`）
- [x] 担当者・管理者だけが状態を変更できるAPI
- [x] 不正な状態遷移は `409 Conflict` で返す
- [x] 状態遷移とAPI権限のテスト
- [ ] 詳細画面から状態を変更できるようにする
- [ ] 担当者割り当て / コメント・社内メモ / 変更履歴

## `> UNLOCKED SKILLS`

`JWT認証` `権限制御` `状態遷移の設計` `REST API` `PostgreSQL` `統合テスト`

## `> PLAY STYLE`

1. Issueで「やること」と「完了条件」を決める
2. 1機能・1修正ごとに小さくcommitする
3. テストが通る状態を保ってpushする
4. READMEに「何を作ったか」と「なぜそうしたか」を残す

<div align="center">
<sub><code>$ git commit -m "小さく作って、テストして、pushする"</code></sub>
</div>
