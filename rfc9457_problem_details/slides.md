---
theme: seriph
background: white
title: "僕たちのエラーレスポンスは間違っている: RFC 9457で脱・オレオレJSON"
info: |
  HTTP APIを実装するとき、エラーレスポンスの構造をどのように決めていますか。独自のJSONフォーマットを定義していないでしょうか。
  こうした「オレオレJSON」は、クライアント側のエラー処理を複雑化させ、ドキュメントの形骸化や実装の属人化を招く原因になります。

  この問題に対する標準的な回答として登場したのが、RFC 9457（Problem Details for HTTP APIs）です。

  application/problem+json が定義する標準プロパティの役割と設計思想、カスタムフィールドによる安全な拡張手法、そしてフロントエンドとバックエンドの境界で運用する際のプラクティスを共有します。
  エラーレスポンスに迷う時間をゼロにし、API全体の品質を一段階引き上げるための具体的な指針をお届けします。
layout: center
defaults:
  layout: center
drawings:
  persist: false
transition: slide-left
mdc: true
seoMeta:
  ogImage: auto
  ogDescription: "HTTP APIを実装するとき、エラーレスポンスの構造をどのように決めていますか。独自のJSONフォーマットを定義していないでしょうか。"
events:
  - name: "フロントエンドカンファレンス東京 2026"
    url: https://tokyo.fec.or.jp/2026/
    date: 2026-12-05
tags:
  - API
css: unocss
highlighter: shiki
---

<style>
@import './style.css';
</style>

<div class="w-full">
  <h1 class="mega">
    僕たちの<span class="accent">エラーレスポンス</span>は<br>
    間違っている
  </h1>
  <p class="subtitle">RFC 9457で脱・オレオレJSON</p>
  <div class="byline">西 悠太 <span class="venue">/ 株式会社ダイニー</span></div>
</div>

<!--
今日はHTTP APIのエラーレスポンスの形について話します。
タイトルは強めですが、エラーの形を自分たちで決めなくて済む方法の話です。
-->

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

<!--
西悠太です。
ダイニーでPlatform Engineerをしています。
V8へのコントリビュートや、TSKaigiのスタッフもしています。
-->

---

<p class="lead-q">
エラーレスポンスの形<br>どうやって決めていますか？
</p>

<!--
最初に質問です。
みなさんのチームでは、エラーレスポンスの形をどうやって決めていますか。
エンドポイントを作った人がその場で決めている方は、手を挙げてみてください。
-->

---

# オレオレJSON

<div class="shapes">
  <div class="head">エンドポイント</div><div class="head">ステータス</div><div class="head">ボディ</div>
  <div class="path mono">GET /users/42</div><div class="status mono">404</div><div class="code mono">{ "error": "User not found" }</div>
  <div class="path mono">POST /orders</div><div class="status mono">400</div><div class="code mono">{ "message": "Out of stock", "code": 1001 }</div>
  <div class="path mono">POST /signup</div><div class="status mono">200</div><div class="code mono">{ "success": false,<br>&nbsp;&nbsp;"errors": [{ "field": "email", "msg": "Invalid" }] }</div>
</div>

- APIが独自に決めたエラーレスポンスの形

<!--
たとえば、この3つのエンドポイントを見てください。
ユーザーが見つからないときはerror、在庫切れのときはmessageとcodeです。
サインアップの入力ミスは、ステータスが200のまま、successをfalseにしてerrorsを返しています。
同じAPIなのに、エラーの形がばらばらです。
この発表では、こうしたAPIごとの独自の形をオレオレJSONと呼びます。
-->

---

# クライアントのエラー処理

```ts
const res = await fetch(url, init);
const body = await res.json();

if (!res.ok || body.success === false) {
  const message = body.error ?? body.message ?? body.errors?.[0]?.msg ?? "Something went wrong";
  showToast(message);
}
```

