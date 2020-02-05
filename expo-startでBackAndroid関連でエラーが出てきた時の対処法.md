# expo startでBackAndroid関連でエラーが出た時の対処法

## 対処法

プロジェクト直下にある
node_modules/react-native/Libraries/react-native
の中にあるreact-native-implementation.jsを編集します。

```react-native-implementation.js
// 下記のメソッドを削除またはコメントアウトする
get BackAndroid() { return require('BackAndroid'); },

// 下記のメソッドを作成する
get BackHandler() { return require('BackHandler'); },
```

これで解決できる。