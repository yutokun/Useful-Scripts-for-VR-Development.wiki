![PrefabTester](PrefabTester.gif)

こういうこと、ありますよね？

>  アセットを手に入れたら Prefab が大量に入っており、1個1個テストするのが面倒… VR 用だから自分の傍で見たい…

そんなときのためのコンポーネントです。登録した Prefab を、ハンドコントローラ－操作で自分の近くにスポーンします。大量の Prefab を高速に切り替えて確認できます。

# 準備

スポーンしたい位置に Prefab Tester スクリプトを配置します。

**Prefabs** 配列にテストしたい Prefab を突っ込みます。ドラッグでまとめて突っこむのが良いです。

![Prefab Tester](PrefabTester.png)

**Hud** に TextMesh Pro を指定しておくと、プレハブ名と個数が表示されます。

![HUD](PrefabTester - HUD.png)

# 使い方

今のところ Oculus Touch 用です。

| 操作                       | 実行内容                                          |
| -------------------------- | ------------------------------------------------- |
| 人差し指トリガー or A or X | 現在の番号の Prefab を `Destroy()` して再スポーン |
| 右スティック ← →           | 前・次の Prefab へ                                |
| 右スティック ↑ ↓           | 大きさ変更                                        |
| B or Y                     | スポーンされた Prefab を `Destroy()`              |