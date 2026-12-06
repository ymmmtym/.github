# .github

`ymmmtym` のリポジトリ共通デフォルト設定です。

コピーして使うテンプレート集ではありません。各リポジトリが「継承」または
「機械検証」で利用する設定だけを置いています。

## Usage

### Renovate

各リポジトリの `renovate.json` で shared preset（`default.json`）を継承します。

```json
{
  "extends": ["github>ymmmtym/.github"]
}
```

- `default.json`: 他リポジトリへ配る共通プリセット本体
- `renovate-config.json`: `.github` リポジトリの onboarding 用に参照される設定
- `renovate.json`: このリポジトリ自身が使う Renovate 設定

### GitHub Actions

#### Actions lockfile 検証を他リポジトリで使う

```yaml
name: Verify Actions lockfile

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  verify:
    uses: ymmmtym/.github/.github/workflows/verify-actions-lock.yml@main
```

- 呼び出し側リポジトリにも `.github/workflows/actions.lock` が必要です。
- `verify-actions-lock.yml` は `workflow_call` に対応しており、このリポジトリ自身の PR / `main` push / 手動実行でも動作します。
- 必要に応じて `@main` ではなくタグやコミット SHA で参照を固定してください。
- lockfile の更新・検証手順は [.github/ACTIONS_LOCK.md](.github/ACTIONS_LOCK.md) を参照してください。

### コミュニティヘルスファイル

`.github` リポジトリ（public）に置くと、独自ファイルを持たない全リポジトリへ継承されます。

- `.github/ISSUE_TEMPLATE/` — bug report / feature request / custom と `config.yml`
- `SECURITY.md` — 脆弱性報告ポリシー

脆弱性の報告は対象リポジトリの **Security タブ → Security policy** を確認してください。
独自のポリシーが優先されるため、共通の `config.yml` に固定のポリシーリンクは置きません。

継承されたファイルは各リポジトリのファイル一覧・Git 履歴・clone には含まれません。

## 参考

- [README](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [Issues](https://docs.github.com/en/issues)
- [Pull requests](https://docs.github.com/en/pull-requests)
- [Renovate](https://www.mend.io/free-developer-tools/renovate/)
- [gh-actions-lock](https://github.com/github/gh-actions-lock)

## エージェント向け

このリポジトリで作業する AI エージェントは [AGENTS.md](AGENTS.md) を参照してください。