- クライアントはエンドポイントごとの形を全部知っていないといけない
- 形が1つ増えるたびに分岐も増える
- `1001` が何を表すかはドキュメントを読むまでわからない

<!--
これをクライアントから使うと、こうなります。
error、message、errorsの先頭のmsgを順番に探して、どれもなければ固定の文言を出しています。
エラーの形が1つ増えるたびに、この??の連鎖が伸びていきます。
しかも1001というコードの意味は、ドキュメントを開くまでわかりません。
-->

---

# ドキュメントの形骸化と実装の属人化

<div class="side-by-side">
  <div class="drift">
    <div class="head">ドキュメント</div><div></div><div class="head">実装</div>
    <div class="cell mono">{ "error": … }</div><div class="neq">≠</div><div class="cell mono mark">{ "message": … }</div>
  </div>
  <div class="owners">
    <div class="who">Aさん</div><div class="cell mono">{ "error": … }</div>
    <div class="who">Bさん</div><div class="cell mono">{ "message": …, "code": … }</div>
  </div>
</div>

- エラーの形をエンドポイントごとにドキュメントに書く
- 実装を変えてもドキュメントは古いまま
- エラーの形は、エンドポイントを書いた人が毎回決める

<!--
困るのはクライアントだけではありません。
エラーの形はエンドポイントごとにドキュメントに書くしかありません。
実装を変えたときに更新が漏れると、左の図のようにドキュメントと実装が食い違います。
右の図のように、形そのものも書いた人ごとに違ってきます。
-->

---

<p class="lead-q">
エラーの形に<br>標準はないの？
</p>

<!--
では、エラーの形に標準はないのでしょうか。
-->

---

# RFC 9457

<p class="lede">Problem Details for HTTP APIs</p>

<div class="era-strip">
  <div class="era"><div class="date">2016年3月</div><div class="name">RFC 7807</div></div>
  <div class="era-arrow">→</div>
  <div class="era mark"><div class="date">2023年7月</div><div class="name">RFC 9457</div></div>
</div>

<div class="unify">
  <div class="eps">
    <div class="ep mono">GET /users/42</div>
    <div class="ep mono">POST /orders</div>
    <div class="ep mono">POST /signup</div>
  </div>
  <div class="arrow">→</div>
  <div class="one mono">application/problem+json</div>
</div>

- エラーの詳細をプログラムが読める形でレスポンスに載せる
- APIごとにエラーの形を定義しなくて済むようにする
- JSONのメディアタイプは `application/problem+json`

<!--
あります。
RFC 9457、Problem Details for HTTP APIsです。
2016年のRFC 7807を置き換える形で、2023年7月に出ました。
エラーの詳細をプログラムが読める形でレスポンスに載せるための仕様で、JSONならapplication/problem+jsonというメディアタイプを使います。
どのエンドポイントも同じ形で返せるので、APIごとにエラーの形を決めなくて済みます。
-->

---

# レスポンスの例

```http
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json
Content-Language: en

{
  "type": "https://example.com/probs/out-of-credit",
  "title": "You do not have enough credit.",
  "detail": "Your current balance is 30, but that costs 50.",
  "instance": "/account/12345/msgs/abc",
  "balance": 30,
  "accounts": ["/account/12345", "/account/67890"]
}
```

- RFC 9457にある、残高不足で購入できなかったときの例

<!--
RFCに載っている例です。
残高不足で購入できなかったときのレスポンスで、ステータスは403、Content-Typeはapplication/problem+jsonです。
ボディにはtype、title、detail、instanceと、balance、accountsが入っています。
このあと、それぞれの項目を順に説明します。
-->

---

# ステータスコードとボディ

<div class="roles">
  <div class="head">書く場所</div><div class="head">読む側</div><div class="head">伝えること</div>
  <div class="part mono">HTTP/1.1 403 Forbidden</div><div class="text">プロキシ、キャッシュ<br>HTTPライブラリ</div><div class="text">拒否されたこと</div>
  <div class="part mark">ボディ</div><div class="text">このAPIのクライアント</div><div class="text">拒否された理由と残高</div>
