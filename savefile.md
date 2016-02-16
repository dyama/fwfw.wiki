## 「ファイルを保存」ダイアログを表示する

### オプション

* --defaultext=".ext" ... デフォルトの拡張子を指定します。
* --filename="filename" ... デフォルトのファイル名を指定します。
* --filter="desc1|ext1|desc2|ext2|..." ... 拡張子フィルタを指定します。
* --title="string" ... タイトルバー文字列を指定します。
* --initialdir="path" ... 初期のディレクトリを指定します。

### 引数

なし

### 標準入力

なし

### 結果

* 終了コード ... 常に 0 を返します。
* 標準出力 ... 指定されたファイルパスを印字します。

### 例

    fwfw.exe savefile --filter="DXF file(*.dxf)|.dxf|テキストファイル(*.txt)|.txt" --title="指定してください。"
      => C:\\Windows\\Temp\\foobar.txt