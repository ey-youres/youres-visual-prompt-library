# Usage Examples

## 人間からの依頼

```text
model-02 × romantic-03 × burgundy × high
```

`romantic-03`を開き、`[MODEL_ID]`を`model-02`に置換します。既存の赤系指定と一致するため、そのまま使用できます。

## 色だけ変える

```text
model-02 × romantic-03 × dusty-rose × high
```

赤い花をdusty-roseの花に、黒の背景をmuted olive-grayに読み替えます。顔、髪、年齢感、人物同一性は変更しません。

## レビュー記録

生成後にプロンプト末尾へ、使用モデル、日時、identity lockの結果、良かった点、失敗点、次の修正を追記します。採用できたらmetadataのstatusを`approved`へ変更し、画像の外部保存先を記録します。

