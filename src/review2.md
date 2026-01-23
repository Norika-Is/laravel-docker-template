# Laravel Lesson レビュー②

## Todo編集機能

### @method('PUT')を記述した行に何が出力されているか
- <input type="hidden" name="_method" value="PUT">
### findメソッドの引数に指定しているIDは何のIDか
- レコードの主キーの値
### findメソッドで実行しているSQLは何か
- 該当するidのデータを1件取得
### findメソッドで取得できる値は何か
- Todoモデルのインスタンス
### saveメソッドは何を基準にINSERTとUPDATEを切り替えているのか
- exitsプロパティがtureの時はUPDATE、falseの時はINSERTに切り替えている
## Todo論理削除

### traitとclassの違いとは
- トレイトとはクラスにプロパティやメソッドを追加するための機能
- クラスの継承とは異なり1つのクラスに複数のトレイトを追加することができる
- トレイト自体はインスタンス化できない
### traitを使用するメリットとは
- 複数のクラス間でコードを共通化・再利用することが可能
## その他

### TodoControllerクラスのコンストラクタはどのタイミングで実行されるか
- TodoControllerのメソッドが呼び出された時
### RequestクラスからFormRequestクラスに変更した理由
- FormRequestクラスは、バリデーションを行うクラスの基本となるクラスだから
### $errorsのhasメソッドの引数・返り値は何か
- 引数はキーcontentの値の文字列、返り値はboolian
### $errorsのfirstメソッドの引数・返り値は何か
- 引数はname属性の文字列、返り値はエラーメッセージ

### フレームワークとは何か
- すでに用意された枠組みのこと
- 肉付けをするだけで誰でも一定品質のプロダクトを作成できる
### MVCはどういったアーキテクチャか
- 開発効率を高めるために作られたアーキテクチャ
- 再利用性・可読性を優れ、保守性を高めてくれる
### ORMとは何か、またLaravelが使用しているORMは何か
- プログラミング言語のClassとデータベースのテーブルをマッピング（関連付け）することでSQLを直接操作することなく、データベースとマッピングされたClassのメソッドを用いることでDBとやり取りを行うことができる
- Eloquent
### composer.json, composer.lockとは何か
- composer.jsonは、依存するパッケージを定義するためのファイルで、記載されたパッケージやライブラリをもとに、composer installでインストールされる。
- composer installを行うと自動的に作成されるファイルで、composer install時に参照したパッケージやパッケージのバージョン情報がcomposer.lockに書き込まれ、2回目以降のcomposer installはcomposer.lockが参照される。
### composerでインストールしたパッケージ（ライブラリ）はどのディレクトリに格納されるのか
- venderディレクトリ
