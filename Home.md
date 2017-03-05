# JavaScript Study

## true falseの判定

### falseのパターン

```JavaScript
var a = false;
var b = undefined;
var c = '';
var d = 0;
var e = null;
```

### trueのパターン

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


```
// String  　 →　'',"",文字列
// Number  　 →　数字
// Boolean    →　true, false
// Object   　→　{}
// Array   　 →　[]配列
// Function   →　function 関数
// null  　　  →　null 空っぽ (メソッドなし)
// undefined  →　未定義(メソッドなし)
// 
// __proto__　をコンソール打つと使えるメソッドを返してくれるメソッド

var str = 'string';
var num = 10;
var arr = [];
var obj = {};
var fun = function() {};

// console.log(num.__proto__);
// console.log(arr.__proto__);
// console.log(str.__proto__);
// console.log(obj.__proto__);
// console.log(fun.__proto__);
// 
// if (true && arr.length) 条件 and
// if (true || false) 条件 or

// windowとは・・・すべてを包括する
// 
console.log(window);
// ↓
window.console.log(window);
```