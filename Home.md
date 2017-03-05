# JavaScript Study

## if文

### true falseの判定

#### falseのパターン

```JavaScript
var a = false;
var b = undefined;
var c = '';
var d = 0;
var e = null;
```

#### trueのパターン

```JavaScript
var f = true;
var g = 'hoge';
var h = 1;
var i = [];
var j = {};
var k = function() {};
```

### 実際の処理

```JavaScript
if (a) {
  // この処理は流れない
}
if (b) {
  // この処理は流れない
}
if (c) {
  // この処理は流れない
}
if (d) {
  // この処理は流れない
}
if (e) {
  // この処理は流れない
}
if (f) {
  // この処理は流れる
}
if (g) {
  // この処理は流れる
}
if (h) {
  // この処理は流れる
}
if (i) {
  // この処理は流れる
}
if (j) {
  // この処理は流れる
}
if (k) {
  // この処理は流れる
}
```

### 複雑な判定式
```
// and
if (true && false) {
  // この処理は流れない
} else {
  // この処理は流れる
}

// or
if (true || false) {
  // この処理は流れる
} else {
  // この処理は流れない
}
```

## 型

### 型の種類
 
|型|説明|書き方|
|---|---|---|
|String|文字列|'', ""|
|Number|数字|1, 10|
|Boolean|真偽値|true, false|
|Object|オブジェクト|{}|
|Array|配列|[]|
|Function|関数|function() {}|
|null|空っぽ(メソッドなし)|null|
|undefined|未定義(メソッドなし)|undefined|

### 型のメソッド

#### `__proto__`（メソッドを返してくれるメソッド）

```JavaScript
var str = 'string';
var num = 10;
var arr = [];
var obj = {};
var fun = function() {};

console.log(str.__proto__);
console.log(num.__proto__);
console.log(arr.__proto__);
console.log(obj.__proto__);
console.log(fun.__proto__);
```

## window

* `window`すべてを包括するオブジェクトである。
* `window`は省略できる。
* `window`を経由して値の参照ができる。

```JavaScript
console.log(window);
window.console.log(window);
```
