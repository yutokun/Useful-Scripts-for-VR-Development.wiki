![Tween](Tween.gif)

拡張メソッドとして使える Tween ライブラリです。DOTween みたいな。
必要になったものから付け足しているので、対応範囲は狭いですが、見ての通りシンプルなので拡張は容易です。PR くれていいのよ。

# 使い方

本スクリプトをプロジェクトに入れるだけ。シーンに配置する必要はありません。

## スケールの Tween
目標のスケールと所要時間を指定します。
```c#
transform.Scale(scale: 2f, duration: 2f);
```

## TextMesh Pro の色を Tween
目標の色と所要時間を指定します。
```c#
textMeshPro.FadeText(Color.blue, duration: 1f);
```

## マテリアルの色を Tween
目標の色と所要時間を指定します。
```c#
mat.FadeMaterial(Color.red, duration: 1f);
```

## float の Tween
開始、終了、所要時間と、Tween 結果を適用するための Action を渡します。
Action は Tween が完了するまで毎フレーム実行されます。
```c#
Tween.Float(start: 0f, end: 10f, duration: 3f, action: result => target = result);
```

# 制限事項

- 実装済みの範囲が超狭い
- カーブは未実装です（やりたいとは思っている）