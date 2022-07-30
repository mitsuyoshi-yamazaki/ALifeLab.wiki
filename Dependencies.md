# Dependencies
## 全般

`$ yarn add` で `package.json` の `dependencies`, `devDependencies` に追加される。

- dependencies
  - 自プロジェクトが他プロジェクトのdependencyであるときに参照される
- devDependencies
  - 自プロジェクトが最上位であるときに参照される
  - 暗黙的にdependenciesを含む

https://docs.npmjs.com/cli/v6/configuring-npm/package-json#dependencies

### 追加

```shell
# 出力が多いためgrep
$ yarn info <package name> | grep name

# devDependenciesに入れる際は yarn add --dev
$ yarn add <package name>
```

### 削除
```shell
$ yarn remove <package name>
```

## パッケージのアップデート
```
# minorバージョンの更新
$ yarn upgrade <package name>

# majorバージョン含めた更新
$ yarn upgrade --latest <package name>

# 全て更新
$ yarn upgrade --latest
```

## パッケージ

- babel
  - トランスパイルに必要らしい
- webpack
  - 複数のtsファイルをひとつのjsファイルに結合する過程に使用
- webpack-dev-server
  - ローカルホスティング

## 他プロジェクト
- https://github.com/mitsuyoshi-yamazaki/AntOS/wiki/How-to-update-dependencies