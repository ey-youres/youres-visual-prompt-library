# YOURES Visual Prompt Library

YOURES AI MODELを使った、ロマンティック・エディトリアル画像生成プロンプトの運用ライブラリです。人物同一性を守りながら、花、布、光、速度、記憶のような撮影表現を再利用・拡張できる形で管理します。

## 推奨リポジトリ名

`youres-visual-prompt-library` を採用します。モデル資産の保管庫である既存の `youres-ai-model-library` と役割が分かれ、将来ほかのシリーズや色展開を追加しても意味が崩れません。

## すぐ使う

1. [MODEL_INTEGRATION.md](MODEL_INTEGRATION.md)でモデル参照を確認する。
2. [PROMPT_GUIDE.md](PROMPT_GUIDE.md)で共通構造と呼び出し形式を確認する。
3. `prompts/romantic-editorial/`からプロンプトを選ぶ。
4. `metadata/prompt-catalog.json`でテーマ、色、動き、推奨モデルを絞り込む。
5. 生成結果はプロンプト末尾のレビュー欄に記録し、版を上げる。

例: `model-02 × romantic-03 × burgundy × high`

## 構成

```text
prompts/romantic-editorial/  20個のシリーズプロンプト
prompts/_templates/          identity lockと新規作成雛形
metadata/                    機械可読カタログと値の定義
examples/                    呼び出し・レビュー・拡張例
```

既存モデル資産との連携方針は [MODEL_INTEGRATION.md](MODEL_INTEGRATION.md) にまとめています。投稿前には [CONTRIBUTING.md](CONTRIBUTING.md) を確認してください。