</div>

- ステータスコードだけでは伝わらない詳細をボディに書く

<!--
その前に、ステータスコードとボディの役割を分けておきます。
403は、プロキシやキャッシュ、HTTPライブラリのように、このAPIを知らないソフトウェアにも伝わります。
ただ、伝わるのは拒否されたことだけです。
なぜ拒否されたのか、残高がいくらなのかは伝わりません。
その詳細を書くのがボディです。
-->

---

<p class="lead-q">
それぞれのプロパティは<br>何を表している？
</p>

<!--
では、ボディのプロパティはそれぞれ何を表しているのでしょうか。
-->

---

# 標準プロパティ

<div class="props">
  <div class="group two">問題の種類ごとに決まる</div>
  <div class="name mono">type</div><div class="text">問題の種類を識別するURI</div>
  <div class="name mono">title</div><div class="text">問題の種類の短い要約</div>
  <div class="group two">エラーが起きるたびに変わる</div>
  <div class="name mono">detail</div><div class="text">今回のエラーの説明</div>
  <div class="name mono">instance</div><div class="text">今回のエラーを識別するURI</div>
  <div class="group">HTTPと同じ値</div>
  <div class="name mono">status</div><div class="text">HTTPのステータスコード</div>
</div>

<!--
RFCが定義する標準のプロパティは5つです。
typeとtitleは、問題の種類ごとに決まります。
detailとinstanceは、エラーが起きるたびに変わります。
statusは、HTTPのステータスコードと同じ値です。
-->

---

# type

<div class="uris">
  <div class="cell mono">https://example.com/probs/out-of-credit</div><div class="arrow">→</div><div class="text">開くとドキュメント</div>
  <div class="cell mono">tag:example@example.org,2021-09-17:OutOfLuck</div><div class="arrow">→</div><div class="text">開けない</div>
  <div class="cell dashed">省略</div><div class="arrow">→</div><div class="text mono">about:blank</div>
</div>

- httpsのURIなら、開くと問題の種類ごとのドキュメントが見られる
- tag URIのような開けないURIも使える
- あとから開けるURIに変えると、typeが変わって別の種類になる
- typeを省略すると `about:blank` になる

<!--
typeは問題の種類を識別するURIで、クライアントはこの値で種類を見分けます。
httpsのURIにしておけば、開いたときにその種類のドキュメントが読めます。
tag URIのような開けないURIも使えます。
ただ、あとから開けるURIに変えるとtypeの値が変わるので、クライアントから見ると別の種類になってしまいます。
RFCが開けるURIを勧めているのはこのためです。
typeを書かなかったときはabout:blankとして扱います。
-->

---

