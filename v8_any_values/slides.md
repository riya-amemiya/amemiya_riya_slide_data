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
    <p>V8 Contributor</p><p>Platform Engineer at Dinii Inc.</p><p>TSKaigi Staff</p>
    <p style="margin-top:24px;">TypeScriptが好きです<br>V8にパッチを送るのも好きです</p>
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

<p class="lede">
数値も文字列もオブジェクトもundefinedも入る<br>
TypeScriptで型を書くならany
</p>

---

# xのバイトコード

<p class="lede">Node.js 22で <code>--print-bytecode</code> を付けて実行</p>

<div class="bc-map">
  <div class="bc-head">JavaScript</div><div class="bc-head">バイトコード</div>
  <div>let x = 1;</div><div>LdaSmi [1]&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = "hi";</div><div>LdaConstant [0]&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = {};</div><div>CreateEmptyObjectLiteral&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = undefined;</div><div>LdaUndefined&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>return typeof x;</div><div>TypeOf&nbsp;&nbsp;Return</div>
</div>

<p class="lede"><code>Star0</code> は直前に作った値をレジスタr0に入れる命令</p>

---

<p class="lead-q">
レジスタr0は1個だけ<br>なぜどんな値でも入るのか
</p>

---

# Torqueのany

<p class="lede">
TorqueはV8の組み込み関数を書く専用言語<br>
flatの <code>this</code> も戻り値も <code>JSAny</code>
</p>

```ts
// src/builtins/array-flat.tq
transitioning javascript builtin ArrayPrototypeFlat(
    js-implicit context: NativeContext, receiver: JSAny)(...arguments): JSAny {
```

<p class="lede"><code>JSAny</code> はプリミティブとオブジェクトをまとめた型</p>

```ts
// src/builtins/base.tq
type JSPrimitive = Numeric | String | Symbol | Boolean | Null | Undefined;
type JSAny = JSPrimitive | JSReceiver;
```

---

# C++のany

```cpp
// src/objects/tagged.h
// Specialization for Object, where it's unknown whether this is a Smi or a
// HeapObject.
template <>
class V8_GSL_POINTER Tagged<Object> : public StrongTaggedBase {
```

<p class="lede">
<code>Tagged&lt;Object&gt;</code> はSmiかHeapObjectか分からない値を表す型<br>
Smiは小さな整数、HeapObjectはヒープ上のオブジェクト
</p>

---

<p class="lead-q">
SmiとHeapObjectを<br>1つの入れ物でどう見分けるのか
</p>

---

# 末尾のビット

<p class="lede">値はどれも、決まった大きさの1ワードに入る</p>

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

<p class="lede">末尾が0ならSmi、01ならHeapObjectへのポインタ</p>

---

<AnyAnimation scene="register" />

---

# HeapNumber

<p class="lede">
1ワードに入らない数値は、HeapNumberとしてヒープに置く<br>
V8のデバッグ用の関数 <code>%DebugPrint</code> で調べた結果
</p>

| 値           | Chrome 158 | Node.js 22 |
| ------------ | ---------- | ---------- |
| `1`          | Smi        | Smi        |
| `1.5`        | HeapNumber | HeapNumber |
| `1073741823` | Smi        | Smi        |
| `1073741824` | HeapNumber | Smi        |

<p class="lede">
31bitのSmiに入る整数は、2の30乗未満まで<br>
Chrome 158はポインタ圧縮あり、Node.js 22はなし
</p>

---

<p class="lead-q">
ポインタの先にあるのが<br>何なのかはどう分かるのか
</p>

---

# Map

<p class="lede">ヒープ上のオブジェクトは、どれも先頭にMapへのポインタを持つ</p>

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

<p class="lede">Mapの <code>instance_type</code> で種類が分かる</p>

---

# Oddball

<div class="code-sm">

```sh
$ node --allow-natives-syntax -e '%DebugPrint(undefined); %DebugPrint(null); %DebugPrint(true)' | grep '^DebugPrint'
DebugPrint: 0x367c29800069: [Oddball] in ReadOnlySpace: #undefined
DebugPrint: 0x367c29800099: [Oddball] in ReadOnlySpace: #null
DebugPrint: 0x367c29800109: [Oddball] in ReadOnlySpace: #true
```

</div>

<p class="lede">
undefined、null、true、falseは、Oddballというヒープ上のオブジェクト<br>
読み取り専用の領域に1個ずつある
</p>

---

# Oddballのtype_of

<p class="lede">Oddballはtypeofの結果を <code>type_of</code> に持つ</p>

| Oddball     | type_of       |
| ----------- | ------------- |
| `undefined` | `"undefined"` |
| `null`      | `"object"`    |
| `true`      | `"boolean"`   |
| `false`     | `"boolean"`   |

---

<p class="lead-q">
最初のTypeOf命令は<br>値の種類をどう調べているのか
</p>

---

# TypeOfの中身

<p class="lede">TypeOf命令はCodeStubAssemblerの <code>Typeof</code> を呼ぶ</p>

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

---

<AnyAnimation scene="typeof" />

---

# まとめ

- JSの値はどれも1ワードに入る
- 末尾のビットでSmiかポインタかが分かる
- ポインタの先のMapで種類が分かる
- undefinedもnullもヒープ上のOddball
- レジスタ1個にどんな値でも入れられる

<p class="lede">
TypeScriptのanyは型チェックをやめる型<br>
V8のanyは末尾のビットとMapで中身を調べられる値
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
  <li>V8 Blog: <a href="https://v8.dev/blog/pointer-compression">Pointer Compression in V8</a></li>
  <li>TypeScript Handbook: <a href="https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#any">Everyday Types — any</a></li>
</ul>

---

# ご清聴ありがとうございました
