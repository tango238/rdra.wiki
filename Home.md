# インストール

```bash
$ npm install -g rdra
```


## エディタのセットアップ

このツールはYamlファイルを解析します。

Yamlファイルの記述内容は [JSON Schema](https://github.com/tango238/rdra/blob/main/src/schema.json) でチェックします。

Yamlファイルを編集する前に、JSON Shema がチェックされるよう、エディタのセットアップをしておくと、入力内容をチェックしたり補完してくれたり便利になります。


（追記が必要）

### VS Code

https://code.visualstudio.com/docs/languages/json

### IntelliJ

https://pleiades.io/help/idea/json.html


# 始め方

次のコマンドを実行すると雛形のYamlファイルが作成されます。

```bash
$ rdra init
```

1. [ビジネスモデルを記述する](https://github.com/tango238/rdra/wiki/1.-%E3%83%93%E3%82%B8%E3%83%8D%E3%82%B9%E3%83%A2%E3%83%87%E3%83%AB%E3%82%92%E8%A8%98%E8%BF%B0%E3%81%99%E3%82%8B)

2. 業務を記述する

3. システム境界を記述する

4. バリエーション、条件を記述する

5. 状態を記述する