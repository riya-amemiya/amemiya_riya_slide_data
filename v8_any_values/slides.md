---
theme: seriph
background: white
title: V8がなぜJSの値をanyのように扱えるのか
info: |
  JavaScriptの変数には、数値も文字列もオブジェクトもundefinedも入ります。
  そのJavaScriptを動かすV8は、変数の型がコンパイル時に決まるC++で書かれています。
  V8がどの値も同じ型で持ち、使うたびに種類を調べてCastする仕組みを、Node.jsの出力とV8のソースで追います。
layout: center
defaults:
  layout: center
drawings:
  persist: false
transition: slide-left
mdc: true
seoMeta:
  ogImage: auto
  ogDescription: "V8がどの値も同じ型で持ち、使うたびに種類を調べてCastする仕組みを、Node.jsの出力とV8のソースで追います。"
events:
  - name: "TSKaigi Mashup #6 × 五反田.ts｜初登壇歓迎！忘年LT会"
    url: https://tskaigi.connpass.com/event/414192/
    date: 2026-12-21
tags:
  - V8
  - JavaScript
css: unocss
highlighter: shiki
---

<style>
@import './style.css';
</style>

<div class="w-full">
  <h1 class="mega">
    V8がなぜJSの値を<br>
    <span class="accent">any</span>のように扱えるのか
  </h1>
  <div class="byline">西 悠太 <span class="venue">/ 株式会社ダイニー</span></div>
</div>

---

<h1 style="margin-bottom:20px">自己紹介</h1>

<div class="intro-grid">
  <div class="bio">
    <p><strong>西 悠太</strong> <span>(Nishi Yuta)</span></p>
    <p><strong>21歳</strong>(重要、important)</p>
    <p>V8 Contributor</p><p>Platform Engineer at Dinii Inc.</p><p>TSKaigi Staff</p>
    <p style="margin-top:24px;">TypeScriptが好きです<br>V8にパッチを送るのも好きです<br>あと野球も好きです</p>
    <div class="role">@riya-amemiya</div>
  </div>
  <img class="avatar" src="/icon.png" alt="プロフィール画像" />
</div>

---

```ts
let x: any = 1;
x = "hi";
x = {};
x = undefined;
```

<p class="lede">
TypeScriptでこれを書くと、レビューで止められると思います<br>
でもJavaScriptの変数は、もともと全部これです
</p>

---

# JavaScriptを動かすV8

<p class="lede">
このコードを動かすのは、V8というJavaScriptエンジンです<br>
ChromeにもNode.jsにも入っています
</p>

<p class="lede">そのV8は、C++で書かれています</p>

---

# C++の変数の型

```cpp
int main() {
  int n = 1;
  n = "hi";
}
```

```sh
$ clang++ main.cpp
main.cpp:3:7: error: assigning to 'int' from incompatible type 'const char[3]'
    3 |   n = "hi";
      |       ^~~~
1 error generated.
```

<p class="lede">
C++では、変数の型はコンパイル時に決まります<br>
<code>int</code> の変数に文字列を入れると、コンパイルが通りません
</p>

---

<p class="lead-q">
型が決まっているC++で<br>何でも入る変数をどう作るんだろう？
</p>

---

# V8の中での型

| JavaScriptの値 | V8のC++での型    |
| -------------- | ---------------- |
| `1`            | `Tagged<Object>` |
| `"hi"`         | `Tagged<Object>` |
| `{}`           | `Tagged<Object>` |
| `undefined`    | `Tagged<Object>` |

<p class="lede">
V8の中では、JavaScriptのどの値も <code>Tagged&lt;Object&gt;</code> という1つの型に入ります<br>
<code>x</code> に何を入れても、C++から見た型は変わっていません
</p>

---

# ヒープとポインタ

<div class="ptr-fig">
  <div>
    <div class="hobj-name">変数 x</div>
    <div class="ptr-var">ポインタ</div>
  </div>
  <div class="cast-arrow">→</div>
  <div>
    <div class="hobj-name">ヒープ</div>
    <div class="hcells ptr-heap"><div class="hcell">1.5</div><div class="hcell hit">"hi"</div><div class="hcell">{}</div></div>
  </div>
</div>

<p class="lede">
<code>Tagged&lt;Object&gt;</code> の中身には、ヒープとポインタが出てきます
</p>

<p class="lede">
ヒープは、実行中に作ったデータを置いておくメモリの領域です<br>
文字列やオブジェクトの中身は、ヒープに置かれます
</p>

<p class="lede">
ポインタは、ヒープのどこに置いたかを表すアドレスです<br>
JavaScriptでいう参照に近いものです
</p>

