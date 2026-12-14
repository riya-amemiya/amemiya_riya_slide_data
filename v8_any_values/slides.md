---
theme: seriph
background: white
title: V8がなぜJSの値をanyのように扱えるのか
info: |
  JavaScriptの変数には、数値も文字列もオブジェクトもundefinedも入ります。
  V8はこれらの値を、どれも同じ1ワードで持っています。
  末尾のビットでSmiとポインタを見分け、ポインタの先にあるMapで種類を知る仕組みを、バイトコードとV8のソースで追います。
layout: center
defaults:
  layout: center
drawings:
  persist: false
transition: slide-left
mdc: true
seoMeta:
  ogImage: auto
  ogDescription: "末尾のビットでSmiとポインタを見分け、ポインタの先にあるMapで種類を知る仕組みを、バイトコードとV8のソースで追います。"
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

# JavaScriptの変数

```ts
let x: any = 1;
x = "hi";
x = {};
x = undefined;
```

- 同じ変数に数値も文字列もオブジェクトも入れられる
- TypeScriptで型を付けるなら `any`

---

<p class="lead-q">
V8はこの変数を<br>どうやって持っているんだろう？
</p>

---

# バイトコードで見てみる

<div class="bc-map">
  <div class="bc-head">JavaScript</div><div class="bc-head">バイトコード</div>
  <div>let x = 1;</div><div>LdaSmi [1]&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = "hi";</div><div>LdaConstant [0]&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = {};</div><div>CreateEmptyObjectLiteral&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = undefined;</div><div>LdaUndefined&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>return typeof x;</div><div>TypeOf&nbsp;&nbsp;Return</div>
</div>

- Node.js 22に `--print-bytecode` を付けて出した
- `Star0` は直前の値をレジスタ `r0` にしまう命令
- どの値も同じ `r0` に入っている

---

<p class="lead-q">
レジスタ1個に<br>なんで何でも入るの？
</p>

---

# V8のソースにもanyがある

```ts
// src/builtins/array-flat.tq
transitioning javascript builtin ArrayPrototypeFlat(
    js-implicit context: NativeContext, receiver: JSAny)(...arguments): JSAny {
```

```ts
// src/builtins/base.tq
type JSPrimitive = Numeric | String | Symbol | Boolean | Null | Undefined;
type JSAny = JSPrimitive | JSReceiver;
```

- TorqueはV8の組み込み関数を書くための言語
- `flat` の `this` も戻り値も `JSAny`
- `JSAny` はJavaScriptから見える値を全部まとめた型

---

# C++では `Tagged<Object>`

```cpp
// src/objects/tagged.h
// Specialization for Object, where it's unknown whether this is a Smi or a
// HeapObject.
template <>
class V8_GSL_POINTER Tagged<Object> : public StrongTaggedBase {
```

- SmiかHeapObjectか、まだわからない値
- Smiは小さな整数
- HeapObjectはヒープに置いたオブジェクト

---

<p class="lead-q">
SmiとHeapObject<br>どうやって見分ける？
</p>

---

# 末尾のビットで見分ける

<div class="tag-fig">
  <div class="tag-mode">ポインタ圧縮あり、ヒープ上では32bit</div>
  <div class="tag-row">
    <div class="tag-name">Smi</div>
    <div class="word"><div class="pay">31bitの整数</div><div class="tag">0</div></div>
  </div>
  <div class="tag-row">
    <div class="tag-name">ポインタ</div>
    <div class="word"><div class="pay">4GBの領域内の位置</div><div class="tag">01</div></div>
  </div>
  <div class="tag-mode">ポインタ圧縮なし、64bit</div>
  <div class="tag-row">
    <div class="tag-name">Smi</div>
    <div class="word wide"><div class="pay">32bitの整数</div><div class="tag half">下位32bitはすべて0</div></div>
  </div>
  <div class="tag-row">
    <div class="tag-name">ポインタ</div>
    <div class="word wide"><div class="pay">アドレス</div><div class="tag">01</div></div>
  </div>
</div>

- 値は必ず1ワードに収まる
- 末尾が0ならSmiで、残りのビットが整数そのもの
- 末尾が01ならヒープへのポインタ

---

<AnyAnimation scene="register" />

---

# 1ワードに入らない数値

| 値           | Chrome 158 | Node.js 22 |
| ------------ | ---------- | ---------- |
| `1`          | Smi        | Smi        |
| `1.5`        | HeapNumber | HeapNumber |
| `1073741823` | Smi        | Smi        |
| `1073741824` | HeapNumber | Smi        |

- 小数とSmiに収まらない整数は、ヒープに置いてポインタで持つ
- ヒープに置いた数値がHeapNumber
- Chrome 158はポインタ圧縮ありで、Smiは31bit
- Node.js 22はポインタ圧縮なしで、Smiは32bit

---

