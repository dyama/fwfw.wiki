## 「ファイルを開く」ダイアログを表示する

### オプション

* --defaultext=".ext" ... デフォルトの拡張子を指定します。
* --filename="filename" ... デフォルトのファイル名を指定します。
* --filter="desc1|ext1|desc2|ext2|..." ... 拡張子フィルタを指定します。
* --title="string" ... タイトルバー文字列を指定します。
* --initialdir="path" ... 初期のディレクトリを指定します。
* --multiselect=[true|false] ... 複数のファイルを選択できるようにします。

### 引数

なし

### 標準入力

なし

### 結果

* 終了コード ... 常に 0 を返します。
* 標準出力 ... 選択されたファイルリストを改行区切りで印字します。

### 例

    fwfw.exe openfile --filter="DXF file(*.dxf)|.dxf|テキストファイル(*.txt)|.txt" --title="選択してください。"
      => C:\\Windows\\Temp\\foobar.txt