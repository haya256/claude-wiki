# Claude Wiki

ClaudeにWikiを書いてもらう仕組み。
LLMがwikiのデータをすべて書き・管理する。
Inspired by [Karpathy's LLM Knowledge Bases](https://x.com/karpathy/status/2039805659525644595) 

## 仕組みの概要

```
生データ収集 (raw/)
    ↓ LLMがコンパイル
Markdown wiki (wiki/)
    ↓ Q&A → 答えをwikiに書き戻す
wiki が育つ（使うたびに蓄積）
    ↓ 定期ヘルスチェック
矛盾・欠損を修正、新記事候補を発見
```

**核心的な原則：**
- LLMがwikiのデータをすべて書き・管理する
- 自分はほとんど直接触らない（読む側・指示する側）
- クエリするという行為自体がwikiを育てる

## セットアップ

```bash
# 1. このリポジトリをクローン
git clone https://github.com/your-username/your-wiki.git
cd your-wiki

# 2. CLAUDE.md を設定
cp CLAUDE.md.example CLAUDE.md
# CLAUDE.md を編集して、テーマ・目的・言語を設定する

# 3. wikiを初期化（Claude Codeで実行）
/wiki-init
```

## スラッシュコマンド

| コマンド | 説明 |
|---------|------|
| `/wiki-init` | ディレクトリ構成・初期ファイルのセットアップ |
| `/wiki-compile` | `raw/` の未コンパイルファイルを `wiki/` 記事に変換し、INDEX・バックリンクを更新 |
| `/wiki-lint` | リンク切れ・未登録記事・整合性チェック |
| `/wiki-status` | raw/wiki のカバレッジ・ステータスサマリー |

## 使い方

### rawデータを収集する

[Obsidian Web Clipper](https://obsidian.md/clipper) などで Web ページを `raw/` にクリップする。
収集すべきURLは `raw/COLLECT_LIST.md` で管理する。

```
raw/
├── docs/      # 公式ドキュメント
├── news/      # リリースノート・ニュース
├── x-posts/   # SNSポスト
└── misc/      # その他
```

### wikiにコンパイルする

```
/wiki-compile
```

rawファイルを読み込み、wiki記事を生成・更新する。INDEX.md とバックリンクも自動で更新される。

### Q&Aしながらwikiを育てる

Claudeに質問すると、`wiki/` の記事を参照して回答する。
新しい知見が得られたら `/wiki-compile` で記事に書き戻す。

### 定期ヘルスチェック

```
/wiki-lint
```

リンク切れ・未登録記事・矛盾などを検出し、wikiの品質を維持する。

## ディレクトリ構成

```
your-wiki/
├── .claude/
│   └── commands/       # スラッシュコマンド定義
├── raw/                # 生データ（非公開・gitignore）
├── wiki/               # コンパイル済みwiki（公開）
│   ├── INDEX.md
│   ├── products/
│   ├── features/
│   ├── api/
│   └── my-notes/
├── WIKI_RULES.md       # LLMへの編集ルール
├── CLAUDE.md           # プロジェクト設定（非公開・gitignore）
└── CLAUDE.md.example   # CLAUDE.md のテンプレート
```