---

# `Tagged<Object>` の中身

<div class="tag-fig">
  <div class="tag-mode">Node.js 26では64bitの値が1個</div>
  <div class="tag-row">
    <div class="tag-name">Smi</div>
    <div class="word"><div class="pay">整数</div><div class="tag">0</div></div>
  </div>
  <div class="tag-row">
    <div class="tag-name">ポインタ</div>
    <div class="word"><div class="pay">ヒープ上のアドレス</div><div class="tag">1</div></div>
  </div>
</div>

<p class="lede">
Smiは小さな整数で、値がそのまま入ります<br>
それ以外はヒープに置いて、そこへのポインタが入ります
</p>

<p class="lede">V8は末尾の1ビットをタグにしていて、0ならSmi、1ならポインタです</p>

---

# Node.jsで確かめる

<div class="code-sm">

```sh
$ node --allow-natives-syntax -e '%DebugPrint(1); %DebugPrint(1.5); %DebugPrint("hi"); %DebugPrint({})' | grep '^DebugPrint'
DebugPrint: Smi: 0x1 (1)
DebugPrint: 0x13244cb58571: [HeapNumber] in OldSpace
DebugPrint: 0x13244cb58251: [String] in OldSpace: #hi
DebugPrint: 0x32fc8a76d421: [JS_OBJECT_TYPE]
```

</div>

<p class="lede">
<code>1</code> はSmiです<br>
<code>1.5</code> は整数ではないので、ヒープに置かれます<br>
文字列とオブジェクトもヒープにあって、<code>0x</code> から始まる値がポインタです
</p>

---

# V8のMap

<p class="lede">ポインタの先を読むと、Mapというものが出てきます</p>

| JavaScriptの `Map`               | V8のMap                              |
| -------------------------------- | ------------------------------------ |
| `new Map()` で作る               | V8がオブジェクトごとに持たせる       |
| キーと値を入れておくコレクション | そのオブジェクトの種類を記録したもの |
| JavaScriptのコードから使う       | JavaScriptのコードからは見えない     |

<p class="lede">
名前は同じですが、JavaScriptの <code>Map</code> とは別のものです<br>
ここから先のMapは、V8のMapのことです
</p>

---

# ポインタの先

<div class="heap-fig">
  <div>
    <div class="hobj-name">HeapNumber 1.5</div>
    <div class="hcells"><div class="hcell map">map</div><div class="hcell">value 1.5</div></div>
    <div class="hdown">↓</div>
    <div class="hmap"><div class="hmap-name">Map</div><div class="hmap-type">HEAP_NUMBER_TYPE</div></div>
  </div>
  <div>
    <div class="hobj-name">String "hi"</div>
    <div class="hcells"><div class="hcell map">map</div><div class="hcell">"hi"</div></div>
    <div class="hdown">↓</div>
    <div class="hmap"><div class="hmap-name">Map</div><div class="hmap-type">INTERNALIZED_ONE_BYTE_STRING_TYPE</div></div>
  </div>
  <div>
    <div class="hobj-name">JSObject {}</div>
    <div class="hcells"><div class="hcell map">map</div><div class="hcell">properties</div><div class="hcell">elements</div></div>
    <div class="hdown">↓</div>
    <div class="hmap"><div class="hmap-name">Map</div><div class="hmap-type">JS_OBJECT_TYPE</div></div>
  </div>
</div>

<p class="lede">
ヒープのオブジェクトは、先頭にMapへのポインタを持っています<br>
Mapの <code>instance_type</code> を読めば、種類がわかります
</p>

<p class="lede">タグとMapを読めば、どの値でも種類がわかります</p>

---

<p class="lead-q">
種類がわかったあと<br>C++の型はどうするの？
</p>

---

# `a + b` を処理するC++

<div class="code-sm">

```cpp
// src/objects/objects.cc
if (IsNumber(*lhs) && IsNumber(*rhs)) {
  return isolate->factory()->NewNumber(
      Object::NumberValue(Cast<Number>(*lhs)) +
      Object::NumberValue(Cast<Number>(*rhs)));
} else if (IsString(*lhs) && IsString(*rhs)) {
  return isolate->factory()->NewConsString(Cast<String>(lhs),
                                           Cast<String>(rhs));
}
```

</div>

<p class="lede">
<code>lhs</code> が左辺、<code>rhs</code> が右辺です<br>
<code>IsNumber</code> で数値だとわかったら、<code>Cast&lt;Number&gt;</code> してから足しています<br>
文字列も同じで、<code>IsString</code> のあとに <code>Cast&lt;String&gt;</code> です
</p>

