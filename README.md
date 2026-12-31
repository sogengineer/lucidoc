# lucidoc

明晰で「伝わる」ドキュメントを書くための [Claude Code](https://claude.com/claude-code) スキル集。

**「いいドキュメント = 読み手が効率よく目的を達成できる（ISO 9241-11 の有効性・効率に対応）」** を判断基準に、読み手の選定からテーマ分解・アウトライン・文章・文の推敲、そして成果物のレビューと自動修正までを一貫した手順にしたスキルをまとめています。各スキルは、白紙のサブエージェントに実際に使わせて両面評価する empirical な手法でチューニング済みです。

## 収録スキル

| ファイル | スキル名 | 何をするか |
|---|---|---|
| `skills/clear-document-writing/SKILL.md` | `clear-document-writing` | 6ステップ（読み手選定 → テーマ分解 → アウトライン → 文章構成 → 文 → レビューと自動修正）でドキュメントを作成。要点先行・図表優先・必要な情報だけ、を全工程で貫く。Step 6 のレビュー修正は `doc-review-fix-loop` に委譲し、作成からレビュー修正まで一貫 |
| `skills/doc-review-fix/SKILL.md` | `doc-review-fix` | ドキュメント成果物を1パスでレビューして自動修正する。白箱（ルーブリック採点）と黒箱（初見の読み手サブエージェント）を並列 dispatch し、問題を「自動修正／情報補充／捏造リスク（要確認で残置）」に分類して直せるものをその場で直し、対応サマリと収束判定をレポート出力 |
| `skills/doc-review-fix-loop/SKILL.md` | `doc-review-fix-loop` | `doc-review-fix` を CONVERGED まで繰り返す自動レビュー修正ループ。各パスでレビュー→自動修正し、修正で内容が変わるたび新しい目で再レビュー。critical/major がゼロ（または残りが要確認のみ）に収束するか上限回数で打ち切り、最終レポートを出力 |
| `skills/feature-design-doc/SKILL.md` | `feature-design-doc` | 複数システムにまたがる機能の設計書を、調査 → 実現可能性判定 → 設計判断の収集 → 設計書作成 → セルフチェック（理解度検証＋ギャップ検出）の5ステップで作成 |

## 使い方

このリポジトリは Claude Code のスキルディレクトリ構成（`skills/<スキル名>/SKILL.md`）に従っています。各 `SKILL.md` は frontmatter に `name` / `description` を持ち、ディレクトリ名は `name` と一致します。

```
lucidoc/
├── README.md
└── skills/
    ├── clear-document-writing/    # ドキュメント作成（6ステップ）
    │   ├── SKILL.md               # ワークフロー＋原則（本体）
    │   └── references/            # 実行時に Read する詳細資料
    │       ├── explanation-patterns.md  # 章・パラグラフの中身の組み方（伝わる説明の型）
    │       ├── sentence-refinement.md   # 文の推敲・図表化の基準と実例
    │       └── yomiyasu-polish.md       # yomiyasu で日本語を推敲する手順（3スキル共通）
    ├── doc-review-fix/            # レビュー＆自動修正（1パス）
    │   └── SKILL.md
    ├── doc-review-fix-loop/       # 収束までループ（clear-document-writing の Step 6 の実体）
    │   └── SKILL.md
    └── feature-design-doc/        # 機能設計書（5ステップ）
        └── SKILL.md
```

## 導入する

4つのスキルは互いの手順と資料を参照します。1つだけをコピーすると参照先が見つからないため、プラグインとしてまとめて導入してください。

```bash
# 1. マーケットプレイスを登録（初回のみ）
/plugin marketplace add sogengineer/lucidoc

# 2. プラグインをインストール
/plugin install lucidoc@lucidoc
```

プラグインを使わない場合は、`skills/` 配下の4つのディレクトリをすべて、自分のプロジェクトの `.claude/skills/`（または `~/.claude/skills/`）にコピーします。

```bash
cp -r lucidoc/skills/* /path/to/your-project/.claude/skills/
```

「ドキュメントを書いて」などの依頼で自動で起動します。プラグインとして導入した場合は、`lucidoc` 名前空間付きで呼び出せます:

```
/lucidoc:clear-document-writing
/lucidoc:doc-review-fix
/lucidoc:doc-review-fix-loop
/lucidoc:feature-design-doc
```

更新を配布するときは `.claude-plugin/plugin.json` の `version` を上げてコミットしてください（`version` を固定したまま新しいコミットを push しても利用者には更新が届きません）。

## 推奨する併用スキル: yomiyasu

[yomiyasu](https://github.com/nanaism/yomiyasu) が導入されていなければ、あわせて導入してください。yomiyasu は、意味と条件を保ったまま日本語を読みやすく整える推敲スキルです。lucidoc は次の工程で、書いた・直した日本語を yomiyasu にかけます。

- `clear-document-writing` の Step 5（文を書く）
- `doc-review-fix` の修正適用（`doc-review-fix-loop` からも同じ）
- `feature-design-doc` の設計書の散文

yomiyasu が無くても lucidoc は止まりません。その場合は lucidoc 内の推敲基準だけで進め、「yomiyasu 未使用」を報告に残します。

Claude Code（プラグインとして導入）:

```bash
# 1. マーケットプレイスを登録（初回のみ）
/plugin marketplace add nanaism/yomiyasu

# 2. プラグインをインストール
/plugin install yomiyasu@yomiyasu
```

Codex（GitHub CLI の `gh skill` で導入）:

```bash
gh skill install nanaism/yomiyasu yomiyasu --agent codex
```

導入方法によってスキル名が変わります。Claude Code のプラグインでは `yomiyasu:yomiyasu`、それ以外（Codex など）では `yomiyasu` です。lucidoc はどちらの名前でも呼べるように書いてあります。ほかの導入方法は yomiyasu の README を参照してください。

## 必要なときだけ使う併用スキル: proofsniff

[proofsniff](https://github.com/sogengineer/proofsniff) は、処理の順序の組み合わせを機械で総当たりし、設計の穴を反例として出すスキルです。`feature-design-doc` は、複数の実行が同じ資源を取り合うなど、順序の違いでデータの欠損や二重実行が起こりうる設計のときだけ、使うかどうかを質問します。そのような設計で proofsniff や Docker が使えないときは、質問せず「順序の総当たりは未実施」と設計書に書いて進みます。

## ライセンス

[MIT License](./LICENSE) © 2026 sogengineer
