## node, npm, yarn

下記ページからnodeをダウンロードして、node, npm が使えるようにしてください。

* https://nodejs.org/en/

yarn をインストールしてください。

```
npm install -g yarn
```

## imagemagick

参考: [ImageMagickを使う（Windows編） - Qiita](https://qiita.com/iwase10moya/items/3a55ac29d5e7bab1dc67)

`ImageMagick-7.0.8-58-portable-Q16-x64.zip` をダウンロード・解凍し、そのPATHを `application.conf` の `imagemagick.dir` に設定する。必ず `portable` と書いてあるものをダウンロードしてください。

注意

* LGTMoonはimagemagickの `convert` コマンドを利用します。
* Windows 10 には imagemagick の `convert` とは全く異なる `convert` コマンドが存在しています。コマンドが正しく動かない場合は、imagemagickのPATHが正しく設定されているかを確認してください。

## Docker

PostgreSQL は Docker を使うのが楽です。Docker for Windows をインストールしてください。

## アプリケーション起動

コマンドプロンプトを使っている場合

```
activator.bat run
```

MINGW64 や Git Bash などを使っている場合

```
./activator run
```
