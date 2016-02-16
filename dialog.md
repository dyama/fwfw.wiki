## ダイアログを表示する

### オプション

* --type=[abortretryignore|ok|okcancel|retrycancel|yesno|yesnocancel] ... ボタンのタイプを指定します。
  * abortretryignore ... 「中止」「再試行」「無視」ボタンを表示します。
  * ok ... 「OK」ボタンのみを表示します。
  * okcancel ... 「OK」「キャンセル」ボタンを表示します。
  * retrycancel ... 「再試行」「キャンセル」ボタンを表示します。
  * yesno ... 「はい」「いいえ」ボタンを表示します。
  * yesnocancel ... 「はい」「いいえ」「キャンセル」ボタンを表示します。

* --icon=[asterisk|error|exclamation|hand|information|none|question|stop|warning] ... アイコンを指定します。
  * asterisk ...
  * error ...
  * exclamation ...
  * hand ...
  * information ...
  * none ...
  * question ...
  * stop ...
  * warning ...

* --caption="string" ... キャプションを指定します。
* --default=[1|2|3] ... デフォルトのボタンを指定します。

### 引数

ダイアログに表示するテキストメッセージを指定します。複数の引数を渡すと改行します。

### 標準入力

なし

### 結果

* 終了コード ... 常に 0 を返します。
* 標準出力 ...  ユーザーによってクリックされたボタン名が印字されます。

### 例

    fwfw.exe dialog --caption="質問" --icon=question --type=yesno "処理を実行しますか？"
      => yes