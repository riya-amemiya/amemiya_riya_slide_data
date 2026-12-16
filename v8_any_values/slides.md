---
theme: seriph
background: white
title: V8がなぜJSの値をanyのように扱えるのか
info: |
  JavaScriptの変数には、数値も文字列もオブジェクトもundefinedも入ります。
  そのJavaScriptを動かすV8は、変数の型をコンパイルの時点で決めるC++で書かれています。
  V8がどの値も同じ型で持ち、使うたびに種類を調べてC++の型に変える仕組みを、Node.jsの出力とV8のソースで追います。
layout: center
defaults:
  layout: center
drawings:
  persist: false
transition: slide-left
mdc: true
seoMeta:
  ogImage: auto
  ogDescription: "V8がどの値も同じ型で持ち、使うたびに種類を調べてC++の型に変える仕組みを、Node.jsの出力とV8のソースで追います。"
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
C++では、変数の型をコンパイルの時点で決めます<br>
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

# `Tagged<Object>` の中身

<div class="tag-fig">
  <div class="tag-mode">Node.js 26では64bitの数が1個</div>
  <div class="tag-row">
    <div class="tag-name">小さな整数</div>
    <div class="word"><div class="pay">32bitの整数</div><div class="tag half">下位32bitはすべて0</div></div>
  </div>
  <div class="tag-row">
    <div class="tag-name">それ以外</div>
    <div class="word"><div class="pay">メモリ上の置き場所</div><div class="tag">1</div></div>
  </div>
</div>

<p class="lede">
小さな整数は、この数の中にそのまま入れます<br>
V8ではSmiと呼びます<br>
それ以外の値はメモリに置いて、その置き場所を入れます
</p>

<p class="lede">末尾のビットが0なら整数、1なら置き場所です</p>

---

<AnyAnimation />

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
<code>1</code> はSmiと表示されます<br>
<code>1.5</code> と文字列とオブジェクトは、置き場所が表示されます<br>
置き場所はどれも奇数、つまり末尾のビットが1です
</p>

---

# 置き場所の先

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
メモリに置いた値は、先頭にMapの置き場所を持っています<br>
Mapには、その値の種類が書いてあります
</p>

<p class="lede">末尾のビットとMapを読めば、どの値でも種類がわかります</p>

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
<code>lhs</code> と <code>rhs</code> が、足し算の左と右の値です<br>
<code>IsNumber</code> で数値だとわかったら、<code>Cast&lt;Number&gt;</code> で数値の型に変えてから足しています<br>
文字列も同じで、<code>IsString</code> のあとに <code>Cast&lt;String&gt;</code> です
</p>

---

# 調べる前と調べたあと

<div class="cast-fig">
  <div class="cast-cell">
    <div class="cast-type">Tagged&lt;Object&gt;</div>
    <div class="cast-note">中身を読むコードは<br>コンパイルできない</div>
  </div>
  <div class="cast-step">
    <div class="cast-how">IsStringで確かめて<br>Cast&lt;String&gt;</div>
    <div class="cast-arrow">→</div>
  </div>
  <div class="cast-cell done">
    <div class="cast-type">Tagged&lt;String&gt;</div>
    <div class="cast-note">文字列として読める</div>
  </div>
</div>

<p class="lede">
<code>Tagged&lt;Object&gt;</code> のままでは、整数なのか置き場所なのかも決まっていません<br>
種類を確かめた値だけが、中身を読める型になります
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
<code>unknown</code> を <code>typeof</code> で絞り込むのと同じ形です<br>
V8の中の値は、TypeScriptでいうと <code>any</code> より <code>unknown</code> に近いです
</p>

---

<p class="lead-q">
じゃあundefinedやnullは<br>どこにある？
</p>

---

# undefinedの置き場所

<div class="code-sm">

```sh
$ node --allow-natives-syntax -e '%DebugPrint(undefined); %DebugPrint(null); %DebugPrint(true)' | grep '^DebugPrint'
DebugPrint: 0x2c9d397c0011: [Oddball] in ReadOnlySpace: #undefined
DebugPrint: 0x2c9d397c0041: [Oddball] in ReadOnlySpace: #null
DebugPrint: 0x2c9d397c00b1: [Oddball] in ReadOnlySpace: #true
```

</div>

<p class="lede">
<code>undefined</code> も <code>null</code> も <code>true</code> も、メモリに置いたオブジェクトです<br>
V8ではOddballと呼びます
</p>

<p class="lede">読み取り専用の領域に1個ずつあって、変数に入るのはその置き場所です</p>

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
V8はどの値も同じ型で持って<br>使うたびに種類を調べて、C++の型に変えています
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