# about:blank

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404
}
```

- ステータスコード以上の意味がない問題を表す
- titleはステータスコードの文言と同じにする

<!--
about:blankは、ステータスコード以上の意味がない問題を表します。
404をそのまま返したいときがこれにあたります。
titleには、Not Foundのようにステータスコードの文言を書きます。
-->

---

# titleとdetail

<div class="pair">
  <div class="name mono">title</div>
  <div class="value mono">"You do not have enough credit."<span class="note">種類ごとに同じ</span></div>
  <div class="name mono">detail</div>
  <div class="value mono">"Your current balance is 30, but that costs 50."<span class="note">エラーのたびに変わる</span></div>
</div>

- titleを変えてよいのはAccept-Languageに合わせた翻訳だけ
- detailには、クライアントが問題に対処するための説明を書く

<!--
titleは種類の短い要約なので、同じ種類なら毎回同じ文字列です。
変えてよいのは、Accept-Languageに合わせて翻訳するときだけです。
detailは今回のエラーの説明で、この例では残高が30で、必要な額が50だと書いています。
detailには、デバッグ用の情報ではなく、クライアントが問題に対処するための説明を書きます。
-->

---

# instance

<div class="occurrences">
  <div></div><div class="head mono">type</div><div class="head mono">instance</div>
  <div class="who">1回目</div><div class="cell mono">…/probs/out-of-credit</div><div class="cell mono mark">/account/12345/msgs/abc</div>
  <div class="who">2回目</div><div class="cell mono">…/probs/out-of-credit</div><div class="cell mono mark">/account/12345/msgs/xyz</div>
</div>

- 問い合わせを受けたとき、どのエラーの話かを特定できる
- 開けるURIなら、そのエラーの詳細を取得できる
- 開けないURIなら、サーバーだけが意味を知るIDとして使う

<!--
instanceは今回のエラーを識別するURIです。
同じ残高不足でも、1回目と2回目でinstanceは違います。
ユーザーから問い合わせを受けたときに、どのエラーの話なのかを特定できます。
開けるURIなら、そこからエラーの詳細を取得できます。
開けないURIなら、サーバーだけが意味を知るIDとして使います。
-->

---

# status

<div class="relay">
  <div></div><div class="node-name">サーバー</div><div></div><div class="node-name">中継、キャッシュ</div><div></div><div class="node-name">クライアント</div>
  <div class="row-name">ステータスコード</div><div class="cell mono">403</div><div class="arrow">→</div><div class="cell dashed">書き換わることがある</div><div class="arrow">→</div><div class="cell dashed">書き換え後の値</div>
  <div class="row-name">ボディ</div><div class="cell mono">"status": 403</div><div class="arrow">→</div><div class="cell mono">"status": 403</div><div class="arrow">→</div><div class="cell mono mark">"status": 403</div>
</div>

- サーバーが返すステータスコードと必ず同じ値にする
- 中継やキャッシュでステータスコードが変わっても元の値がわかる
- ボディだけを保存しても元の値がわかる

<!--
statusは、ステータスコードと同じ値をボディにも書くプロパティです。
サーバーが返すステータスコードと必ず同じ値にします。
同じ値を2か所に持つのは、途中のプロキシやキャッシュがステータスコードを書き換えることがあるからです。
そうなっても、ボディのstatusから元の値がわかります。
ボディだけをログに保存したときにも、元の値が残ります。
-->

---

<p class="lead-q">
残高や入金先のような情報は<br>どこに入れる？
</p>

<!--
ここまでが標準のプロパティです。
では、さっきの例にあった残高や入金先のような情報は、どこに入れればよいのでしょうか。
-->

---

# 拡張メンバー

```json {6,7}
{
  "type": "https://example.com/probs/out-of-credit",
  "title": "You do not have enough credit.",
  "detail": "Your current balance is 30, but that costs 50.",
  "instance": "/account/12345/msgs/abc",
  "balance": 30,
  "accounts": ["/account/12345", "/account/67890"]
}
```

- 標準の5つ以外に、問題の種類ごとに足すメンバー
- `balance` は残高、`accounts` は入金できる口座へのリンク
- クライアントはdetailを解析せずに値を受け取れる

<!--
拡張メンバーに入れます。
標準の5つ以外に、問題の種類ごとにメンバーを足せます。
この例ではbalanceが残高、accountsが入金できる口座へのリンクです。
クライアントはdetailの文章から数字を抜き出さなくても、balanceを数値のまま受け取れます。
RFCも、detailを解析して情報を取り出さないよう求めています。
-->

---

# 安全な拡張

<div class="cell-row">
  <div class="cell-row-name">レスポンス</div>
  <div class="cells">
    <div class="cell mono">type</div><div class="cell mono">title</div><div class="cell mono">detail</div><div class="cell mono">balance</div><div class="cell mono">accounts</div><div class="cell new">新しいメンバー</div>
  </div>
  <div class="cell-row-name">古いクライアント</div>
  <div class="cells">
    <div class="cell mark">読む</div><div class="cell mark">読む</div><div class="cell mark">読む</div><div class="cell mark">読む</div><div class="cell mark">読む</div><div class="cell">無視</div>
  </div>
</div>

- クライアントは知らない拡張メンバーを必ず無視する
- 名前は英字で始め、英数字と `_` で3文字以上にする

<!--
拡張メンバーを足しても、古いクライアントは壊れません。
RFCが、知らない拡張メンバーは無視することをクライアントに必須としているからです。
古いクライアントは、知っているメンバーだけを読みます。
名前は英字で始め、英数字とアンダースコアだけで3文字以上にするよう勧められています。
JSON以外の形式にも変換できるようにするためです。
-->

---

# 複数のエラー

<div class="code-pair code-sm">
<div class="head">リクエスト</div>
<div class="head">レスポンス 422</div>

```json
{
  "age": 42.3,
  "profile": {
    "color": "yellow"
  }
}
```

```json
{
  "type": "https://example.net/validation-error",
  "title": "Your request is not valid.",
  "errors": [
    {
      "detail": "must be a positive integer",
      "pointer": "#/age"
    },
    {
      "detail": "must be 'green', 'red' or 'blue'",
      "pointer": "#/profile/color"
    }
  ]
}
```

</div>

- 同じ種類の問題は `errors` のような拡張メンバーにまとめる
- `pointer` はリクエストの中の場所をJSON Pointerで指す
- 種類が違う問題が重なったら、いちばん重要、または緊急な1つだけ返す

<!--
同じ種類の問題が複数あるときも、拡張メンバーで表せます。
RFCの例では、errorsという配列に、エラーごとのdetailとpointerを入れています。
pointerはJSON Pointerで、リクエストのどこが間違っているかを指します。
ageが正の整数でないことと、colorが選べない色であることが、それぞれわかります。
一方、種類が違う問題が同時に起きたときは、まとめずに、いちばん重要か緊急な1つだけを返すよう勧められています。
-->

---

# 新しい問題の種類を作るとき

- 403や404のように、ステータスコードだけで伝わるなら作らない
- IANAのレジストリに合う種類があれば、それを使う
- typeのURI、title、ステータスコードを必ずドキュメントに書く
- typeのURIの先に、解決方法を説明するHTMLを置く

<!--
新しい問題の種類を作る前に、確かめることがあります。
まず、403や404のようにステータスコードだけで伝わる問題なら、種類を作る必要はありません。
次に、IANAのレジストリに合う種類があれば、それを使います。
それでも作るなら、typeのURI、title、ステータスコードをドキュメントに書きます。
typeのURIの先には、解決方法を説明するHTMLを置くよう勧められています。
-->

---

<p class="lead-q">
フロントエンドとバックエンドの境界で<br>どう運用する？
</p>

<!--
ここからは、フロントエンドとバックエンドの境界でどう運用するかの話です。
-->

---

# バックエンドの実装

```ts
type ProblemDetails = {
  type?: string;
  title?: string;
  status?: number;
  detail?: string;
  instance?: string;
  [extension: string]: unknown;
};

