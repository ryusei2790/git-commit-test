# 🪝 git-conventional-commits-hook

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Shell Script](https://img.shields.io/badge/Shell-Script-4EAA25?logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Git](https://img.shields.io/badge/Git-Hook-F05032?logo=git&logoColor=white)](https://git-scm.com/)

> **Conventional Commits 形式のコミットメッセージを Git フックで自動検証するツール**

## 📖 概要

`commit-msg` フックを使い、`feat: 〜` / `fix: 〜` のような [Conventional Commits](https://www.conventionalcommits.org/) 形式に準拠していないコミットを自動でブロックします。  
`~/.gitconfig` の `includeIf` を活用することで、**特定ディレクトリ配下のリポジトリにのみ**フックを適用できます。

### なぜ作ったのか（モチベーション）

- コミット履歴を統一フォーマットで管理し、チームや自分の後工程（CHANGELOG生成など）を楽にしたい
- プロジェクト全体ではなく `~/Mywork/` 配下のリポジトリにだけ適用したい
- CI に頼らず、ローカルの `commit-msg` フックで即時フィードバックしたい

## ✨ 主な機能

- **フォーマット強制**: 規定外のコミットメッセージを `exit 1` でブロック
- **スコープ限定適用**: `includeIf "gitdir/i:~/Mywork/"` で対象ディレクトリを絞り込み
- **即時エラー表示**: 違反時に原因と修正例をターミナルに出力

## 🛠 技術スタック

| カテゴリ | 技術 |
|:--|:--|
| フック実装 | POSIX sh（`commit-msg` hook） |
| バリデーション | `grep -E`（正規表現マッチング） |
| 設定管理 | Git `includeIf`（`~/.gitconfig`） |
| 対象環境 | macOS / Linux |

## 🏗 アーキテクチャ

```mermaid
graph LR
    A[git commit -m "..."] --> B{commit-msg hook}
    B -->|マッチ OK| C[✅ コミット成功]
    B -->|マッチ NG| D[❌ エラー表示 & abort]
    E["~/.gitconfig\n(includeIf)"] -->|Mywork配下のみ| B
    F["~/.gitconfig-mywork\n(hooksPath)"] --> E
    G["~/.githooks/commit-msg"] --> B
```

## 🚀 はじめ方

### 前提条件

- Git 2.x 以上
- macOS または Linux（POSIX sh が動く環境）

### セットアップ

```bash
# 1. フックディレクトリを作成
mkdir -p ~/.githooks

# 2. commit-msg スクリプトを作成
cat > ~/.githooks/commit-msg << 'EOF'
#!/bin/sh
MSG=$(cat "$1")
if ! echo "$MSG" | grep -qE "^(feat|fix|docs|style|refactor|test|chore): .+"; then
  echo "エラー: コミットメッセージの形式が正しくありません"
  echo "形式: feat|fix|docs|style|refactor|test|chore: 説明"
  echo "例: feat: ログイン機能を追加"
  exit 1
fi
EOF

# 3. 実行権限を付与
chmod +x ~/.githooks/commit-msg

# 4. gitconfig に includeIf を追加（Mywork 配下のリポジトリに限定）
git config --global includeIf."gitdir/i:~/Mywork/".path ~/.gitconfig-mywork

# 5. Mywork 用の gitconfig を作成
cat > ~/.gitconfig-mywork << 'EOF'
[core]
    hooksPath = ~/.githooks
EOF
```

### 動作確認

```bash
# Mywork 配下の任意のリポジトリで実行
cd ~/Mywork/<your-repo>

# hooksPath が設定されているか確認
git config core.hooksPath
# → ~/.githooks と表示されれば成功

# NG 例（エラーになるはず）
git commit --allow-empty -m "テスト"

# OK 例（通るはず）
git commit --allow-empty -m "feat: テストコミット"
```

## 📋 使用可能な type 一覧

| type | 用途 |
|:--|:--|
| `feat` | 新機能 |
| `fix` | バグ修正 |
| `docs` | ドキュメントのみの変更 |
| `style` | コードの意味に影響しない変更（空白、フォーマット等） |
| `refactor` | バグ修正でも機能追加でもないコード変更 |
| `test` | テストの追加・修正 |
| `chore` | ビルドプロセスや補助ツールの変更 |

### コミットメッセージ例

```
feat: ログイン機能を追加
fix: パスワードリセットのバグを修正
docs: READMEを更新
style: インデントを修正
refactor: 認証ロジックをサービス層に移動
test: ユーザー登録のユニットテストを追加
chore: 依存パッケージをアップデート
```

## 📄 ライセンス

このプロジェクトは [MIT License](LICENSE) の下で公開されています。