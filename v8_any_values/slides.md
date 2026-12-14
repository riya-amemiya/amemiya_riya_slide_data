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

<p class="lead-q">
V8はこの変数を<br>どうやって持っているんだろう？
</p>

---

# バイトコードを出してみる

<p class="lede">Node.js 26に <code>--print-bytecode</code> を付けて実行しました</p>

<div class="bc-map">
  <div class="bc-head">JavaScript</div><div class="bc-head">バイトコード</div>
  <div>let x = 1;</div><div>LdaSmi [1]&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = "hi";</div><div>LdaConstant [0&#58;"hi"]&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = {};</div><div>CreateEmptyObjectLiteral&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>x = undefined;</div><div>LdaUndefined&nbsp;&nbsp;<span class="bc-star">Star0</span></div>
  <div>return typeof x;</div><div>TypeOf FBV[0]&nbsp;&nbsp;Return</div>
</div>

<p class="lede">
<code>Star0</code> は、直前の値をレジスタ <code>r0</code> にしまう命令です<br>
<code>1</code> も <code>"hi"</code> も <code>{}</code> も <code>undefined</code> も、同じ <code>r0</code> に入っています
</p>

---

<p class="lead-q">
レジスタ1個に<br>なんで何でも入るの？
</p>

---

# V8のソースにもanyがいる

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

<p class="lede">
V8の組み込み関数は、Torqueという専用の言語で書かれています<br>
<code>flat</code> の <code>this</code> にあたる <code>receiver</code> も戻り値も、型は <code>JSAny</code> です
</p>

---

# C++側は `Tagged<Object>`

```cpp
// src/objects/tagged.h
// Specialization for Object, where it's unknown whether this is a Smi or a
// HeapObject.
template <>
class V8_GSL_POINTER Tagged<Object> : public StrongTaggedBase {
```

<p class="lede">
コメントに「SmiかHeapObjectかわからない」と書いてあります<br>
Smiは小さな整数、HeapObjectはヒープに置いたオブジェクトです
</p>

<p class="lede">V8のanyは、この2択でした</p>

---

# 2択は末尾のビットで見分ける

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

<p class="lede">
どの値も1ワードに収まります<br>
末尾が0ならSmi、01ならヒープへのポインタです
</p>

---

<AnyAnimation scene="register" />

---

# 1.5はどこに入る？

| 値           | Chrome 158 | Node.js 26 |
| ------------ | ---------- | ---------- |
| `1`          | Smi        | Smi        |
| `1.5`        | HeapNumber | HeapNumber |
| `1073741823` | Smi        | Smi        |
| `1073741824` | HeapNumber | Smi        |

<p class="lede">
小数と、Smiに収まらない整数は、ヒープに置いてポインタで持ちます<br>
これがHeapNumberです
</p>

- Chrome 158はポインタ圧縮ありで、Smiは31bit
- Node.js 26はポインタ圧縮なしで、Smiは32bit

---

# ポインタの先は何？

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

---

<p class="lead-q">
じゃあundefinedやnullは<br>どこにある？
</p>

---

# undefinedもヒープにある

<div class="code-sm">

```sh
$ node --allow-natives-syntax -e '%DebugPrint(undefined); %DebugPrint(null); %DebugPrint(true)' | grep '^DebugPrint'
DebugPrint: 0x1386f3f80011: [Oddball] in ReadOnlySpace: #undefined
DebugPrint: 0x1386f3f80041: [Oddball] in ReadOnlySpace: #null
DebugPrint: 0x1386f3f800b1: [Oddball] in ReadOnlySpace: #true
```

</div>

<p class="lede">
<code>undefined</code>、<code>null</code>、<code>true</code>、<code>false</code> は、Oddballというオブジェクトです<br>
読み取り専用の領域に1個ずつ置いてあって、変数に入るのはそこへのポインタです
</p>

---

# typeofの答えはOddballが持っている

| Oddball     | type_of       |
| ----------- | ------------- |
| `undefined` | `"undefined"` |
| `null`      | `"object"`    |
| `true`      | `"boolean"`   |
| `false`     | `"boolean"`   |

<p class="lede">
Oddballは、<code>typeof</code> の答えを <code>type_of</code> というフィールドに持っています<br>
V8の <code>typeof null</code> は、ここの <code>"object"</code> をそのまま返しています
</p>

---

# 最初に出てきたTypeOf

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

<p class="lede">
バイトコードの最後にあった <code>TypeOf</code> の中身です<br>
末尾のビット、Map、<code>instance_type</code> の順に調べています
</p>

---

<AnyAnimation scene="typeof" />

---

<p class="lead-q">
毎回調べていたら<br>遅くない？
</p>

---

# 足し算でも調べている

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
<code>a + b</code> は、数値同士なら足し算、文字列同士なら連結です<br>
どちらなのかは、調べるまで決まりません
</p>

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

<p class="lede">
V8は、この <code>a + b</code> に来た値の種類を記録しています<br>
同じ <code>add</code> を上から順に呼ぶと、数値のあとに文字列が来たところで <code>Any</code> になります
</p>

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

<p class="lede">
整数しか来ていない <code>a + b</code> は、最適化コンパイラのTurboFanが<br>
Smiが来る前提のコードにします
</p>

---

# そこに文字列を渡すと

```sh
$ node --allow-natives-syntax --trace-deopt deopt.js | grep -o 'reason: [^)]*'
reason: not a Smi
```

<p class="lede">
「Smiじゃない」という理由で、最適化したコードを捨てます<br>
何でも受け取れる元のコードに戻ります
</p>

---

<p class="lead-q">
V8は値を1ワードのanyとして持って<br>使うたびに中身を調べています
</p>

<p class="lede">調べる回数を減らすために、見た型を覚えています</p>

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
