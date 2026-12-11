<div align="center">

<img src="./banner-dark.svg" alt="Hinata Mizutani — Portfolio" width="100%">

情報系専門学生。Webサービスや業務システム側の開発に興味があり、  
認証・権限・DB・API・テストまで含めたWebアプリを作っています。

</div>

---

## About

大手メガベンチャーのシステムエンジニアを目指しています。ゲーム業界にも興味がありますが、ゲーム自体のコーディングではなく、ITエンジニアとしての仕事を希望しています。

そのため、ポートフォリオではJava / Spring BootとReact / TypeScriptを軸に、認証・権限、状態遷移、API、テストまで含めたWebアプリを開発しています。

## Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-2B211A?style=flat-square&logo=openjdk&logoColor=F3E9D8) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-2B211A?style=flat-square&logo=springboot&logoColor=F3E9D8) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2B211A?style=flat-square&logo=postgresql&logoColor=F3E9D8)

REST API、JWT認証、権限制御、DB設計

**Frontend**

![React](https://img.shields.io/badge/React-2B211A?style=flat-square&logo=react&logoColor=F3E9D8) ![TypeScript](https://img.shields.io/badge/TypeScript-2B211A?style=flat-square&logo=typescript&logoColor=F3E9D8) ![HTML5](https://img.shields.io/badge/HTML5-2B211A?style=flat-square&logo=html5&logoColor=F3E9D8) ![CSS](https://img.shields.io/badge/CSS-2B211A?style=flat-square&logo=css&logoColor=F3E9D8)

画面実装、API連携、状態管理

**Other / Tools**

![Python](https://img.shields.io/badge/Python-2B211A?style=flat-square&logo=python&logoColor=F3E9D8) ![Git](https://img.shields.io/badge/Git-2B211A?style=flat-square&logo=git&logoColor=F3E9D8) ![GitHub](https://img.shields.io/badge/GitHub-2B211A?style=flat-square&logo=github&logoColor=F3E9D8) ![Docker](https://img.shields.io/badge/Docker-2B211A?style=flat-square&logo=docker&logoColor=F3E9D8) ![Eclipse](https://img.shields.io/badge/Eclipse-2B211A?style=flat-square&logo=eclipseide&logoColor=F3E9D8)

## Featured Project

### [Support Ticket System](https://github.com/HinataMizutani/support-ticket-system)

サポート窓口に届く問い合わせを、チケットとして管理するWebアプリです。

利用者・担当者・管理者でできることが違い、チケットの状態も決められた順番でしか変えられません。権限制御と状態遷移を中心に実装しています。

- **状態遷移をドメインで守る**：`NEW → IN_PROGRESS → RESOLVED → CLOSED` の流れを決めて、許可されていない遷移はAPIが `409 Conflict` で返す
- **権限を画面ではなくAPIで判定する**：担当者と管理者だけが状態を変更でき、利用者は自分のチケットしか見られない
- **テストで裏付ける**：状態遷移のルールと、APIの権限・エラー応答を統合テストで確認している
- **開発の過程を見せる**：Issueを立てて、1機能ごとにcommitし、完了条件をチェックしながら進めている

### Progress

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

## How I Work

1. Issueで「やること」と「完了条件」を先に決める
2. 1機能・1修正ごとに小さくcommitする
3. テストが通る状態を保ってpushする
4. READMEに「何を作ったか」だけでなく「なぜそうしたか」を残す

<div align="center">
<sub>Thank you for visiting.</sub>
</div>
