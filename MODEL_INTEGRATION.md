# Model Integration

## 既存ライブラリ

モデルの正本は既存の `youres-ai-model-library` です。このプロンプトリポジトリにはモデル画像やプロフィールを複製せず、`model-01`〜`model-08`のIDと参照パスだけを使います。

参照先の例:

```text
../youres-ai-model-library/models/model-02/MODEL_PROFILE.md
../youres-ai-model-library/models/model-02/references/
```

実際の配置が異なる環境では、ローカルパスを環境設定に合わせて読み替えます。プロフィールの変更はモデルライブラリ側で行い、このリポジトリはIDと互換性だけを更新します。

## 生成時の優先順位

モデルの顔、髪、肌、年齢感、自然な非対称性は最優先です。プロンプトの衣装、色、モーション、背景はその後に適用します。モデル差し替え時は、個別プロンプト本文を改変せず、identity lockの参照IDだけを切り替えます。

## 更新方針

モデルが追加・廃止されたらmetadataの`recommended_models`を更新します。人物同一性の評価は、既存ライブラリのプロフィールと参照画像を基準に人間が行います。

