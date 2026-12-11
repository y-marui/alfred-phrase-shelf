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
- `docs/file-map.md`（ファイルレベルの依存関係 ※情報が足りない・古い場合は適宜探索し、追記・更新する）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/ui-design.md`（UI 設計・コンポーネント仕様）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）
- `docs/applied-charter-principles.md`（憲章のまとめ全文）

Alfred ワークフロー開発の汎用知識（Configuration Builder の仕組み、`info.plist` オブジェクトスキーマ）は
`docs/alfred-workflow-notes/` を参照する。このディレクトリは `alfred-workflow-template` が正本であり、
このプロジェクトには `git subtree` で読み取り専用として導入されている（`docs/dev-charter/` と同じ
パターン）。直接編集せず、更新は `make update-workflow-notes` で取り込む。

不明点は `docs/dev-charter/CHARTER_INDEX.md` → 該当ファイルの順で参照する。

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

### Native vs. Go

Alfred ネイティブのオブジェクト（Copy to Clipboard、Post Notification、Arguments and
Variables、Conditional 等）で完全に代替できる処理は Go 側に書かない。判断の詳細・各
オブジェクトの確認済み／未検証の制約は `docs/alfred-workflow-notes/workflow-object-schema.md`
の「Native vs. Go」系の記述、および
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の「Native vs. Go」節を参照する（両方ともこのテンプレートのGo移行時に追記したもの —
内容を重複して書かない）。

### Testing Conventions

- `internal/`（`phraseshelf` / `phraseshelfcmd`）と `internal/scriptfilter` をテスト対象とする（`go test ./...`）
- 実際の `osascript`／実際の Phrase Shelf アプリはテストで呼ばない — `phraseshelf.Store`
  インターフェース越しにフェイクへ差し替える。JSON デコード自体は `osascript` 実行から
  分離した `parseSnippetsJSON` を直接テストする
- `cmd/phrase-shelf-alfred` には統合テストを持たない（意図的）—
  実行すれば実際の `osascript`/実際のアプリを呼ぶことになるため上記方針に反する。
  ロジックは `internal/phraseshelf`・`internal/phraseshelfcmd` のフェイク経由テストで
  カバーする

詳細な開発フロー・命名規則・コードレビュー手順は `DEVELOPING.md` を参照する。

### Go Development Environment (GO_TOOLCHAIN)

Go のバージョン管理方針・lint/format ツール選定・テスト方針・依存関係ポリシーは
Alfred/Go ワークフロー共通の一般方針であり、二重管理しないため
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" を参照する。
新しい Go コードを追加する場合、または依存関係を変更する場合はこれに従う。

### Alfred Runtime (RUNTIME)

ユニバーサル（amd64+arm64）バイナリのビルド方針（インタプリタ不要、`lipo` でのマージ）は
一般方針のため [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の Script Filter ノードの `script` キー（このプロジェクト固有のバイナリ名）:

```bash
./phrase-shelf-alfred "$1"
```

実際のビルド手順は `scripts/build-workflow.sh` を参照。

### Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わない。Config Builder で代替できる場合は必ず Config Builder を使う
- Config Builder の値は Alfred がスクリプト実行時に環境変数として自動で渡すため、スクリプト側では `os.Getenv()` で読める
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`

### Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）

命名規則・コミットメッセージ形式・PR チェックリストは `DEVELOPING.md` を参照する。

### Performance

- Script Filter のレスポンスタイム目標: **100ms 未満**（コンパイル済みバイナリのため通常余裕がある）

依存関係ポリシー（サードパーティ依存を追加しない方針）は上記「Go Development Environment
(GO_TOOLCHAIN)」が参照する `ALFRED_DEV_ENV.md` の "Dependency Policy" を参照する
（二重管理しない）。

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