---

# Castの前とあと

<div class="cast-fig">
  <div class="cast-cell">
    <div class="cast-type">Tagged&lt;Object&gt;</div>
    <div class="cast-note">-&gt;length() は<br>コンパイルエラー</div>
  </div>
  <div class="cast-step">
    <div class="cast-how">IsStringで調べて<br>Cast&lt;String&gt;</div>
    <div class="cast-arrow">→</div>
  </div>
  <div class="cast-cell done">
    <div class="cast-type">Tagged&lt;String&gt;</div>
    <div class="cast-note">-&gt;length() が呼べる</div>
  </div>
</div>

<p class="lede">
<code>Tagged&lt;Object&gt;</code> は、Smiかポインタかもわからない型です<br>
<code>Cast&lt;String&gt;</code> すると、Stringのメソッドを呼べる型になります
</p>

---

# TypeScriptで書くと

```ts
const add = (lhs: unknown, rhs: unknown) => {
  if (typeof lhs === "number" && typeof rhs === "number") {
    return lhs + rhs;
  }
  if (typeof lhs === "string" && typeof rhs === "string") {
    return lhs + rhs;
  }
};
```

<p class="lede">
<code>unknown</code> を <code>typeof</code> で絞り込むのと同じです<br>
V8の中の値は、TypeScriptでいうと <code>any</code> より <code>unknown</code> に近いです
</p>

---

<p class="lead-q">
じゃあundefinedやnullは<br>どこにある？
</p>

---

# undefinedもヒープにある

<div class="code-sm">

```sh
$ node --allow-natives-syntax -e '%DebugPrint(undefined); %DebugPrint(null); %DebugPrint(true)' | grep '^DebugPrint'
DebugPrint: 0x2c9d397c0011: [Oddball] in ReadOnlySpace: #undefined
DebugPrint: 0x2c9d397c0041: [Oddball] in ReadOnlySpace: #null
DebugPrint: 0x2c9d397c00b1: [Oddball] in ReadOnlySpace: #true
```

</div>

<p class="lede">
<code>undefined</code>、<code>null</code>、<code>true</code>、<code>false</code> は、Oddballというオブジェクトです<br>
読み取り専用の領域に1個ずつ置いてあって、変数に入るのはそこへのポインタです
</p>

---

# Oddballが持つtypeofの答え

| Oddball     | type_of       |
| ----------- | ------------- |
| `undefined` | `"undefined"` |
| `null`      | `"object"`    |
| `true`      | `"boolean"`   |
| `false`     | `"boolean"`   |

<p class="lede">Oddballは、<code>typeof</code> の答えを <code>type_of</code> というフィールドに持っています</p>

---

# typeofのC++

<div class="code-sm">

```cpp
// src/objects/objects.cc
Handle<String> Object::TypeOf(Isolate* isolate, DirectHandle<Object> object) {
  if (IsNumber(*object)) return isolate->factory()->number_string();
  if (IsOddball(*object))
    return handle(Cast<Oddball>(*object)->type_of(), isolate);
  if (IsUndetectable(*object)) {
    return isolate->factory()->undefined_string();
  }
  if (IsString(*object)) return isolate->factory()->string_string();
  if (IsSymbol(*object)) return isolate->factory()->symbol_string();
  if (IsBigInt(*object)) return isolate->factory()->bigint_string();
  if (IsCallable(*object)) return isolate->factory()->function_string();
  return isolate->factory()->object_string();
}
```

</div>

<p class="lede">
Oddballだとわかったら、<code>Cast&lt;Oddball&gt;</code> して <code>type_of</code> を読んでいます<br>
<code>typeof null</code> が <code>"object"</code> になるのは、V8ではここです
</p>

---

<p class="lead-q">
V8はどの値も同じ型で持って<br>使うたびに種類を調べて、Castしています
</p>

---

# 参考資料

<ul class="refs">
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/src/objects/tagged.h">src/objects/tagged.h</a></li>
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/include/v8-internal.h">include/v8-internal.h</a></li>
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/src/objects/heap-object.tq">src/objects/heap-object.tq</a></li>
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/src/objects/casting.h">src/objects/casting.h</a></li>
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/src/objects/objects.cc">src/objects/objects.cc</a></li>
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/src/objects/oddball.tq">src/objects/oddball.tq</a></li>
  <li>V8 14.6: <a href="https://github.com/nodejs/node/blob/v26.15.0/deps/v8/src/heap/setup-heap-internal.cc">src/heap/setup-heap-internal.cc</a></li>
</ul>

---

# ご清聴ありがとうございました
