ErmineJの実行にはお使いのマシンにJava Runtime Environmenがインストールされている必要があります。
macOSおよびwindowsでのermineJの環境構築・利用方法をまとめました。

# macOS の場合：
[ErmineJのHP](http://erminej.chibi.ubc.ca/download/) から、WebStart でErmineJを起動する。(Run ermineJ now with WebstartセクションのClick "here" をクリック; セキュリティ等の理由で自動で起動しない場合は、Controlキーを押しながら起動。)

上記の方法で起動しない場合。HPからMac用のアプリケーションをダウンロードし、インストールする。ダブルクリックして起動。セキュリティ等の理由でOS側から起動が拒絶される場合は、Controlキーを押しながら起動。


# Windows の場合：
## ファイル準備
1) [https://erminej.msl.ubc.ca/download/](https://erminej.msl.ubc.ca/download/) からWindows用インストーラーをダウンロード。
2) [http://jdk.java.net](http://jdk.java.net) から、 JDK14 を選択し、windows/x64 のzipファイルをダウンロード。

## 解凍・インストール
3) 1)でDLしたファイルを実行。インストーラーが走るので、任意のパスにインストール。このパスは後で使用する。（例： c:¥Program Files(x86)¥ermineJ ）
4) 2)でDLしたファイルを解凍。フォルダごとc:に移動する。このパスは後で使用する。（例： c:¥jdk-14.0.1）

この段階ではまだermineJを起動することはできません。

## 環境変数の変更

5) 「スタート」-「設定」を開く。
6) 上部の検索窓から「環境変数」と入力し、「環境変数を編集」を選ぶ。
7) ユーザー環境変数を以下のように追加する。

* 新規の変数として変数名 ERMIMEJ_HOME を作成し、変数値として ３）でインストールしたフォルダパスを指定する。「ディレクトリの参照...」で選択しても良い。

* 新規の変数として変数名 JAVA_HOME を作成し、変数値として ４）で移動したフォルダパスを指定する。「ディレクトリの参照...」で選択しても良い。

8) ユーザー環境変数の "Path" を選択し、「編集...」を押す。いくつかすでに設定されている変数値が出てくるが、「新規」を押して以下2つを追加する。

* %ERMIMEJ_HOME%¥bin

* %JAVA_HOME%¥bin

9) OKを押して設定を上書きする。

10) ErmineJを実行する。ErmineJのウィンドウが出ればOK。
