# CI: dogfood-python が Python 3.14 を選択して失敗する

## 背景

- Job 132309135484 (`dogfood-python`) が失敗。
- エラー: `the configured Python interpreter version (3.14) is newer than PyO3's maximum supported version (3.13)`
- `packages/pypi/Cargo.toml` の `pyo3 = { version = "0.22", ... }` は CPython 3.13 までしかサポートしない。
- `dogfood-python` ジョブには Python バージョン指定が一切なく、`uv sync` / `uv run` がランナー上で利用可能な最新版（3.14）を選んでしまう。
- 同根の失敗が dependabot PR #121 (`dependabot/github_actions/jetify-com/devbox-install-action-0.16.0`) でも再現している（devbox-install-action の bump 自体とは無関係）。

## 対応方針

- CLAUDE.md の「CI 修正はプロジェクト設定ファイル（.cargo/config.toml 等）を変えず CI 内フラグで完結。修正は最小限」に従い、`pyproject.toml` の `requires-python` や `.python-version` ファイルではなく、`.github/workflows/ci.yml` の `dogfood-python` ジョブに `UV_PYTHON` 環境変数を追加して Python 3.13 に固定する。
- これにより、ランナー側に将来さらに新しい Python（3.15 等）が入っても `uv` が自動で引き込まれなくなる。

## タスク

- [x] `.github/workflows/ci.yml` の `dogfood-python` ジョブに `env: UV_PYTHON: "3.13"` を追加
- [x] ローカルで該当箇所の yaml 構文を確認（actionlint 相当のチェック）
- [x] docs/TODO.md 更新（本修正はユーザー向け機能追加ではないため対象外と判断）
- [x] README.md 更新（CI 内部の修正のため対象外と判断）
- [x] commit → push → PR 作成（#122）
- [x] CI green を確認（全ジョブ pass。既存 open PR #121 は dependabot 管理ブランチのため、
      main merge 後に rebase されれば自動的に解消される想定。別対応は不要と判断）
