![Pointer](Pointer.gif)

ハンドコントローラーでポイント&クリックを行うためのコンポーネントです。

# 準備

- Oculus プラットフォームで使用する場合、Scripting Define Symbols に OCULUS を追加します。
- WIP: ~~SteamVR で使用する場合、Scripting Define Symbols に STEAMVR を追加します。~~

# 使い方

## ポインター

- ハンドコントローラーの子に、このコンポーネントを追加します。
- LineRenderer の見た目をお好みで変更します。


## クリック対象のオブジェクト

Pointer は、IPointable を継承したオブジェクトをクリック可能にします。
目的に応じて `public class Button : IPointable` 等を作成すると、

- ポインターが当たった時
- クリックされたとき
- ポインターが外れた時

の処理を定義することができます。