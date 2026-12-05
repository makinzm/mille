# Timeline

- ユーザー報告: Job 132309135484 が PyO3 0.22.6 と Python 3.14 の不整合で失敗。
- `.github/workflows/ci.yml` を確認 → `dogfood-python` ジョブに Python バージョン指定が無く、
  `uv sync --dev` / `uv run maturin develop` がランナー上の最新 Python（3.14）を拾っていたことが原因と特定。
- `packages/pypi/Cargo.toml` の `pyo3 = "0.22"` は 3.13 まで対応（エラーメッセージと一致）。
- ユーザーから途中で `https://github.com/makinzm/mille/pull/121 ci failed` の指摘あり。
  `gh pr checks 121` で確認 → 同一ジョブ `Dogfooding-python (maturin + pytest)` が fail。
  devbox-install-action のバンプ自体とは無関係で、同根の Python 3.14 問題と確認。
- 対応方針の選定: CLAUDE.md 「CI 修正はプロジェクト設定ファイル（.cargo/config.toml 等）を変えず
  CI 内フラグで完結。修正は最小限」に従い、`pyproject.toml` の `requires-python` 上限追加や
  `.python-version` ファイル新設ではなく、`ci.yml` の `dogfood-python` ジョブに
  `UV_PYTHON: "3.13"` を設定する方式を採用。
- `actionlint .github/workflows/ci.yml` で構文確認 → 問題なし。
- このタスクは CI ワークフローのみの変更であり、ユーザー向け機能・CLI オプション追加ではないため
  `docs/TODO.md` / `README.md` の更新は対象外と判断（pr-workflow.md のチェックリストは
  機能追加時のドキュメント更新を想定したもの）。
- lint/formatter: 変更対象は `.github/workflows/ci.yml`（YAML）と `tasks/` 配下の Markdown のみで、
  Rust (`*.rs`) / Python (`*.py`) ソースは一切変更していないため `cargo clippy` / `cargo fmt --check` /
  `ruff` / `mypy` は対象外。本リポジトリで YAML に対応する lint は `actionlint` であり、
  実装後に再実行して確認した:
  ```
  $ actionlint .github/workflows/ci.yml
  exit code: 0
  ```
  （出力なし = 警告・エラーともになし）。
