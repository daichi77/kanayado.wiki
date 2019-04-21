# react-native-dotevの導入

## .envの作成
このrepoの直下(`README.md`などがあるフォルダ階層)に、`.env`ファイルを作成し、以下のように入力してください。

```
API_KEY=gem169e2a5a4fb
```

## node_modulesの再インストール
node_modulesにcachedがあると、起動時エラーが発生する場合がある。その時は、node_modulesディレクトリを削除し、再インストール必要がある。

### npm install
npmを使用している場合は、node_modulesディレクトリとpackage-lock.jsonを削除し、以下を実行。

```
npm install 
npm install react-navigation@^3.0.0
```

### yarn install
yarnを使用する場合は、node_modulesディレクトリとyarn.lockを削除し、以下を実行。ここで、package-lock.jsonがあると警告されるため、消したほうがいいかもしれない。消さなくても動く。

```
yarn install --ignore-engines
```