const problem = (body: ProblemDetails & { status: number }) =>
  new Response(JSON.stringify(body), {
    status: body.status,
    headers: { "Content-Type": "application/problem+json" },
  });
```

- ステータスコードと `status` を同じ値から作る

<!--
バックエンドでは、こうしたヘルパーを1つ用意しておきます。
レスポンスのステータスコードとボディのstatusを、同じbody.statusから作っています。
こうしておけば、2つの値がずれることはありません。
-->

---

# バックエンドで守ること

- スタックトレースのような実装の内部情報を返さない
- typeとinstanceは、できるだけ絶対URIで書く
- 既存のAPIはAcceptヘッダーを見て新旧の形を返し分ける

<div class="negotiate">
  <div class="cell mono">Accept: application/json</div><div class="arrow">→</div><div class="cell mono">{ "error": … }</div>
  <div class="cell mono">Accept: application/problem+json</div><div class="arrow">→</div><div class="cell mono mark">{ "type": …, "title": … }</div>
</div>

<!--
バックエンドで気をつけることは3つです。
1つめは、スタックトレースのような実装の内部情報を返さないことです。
RFCのセキュリティの節でも、攻撃の手がかりになるとして注意しています。
2つめは、typeとinstanceをできるだけ絶対URIにすることです。
相対URIは、どのURLへのレスポンスかによって指す先が変わってしまいます。
3つめは既存のAPIの移行です。
Acceptヘッダーでapplication/problem+jsonを求めたクライアントにだけ新しい形を返せば、古いクライアントを壊さずに切り替えられます。
-->

---

# フロントエンドで守ること

<div class="split">
<div>

- Content-Typeが `application/problem+json` か確かめてから読む
- typeで分岐し、titleやdetailの文字列では分岐しない
- 知らないtypeと `about:blank` はステータスコードで扱う
- typeのURIを自動で開きに行かない
- たとえば入力エラーは `errors` の `pointer` でフォームの項目に対応づける

</div>
<div class="form">
  <div class="field">
    <div class="label mono">#/age</div>
    <div class="input mono">42.3</div>
    <div class="error">must be a positive integer</div>
  </div>
  <div class="field">
    <div class="label mono">#/profile/color</div>
    <div class="input mono">yellow</div>
    <div class="error">must be 'green', 'red' or 'blue'</div>
  </div>
</div>
</div>

<!--
フロントエンドでは、まずContent-Typeがapplication/problem+jsonかを確かめてから読みます。
分岐にはtypeを使い、titleやdetailの文字列では分岐しません。
titleは翻訳されることがあり、detailは毎回変わるからです。
知らないtypeやabout:blankは、ステータスコードを見て扱います。
typeのURIは、デバッグ用のツールを使うとき以外、自動で開きに行かないよう勧められています。
入力エラーなら、右の図のようにpointerを使ってフォームの項目にエラーを出せます。
-->

---

# フロントエンドの実装

<div class="code-sm">

```ts
const res = await fetch("/purchase", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json, application/problem+json",
  },
  body: JSON.stringify({ item: 123456, quantity: 2 }),
});