<p class="lead-q">
ポインタの先が何なのか<br>どうやってわかる？
</p>

---

# Map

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

- ヒープのオブジェクトは先頭にMapへのポインタを持つ
- Mapの `instance_type` を読めば種類がわかる

---

<p class="lead-q">
じゃあundefinedやnullは<br>どこにある？
</p>

---

# undefinedもヒープにある

<div class="code-sm">

```sh
$ node --allow-natives-syntax -e '%DebugPrint(undefined); %DebugPrint(null); %DebugPrint(true)' | grep '^DebugPrint'
DebugPrint: 0x367c29800069: [Oddball] in ReadOnlySpace: #undefined
DebugPrint: 0x367c29800099: [Oddball] in ReadOnlySpace: #null
DebugPrint: 0x367c29800109: [Oddball] in ReadOnlySpace: #true
```

</div>

- undefined、null、true、falseはOddballというオブジェクト
- 読み取り専用の領域に1個ずつ置いてある
- 変数に入るのはそこへのポインタ

---

# Oddballはtypeofの答えを持っている

| Oddball     | type_of       |
| ----------- | ------------- |
| `undefined` | `"undefined"` |
| `null`      | `"object"`    |
| `true`      | `"boolean"`   |
| `false`     | `"boolean"`   |

- `type_of` というフィールドに文字列で入っている
- `typeof null` が `"object"` になるのは、ここに `"object"` が入っているから

---

<p class="lead-q">
最初に出てきたTypeOfは<br>中で何をしている？
</p>

---

# TypeOfの中身

<div class="code-sm">

```cpp
// src/codegen/code-stub-assembler.cc
GotoIf(TaggedIsSmi(value), &return_smi);

TNode<HeapObject> value_heap_object = CAST(value);
TNode<Map> map = LoadMap(value_heap_object);

GotoIf(IsHeapNumberMap(map), &return_number);

TNode<Uint16T> instance_type = LoadMapInstanceType(map);

GotoIf(InstanceTypeEqual(instance_type, ODDBALL_TYPE), &if_oddball);
```

</div>

- 最初に末尾のビットを見て、Smiなら `"number"`
- 次にMapを読んで、HeapNumberなら `"number"`
- `instance_type` がOddballなら `type_of` を返す

---

<AnyAnimation scene="typeof" />

---

<p class="lead-q">
毎回調べていたら<br>遅くない？
</p>

---

# `a + b` も毎回調べる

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

- 数値同士なら足し算、文字列同士なら連結
- どちらなのかは `a` と `b` を調べるまで決まらない

---

# V8は見た型を覚えている

```js
function add(a, b) {
  return a + b;
}
```

| 呼び出し        | `a + b` のフィードバック |
| --------------- | ------------------------ |
| `add(1, 2)`     | `SignedSmall`            |
| `add(1.5, 2)`   | `Number`                 |
| `add("a", "b")` | `Any`                    |

- `a + b` に来た値の種類を関数ごとに記録している
- 記録の名前もAny

---

<AnyAnimation scene="feedback" />

---

# 覚えた型で最適化する

<div class="spec">
  <div class="spec-name">フィードバック</div>
  <div class="spec-cell">SignedSmall</div>
  <div class="spec-arrow">→</div>
  <div class="spec-name">TurboFanが作るコード</div>
  <div class="spec-cell mark">Smiか確かめる</div>
  <div class="spec-arrow">→</div>
  <div class="spec-cell mark">整数の足し算</div>
</div>

- 整数しか来ていない `a + b` は、Smiが来る前提のコードになる
- TurboFanはV8の最適化コンパイラ

---

# 違う型が来たら

```sh
$ node --allow-natives-syntax --trace-deopt deopt.js | grep -o 'reason: [^)]*'
reason: not a Smi
```

- 整数で最適化した `add` に文字列を渡した
- 入口の確認で外れて、最適化したコードを捨てる
- 何でも受け取れる元のコードに戻る

---

<p class="lead-q">
どの値も1ワードに収めて<br>末尾のビットとMapで見分ける<br>だからV8は値をanyのように扱える
</p>

---

# 参考資料

<ul class="refs">
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/objects/tagged.h">src/objects/tagged.h</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/builtins/base.tq">src/builtins/base.tq</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/objects/heap-object.tq">src/objects/heap-object.tq</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/objects/map.h">src/objects/map.h</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/objects/oddball.tq">src/objects/oddball.tq</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/heap/setup-heap-internal.cc">src/heap/setup-heap-internal.cc</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/codegen/code-stub-assembler.cc">src/codegen/code-stub-assembler.cc</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/objects/objects.cc">src/objects/objects.cc</a></li>
  <li>V8: <a href="https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/globals.h">src/common/globals.h</a></li>
  <li>V8 Blog: <a href="https://v8.dev/blog/pointer-compression">Pointer Compression in V8</a></li>
</ul>

---

# ご清聴ありがとうございました
