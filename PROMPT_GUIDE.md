# Prompt Guide

全プロンプトは次の順で組み立てます。

1. YOURES AI MODELの参照とidentity lock
2. 共通のロマンティック・エディトリアル方向
3. 今回のコンセプト、衣装、モチーフ、構図
4. motion、光、フィルム、色
5. 禁止事項とレビュー欄

`prompts/_templates/youres-identity-lock.md`は毎回先頭に挿入します。モデルIDは曖昧な人物描写で代替せず、公式マスター参照を指定してください。

## 呼び出し

人間向けの指定は次の形に統一します。

```text
model-02 × romantic-03 × burgundy × high
```

機械向けには `metadata/prompt-catalog.json` の `id`, `recommended_models`, `palette`, `motion_intensity` を使います。色変更は衣装・花・光・背景の優先順位で適用し、identity lockは変更しません。

## 品質の核

顔を完全に隠すのではなく、同一人物だと分かる手がかりを最低限残します。前ボケ、手ブレ、遅いシャッター、フィルム粒子、色かぶりは「欠陥」ではなく意図した表現として指定しますが、デジタルの不自然なぼかしや過度な美肌処理は避けます。

