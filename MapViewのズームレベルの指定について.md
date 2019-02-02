## MapViewのズームレベルの指定について
ズームレベルの指定が分かりにくかったため、今度ズームレベルを変更する人に向けて共有しておきます。
ズームレベルに指定は、以下のように行うます。
```
latitudeDelta: 0.010,
longitudeDelta: 0.010,
```
この場合の表示は、以下の通りです。

<img src="https://user-images.githubusercontent.com/28621480/52161831-9e472980-270e-11e9-9cae-6b2c9e9b9bb7.png" width="400">


## ズームしたい場合
値を小さくすればいいです。
```
latitudeDelta: 0.005,
longitudeDelta: 0.005,
```
<img src="https://user-images.githubusercontent.com/28621480/52161854-fda53980-270e-11e9-80e8-3d95b53afcb8.png" width="400">