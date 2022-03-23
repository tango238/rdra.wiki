# インストール

```bash
$ npm install -g rdra
```


# 始め方

次のコマンドを実行すると雛形のYamlファイルが作成されます。

```bash
$ rdra init
```

## 0. エディタのセットアップ

Yamlファイルを編集する前に、エディタのセットアップをしておくと記述しやすくなります。

対応する JSON Schema を指定しておくと、入力内容をチェックしたり補完してくれます。

（追記が必要）

### VS Code

https://code.visualstudio.com/docs/languages/json

### IntelliJ

https://pleiades.io/help/idea/json.html


## 1. システムの名前を決める

対応予定: https://github.com/tango238/rdra/issues/6

まずはこれから開発するシステムの名前を決めましょう。

先ほど生成されたYamlファイルに次のような記述を追加します。

```
system:
  name: 宿泊予約管理システム
  description: 寝床と朝食を提供する小規模な宿泊施設の宿泊予約を管理するシステム
```

## 2. アクターを記述する

システム名を設定が完了したら、そのシステムを使う人や関係者などを記述しましょう。

最初は列挙しながら雑に書いていく感じで良いです。

```
actor:
  - 宿泊客
  - 受付担当者
  - 運営管理者
```

一通りのアクターが出し終われば、説明などを追記していきましょう。
説明には主な担当業務など、そのアクターの役割がわかる説明が良いでしょう。

```
actor:
  - 宿泊客
  - name: 受付担当者
    description: 主にチェックインなど宿泊客に対する接客業務を行う
  - name: 運営管理者
    description: 主に宿泊施設の収益を管理する
```


```bash
$ rdra -f rdra.yml actor
```
