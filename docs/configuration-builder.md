---
description: "このプロジェクト固有の Configuration Builder 設定（現在は空）と、変数名の規約を扱う。汎用の仕組みは alfred-workflow-notes 側を参照する。設定項目を追加するときにこの表へ登録するために読む。"
---
# Configuration Builder — This Project

For the general Alfred Configuration Builder mechanism (widget types,
config keys, how variables reach scripts), see the cross-project reference:
[`docs/alfred-workflow-notes/configuration-builder.md`](alfred-workflow-notes/configuration-builder.md).

This file covers only what's specific to this project.

Variable names in this project use **lowercase with underscores**.

## This project's configuration

None currently — `workflow/info.plist`'s `userconfigurationconfig` is an
empty array, since the `snip` command has nothing to configure yet.

When you add a setting a future command needs, register it here in this
same table (name, `select`/`checkbox`/`textfield`/`file`/`password` type,
default, and what it does), following the general reference's widget
patterns. Read it via `os.Getenv("your_variable_name")` in Go.