if (res.headers.get("Content-Type")?.startsWith("application/problem+json")) {
  const problem: ProblemDetails = await res.json();
  switch (problem.type ?? "about:blank") {
    case "https://example.com/probs/out-of-credit":
      showTopUp(problem);
      break;
    default:
      showErrorFor(res.status);
  }
}
```

</div>

<!--
コードにすると、こうなります。
Acceptにapplication/problem+jsonを入れてリクエストし、Content-Typeを確かめてから読みます。
typeで分岐して、残高不足なら入金の画面を出し、それ以外はステータスコードで扱います。
最初に見た??の連鎖は、もう要りません。
-->

---

<p class="lead-q">
次に作るエラーレスポンスは<br>application/problem+jsonで返そう
</p>

<!--
エラーの形は、もう自分たちで決めなくて済みます。
次に作るエラーレスポンスから、application/problem+jsonで返してみてください。
-->

---

# 参考資料

<ul class="refs">
  <li>RFC 9457: <a href="https://www.rfc-editor.org/rfc/rfc9457">Problem Details for HTTP APIs</a></li>
  <li>RFC 7807: <a href="https://www.rfc-editor.org/rfc/rfc7807">Problem Details for HTTP APIs</a></li>
  <li>IANA: <a href="https://www.iana.org/assignments/http-problem-types">HTTP Problem Types</a></li>
  <li>RFC 9110: <a href="https://www.rfc-editor.org/rfc/rfc9110">HTTP Semantics</a></li>
  <li>RFC 6901: <a href="https://www.rfc-editor.org/rfc/rfc6901">JavaScript Object Notation (JSON) Pointer</a></li>
</ul>

<!--
今日の話の出典はこちらです。
-->

---

# ご清聴ありがとうございました

<!--
ご清聴ありがとうございました。
-->
