# Gulp

## Gulpとは
Node.jsのStreamAPIを利用したビルドシステム。
Gruntが同期処理で実行されるのに比べ、Gulpは非同期処理で実行されるため処理速度が早い。

[http://gulpjs.com/](http://gulpjs.com/)
（サイトがおしゃれ!）


## Gulpを使うために覚えておくこと

* gulpやNodeを使うためにはpackage.jsonが必要となる。
* gulpで使うモジュールはnpm installして導入する
* npm installしたものはpackage.jsonで管理する
*gulpを使う際にはnode_modulesに大量のファイルが入るためgitで管理することが前提になる
    その際に.gitignoreにはnode_modulesと.DS_Storeが必要となる（別途サービスに応じて記述する）


## 導入

### 導入手順

* gulp-cliをインストール
* プロジェクトを作成
  * package.jsonを作成
  * gulpをインストール
  * gulp-sassをインストール
  * gulpfile.jsを作成
* gulpコマンド実行

* Node.jsはインストールされている前提

### Gulpコマンドを叩けるようにgulp-cliをインストール

```JavaScript
$ npm i -g gulp-cli
```

### プロジェクトを作成
#### package.jsonを作成

```JavaScript
$ npm init
```

ターミナルで色々聞かれるけどすべてEnterを連打。


#### gulpをインストール

```
$ npm i -D gulp
```


#### sassをインストール

```
$ npm i - gulp-sass 
```


#### gulpfile.jsを作成

中身はこんな感じ
```JavaScript
var gulp = require('gulp');
var sass = require('gulp-sass');
```


・package jsonの中身について
 1,dependenciesとdevDependenciesがある
    →dependenciesは本番環境で実行されるもの
    →devDependenciesはgulpなどの開発環境のみで実行されるもの
    →豆知識　npm i -S パッケージ名でdependenciesに自動で記述される。
    →豆知識　npm i -D パッケージ名でdevDependenciesに自動で記述される。

***sass導入まで
１、自分の作業フォルダを作成
２、そのフォルダでnpm init 後　Enter連打で、package.jsonが生成される。
３、npm i -D gulp gulp-sass　でgulpとgulp sassをdevDependenciesに追加
４、gulpfile.jsを作成
    var gulp = require('gulp');
    var sass = require('gulp-sass');
    のように、var 変数名 = require('パッケージ名')を定義する。


    //          ↓は自分がつけた名前。hogeでも動く
    gulp.task('sass', function() {
        gulp.src('./sass/**/*.scss')
        .pipe(sass())
        .pipe(gulp.dest('./css'));
    });

    gulp.taskの第一引数に指定した文字列（今回の場合は'sass'）が実際のコマンドになる（gulp sass）

gulp.taskの第一引数に 'default'を指定するとコマンドは gulp　だけで実行される
    gulp.task('default', function() {
        gulp.watch('./sass/**/*.scss', ['sass']);
    });

 
 ・おまじない
 gulp.src('./sass/**/*.scss')の前にreturnを書いておく
 　→return gulp.src('./sass/**/*.scss')
