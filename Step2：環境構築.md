## 1. Pythonの環境を作る
### Pythonのバージョンチェック>>インストールしたPythonにパスが通っているか確認する
- パスが通っているとは
```
$ git
```
　以上のようにフルパスを入力せずにプログラム名だけで実行できる状態のこと。
- 環境変数「PATH」の中身と、使われ方（以下は例）
```
$ echo $PATH
/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/homebrew/bin
```
出力
```
/usr/local/bin:
/usr/local/sbin:
/usr/bin:
/bin:
/usr/sbin:
/sbin:
/opt/homebrew/bin
```
例えばgitというコマンドを入力したとき、

1. /usr/local/bin/gitという実行ファイルがあるか確認し、あれば実行する。
2. なかった場合、/usr/local/sbin/gitという実行ファイルがあるか確認し、あれば実行する
3. なかった場合、/usr/bin/gitという実行ファイルがあるか確認し、あれば実行する
(環境変数PATHに書かれているディレクトリの数だけくり返す)
という流れで、実行するプログラムが決定される。

> 実行するプログラムが見つからなかった場合command not found: gitというエラーが出力される。この状態を「(gitコマンドに)PATHが通っていない」と呼ぶ。

### 参照
https://zenn.dev/d0ne1s/articles/1f435463551ac2

## 2. 依存ライブラリをインストールする