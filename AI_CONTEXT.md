---
description: "このプロジェクト（alfred-phrase-shelf）の AI 向けコンテキスト。参照順、プロジェクト概要、常に守る憲章の要点、アーキテクチャ制約、native と Go の使い分け、テスト・コード規約、禁止事項を扱う。タスク開始時に最初に読む。"
---
# AI_CONTEXT.md — alfred-phrase-shelf

> このファイルは開発憲章（`docs/dev-charter/`）をこのプロジェクト向けにまとめたものです。
> AIツールはセッション開始時にこのファイルを読むことで、憲章全体を参照しなくても
> プロジェクトの方針を把握できます。

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/ui-design.md`（UI 設計・コンポーネント仕様）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）
- `docs/applied-charter-principles.md`（憲章のまとめ全文）
- `docs/ai-project-rules.md`（Native vs. Go・テスト・Go 環境・Config Builder・コードスタイルの規則）

Alfred ワークフロー開発の汎用知識（Configuration Builder の仕組み、`info.plist` オブジェクトスキーマ）は
`docs/alfred-workflow-notes/` を参照する。このディレクトリは `alfred-workflow-template` が正本であり、
このプロジェクトには `git subtree` で読み取り専用として導入されている（`docs/dev-charter/` と同じ
パターン）。直接編集せず、更新は `make update-workflow-notes` で取り込む。

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project Overview

macOS アプリ「Phrase Shelf」のスニペットを検索・挿入する Alfred 5 Script Filter ワークフロー
（`snip` キーワード）。Phrase Shelf 自体のスニペット保存機能は持たず、同アプリが公開する
AppleScript インターフェース（`osascript`）経由でデータを取得するクライアント。
Go（サードパーティ依存なし）、`cmd/`+`internal/` レイヤードアーキテクチャ、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/phrase-shelf-alfred/   ← Alfred が実行する唯一のバイナリ（argv ディスパッチのみ）
internal/phraseshelf/      ← ドメインロジック（クエリ分割・ファジーマッチ・カテゴリ抽出・
                              osascript 経由の Store 実装）、Alfred 非依存
internal/phraseshelfcmd/   ← internal/phraseshelf から Script Filter レスポンスを組み立てる
internal/scriptfilter/     ← Script Filter JSON 型（Alfred 非依存、そのまま再利用可）
workflow/                  ← Alfred パッケージ（info.plist / icon.png のみ）
scripts/                   ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

憲章をこのプロジェクト向けにまとめた全文は [docs/applied-charter-principles.md](docs/applied-charter-principles.md)
（言語・コミット・セキュリティ・UI・マネタイズなどの詳細な規則を確認するときに読む）。常に守る要点:

- 変更範囲は必要最小限（YAGNI）。TODO/FIXME を残さない（テンプレートの `# TODO:` は置き換え箇所の目印として例外）。不要な依存を足さない（stdlib のみ）
- Scope 厳守。重要な不明点は作業前に 1 回でまとめて質問する
- 仕様・ルール・構成の変更と同じ作業で、関連ドキュメント（`docs/`、`AI_CONTEXT.md`、`README.md` 等）を更新する
- `docs/dev-charter/` は直接編集しない（`git subtree pull` のみ）。憲章に関わる不明点は `CHARTER_INDEX.md` から該当ファイル（原則 1〜2 件）だけを読む
- Issue は、リポジトリオーナーを `assignee` にして作る（`--assignee @me`）
- 公開面（README、コミット、Issue/PR、公開 API の docstring、エラー・ログ）は英語。日本語版が正本（`README-jp.md`）で、英語版は同一コミットで同期する。日本語文書でも見出しは英語
- Conventional Commits（feat / fix / refactor / docs / chore）、機能単位、WIP 禁止
- Alfred の結果アイテム（`title` / `subtitle`）に Unicode 絵文字を使わない（代替は ASCII 記号）
- シークレットをコミットしない。`--no-verify` を使わない

---

## Project-Specific Rules

### Architecture Constraints

- `cmd/phrase-shelf-alfred/main.go` は Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- `internal/phraseshelfcmd/` はディスパッチ・レスポンス生成のみ — ドメインロジックは `internal/phraseshelf/` に置く
- `internal/phraseshelf/` は Alfred 非依存の純粋ロジック・`Store` インターフェースとその `osascript` 実装 —
  stdlib のみ使用し、`Store` をフェイクに差し替えれば単体でテスト可能に保つ
- すべての応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` はディスパッチを `recover()` でラップする（未捕捉の panic = Alfred が空白表示になる）
- カテゴリ名を `osascript` の AppleScript 文字列リテラルに埋め込む箇所は必ず
  `internal/phraseshelf.escapeAppleScriptString` を経由する（インジェクション対策）

### Other Project Rules

Native と Go の使い分け、テスト規約、Go 開発環境、Alfred ランタイム、Config Builder、
コードスタイル、パフォーマンス目標は [docs/ai-project-rules.md](docs/ai-project-rules.md) を参照する
（該当する作業の前に読む）。要点: Alfred ネイティブで代替できる処理は Go に書かない／
実際の `osascript`・Phrase Shelf アプリをテストで呼ばない／ユーザー設定値は Config Builder に入れる
（`variables` キーは使わない）。

---

## AI Tool Assignments

- **使用ツール**：Claude Code、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：なし

---

## Prohibited Actions

- シークレット・認証情報・`.env` ファイルのコミット
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/phrase-shelf-alfred/main.go` へのビジネスロジックの追加
- レイヤーをスキップした呼び出し（例: `main.go` が `internal/phraseshelf` を直接呼ぶ）
- テストでの実際の `osascript` 呼び出し・実際の Phrase Shelf アプリへのアクセス
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと
- AI に秘密情報を含むファイルやコードを渡すこと
- AI との会話ログのリポジトリへのコミット

---

## Development Commands and Release Process

開発フロー・コマンド一覧・リリース手順は `CONTRIBUTING.md` を参照する。

---

*このファイルは `docs/dev-charter/` の内容をプロジェクト向けにまとめたものです。
憲章が更新された場合（`git subtree pull` 後）は、このファイルも更新してください。*
