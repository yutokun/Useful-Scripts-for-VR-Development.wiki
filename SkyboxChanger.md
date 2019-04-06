![SkyboxChanger](SkyboxChanger.gif)

ランタイムで Skybox を変更する際に、IBL も一緒に更新するスクリプトです。

# 準備

シーンのどこかに置きます。

ReflectionProbe (IBL) を焼きます。

Reflection Probe (IBL) のインポート設定を **Read/Write Enabled** と **RGB 16bit（Automatic 以外）** にします。

![SkyboxChanger-Readable](SkyboxChanger-Readable.png)

![SkyboxChanger](SkyboxChanger-Format.png)

更新する Reflection Probe (IBL) を Inspector で指定します。

![SkyboxChanger](SkyboxChanger.png)

# 使い方

新しい Skybox （のマテリアル）をこの関数に渡すと IBL ごと更新されます。

```c#
skyboxChanger.ChangeWithIBL(Material newSkybox)
```

