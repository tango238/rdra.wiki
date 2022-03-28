# インストール

```bash
$ npm install -g rdra
```


## エディタのセットアップ

このツールはYamlファイルを解析します。

Yamlファイルの記述内容は [JSON Schema](https://github.com/tango238/rdra/blob/main/src/schema.json) でチェックします。

Yamlファイルを編集時に記述内容がチェックされるよう、エディタのセットアップをしておくことをお勧めします。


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

1. [ビジネスコンテキストを記述する](https://github.com/tango238/rdra/wiki/%E3%83%93%E3%82%B8%E3%83%8D%E3%82%B9%E3%82%B3%E3%83%B3%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%92%E8%A8%98%E8%BF%B0%E3%81%99%E3%82%8B)

2. 業務フローを記述する

3. ユースケース（システム境界）を記述する

4. 状態を記述する

5. バリエーション、条件を記述する


# その他の始め方

## ユースケースから書き始める

すでにシステムが運用中でそこから業務を書き起こしたい場合は、ユースケースから書き始めることもできます。

1. ユースケースを記述
2. ユースケースに紐づく画面を記述
3. 画面で登録・表示する情報を記述
4. その他、条件・バリュエーションなどを記述
5. 業務・BUC・アクティビティからユースケースに繋げる