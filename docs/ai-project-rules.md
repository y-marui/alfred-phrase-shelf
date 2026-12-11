---
description: "alfred-phrase-shelf の AI 向け詳細規則。Native vs. Go の使い分け、テスト規約、Go 開発環境、Alfred ランタイム、Config Builder、コードスタイル、パフォーマンス目標を扱う。"
read_when: "Go コードやテストを追加・変更するとき、info.plist の設定項目を追加するとき、Alfred ネイティブオブジェクトか Go かを判断するとき。"
---
# AI Project Rules — alfred-phrase-shelf

> `AI_CONTEXT.md` の「Project-Specific Rules」から、サイズ上限のために移した詳細規則。
> アーキテクチャ制約と禁止事項は `AI_CONTEXT.md` に残る。

## Native vs. Go

Alfred ネイティブのオブジェクト（Copy to Clipboard、Post Notification、Arguments and
Variables、Conditional 等）で完全に代替できる処理は Go 側に書かない。判断の詳細・各
オブジェクトの確認済み／未検証の制約は `docs/alfred-workflow-notes/workflow-object-schema.md`
の「Native vs. Go」系の記述、および
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の「Native vs. Go」節を参照する（両方ともこのテンプレートのGo移行時に追記したもの —
内容を重複して書かない）。

## Testing Conventions

- `internal/`（`phraseshelf` / `phraseshelfcmd`）と `internal/scriptfilter` をテスト対象とする（`go test ./...`）
- 実際の `osascript`／実際の Phrase Shelf アプリはテストで呼ばない — `phraseshelf.Store`
  インターフェース越しにフェイクへ差し替える。JSON デコード自体は `osascript` 実行から
  分離した `parseSnippetsJSON` を直接テストする
- `cmd/phrase-shelf-alfred` には統合テストを持たない（意図的）—
  実行すれば実際の `osascript`/実際のアプリを呼ぶことになるため上記方針に反する。
  ロジックは `internal/phraseshelf`・`internal/phraseshelfcmd` のフェイク経由テストで
  カバーする

詳細な開発フロー・命名規則・コードレビュー手順は `DEVELOPING.md` を参照する。

## Go Development Environment (GO_TOOLCHAIN)

Go のバージョン管理方針・lint/format ツール選定・テスト方針・依存関係ポリシーは
Alfred/Go ワークフロー共通の一般方針であり、二重管理しないため
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" を参照する。
新しい Go コードを追加する場合、または依存関係を変更する場合はこれに従う。

## Alfred Runtime (RUNTIME)

ユニバーサル（amd64+arm64）バイナリのビルド方針（インタプリタ不要、`lipo` でのマージ）は
一般方針のため [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の Script Filter ノードの `script` キー（このプロジェクト固有のバイナリ名）:

```bash
./phrase-shelf-alfred "$1"
```

実際のビルド手順は `scripts/build-workflow.sh` を参照。

## Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わない。Config Builder で代替できる場合は必ず Config Builder を使う
- Config Builder の値は Alfred がスクリプト実行時に環境変数として自動で渡すため、スクリプト側では `os.Getenv()` で読める
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`

## Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）

命名規則・コミットメッセージ形式・PR チェックリストは `DEVELOPING.md` を参照する。

## Performance

- Script Filter のレスポンスタイム目標: **100ms 未満**（コンパイル済みバイナリのため通常余裕がある）

依存関係ポリシー（サードパーティ依存を追加しない方針）は上記「Go Development Environment
(GO_TOOLCHAIN)」が参照する `ALFRED_DEV_ENV.md` の "Dependency Policy" を参照する
（二重管理しない）。
