# Gulp

## Gulpとは
Node.jsのStreamAPIを利用したビルドシステム。
Gruntが同期処理で実行されるのに比べ、Gulpは非同期処理で実行されるため処理速度が早い。

[http://gulpjs.com/](http://gulpjs.com/)
（サイトがおしゃれ!）

## Gulpを使うために覚えておくこと

* gulpやNodeを使うためにはpackage.jsonが必要となる。
* gulpで使うモジュールはnpm installして導入する。
* npm installしたものはpackage.jsonで管理する。
* gulpを使う際にはnode_modulesに大量のファイルが入るためgitで管理することが前提になる。
* .gitignoreにはnode_modulesと.DS_Storeが必要となる。（別途サービスに応じて記述する）

## 導入手順

Node.jsはインストールされている前提。

* gulp-cliをインストール
* プロジェクトを作成
  * package.jsonを作成
  * gulpをインストール
  * gulp-sassをインストール
  * sassディレクトリとcssディレクトリとファイルを作成
  * gulpfile.jsを作成
* gulpコマンド実行


### gulp-cliをインストール

```JavaScript
$ npm i -g gulp-cli　
```
Gulpコマンドを叩けるようにする。

### プロジェクトを作成

#### package.jsonを作成

```JavaScript
$ npm init　　--yes
```

#### gulpをインストール

```
$ npm i -D gulp
```

#### gulp-sassをインストール

```
$ npm i -D gulp-sass 
```

#### sassディレクトリとcssディレクトリとファイルを作成

```
$ mkdir sass
$ mkdir css
$ touch style.css
```

#### gulpfile.jsを作成

```JavaScript
var gulp = require('gulp');
var sass = require('gulp-sass');

gulp.task('sass', function() {
  return gulp.src('./sass/**/*.scss')
    .pipe(sass())
    .pipe(gulp.dest('./css'));
  });
});
gulp.task('default', function() {
  gulp.watch('./sass/**/*.scss', ['sass']);
});
```

* `var 変数名 = require('パッケージ名');`で、パッケージを呼び出すことができる。
* `gulp.task`の第一引数に指定した文字列がgulpコマンドで実行する際の名前になる。
* 今回の場合は`gulp.task('sass'`の`'sass'`がコマンドの名前になるので、`gulp sass`で実行される。
* 名前が長くなりすぎると実行する際に手間になるので、短い名前が好まれる。
* `gulp.task('default'`の`'default'`は`gulp`とコマンドを打つだけで実行される。




## package jsonについて

### dependenciesとdevDependencies

#### dependencies

* dependenciesは本番環境で実行されるもの。
* `$ npm i -S パッケージ名`でdependenciesに自動で記述される。

#### devDependencies

* devDependenciesはgulpなど、開発環境でのみ実行されるもの。
* `$　npm i -D パッケージ名`でdevDependenciesに自動で記述される。

