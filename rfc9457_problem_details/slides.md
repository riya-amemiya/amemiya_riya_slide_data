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

<div class="rfc-dump">

```text
Proposed StandardObsoletes:7807More info:Errata exist | Datatracker| IPR | Info page
Stream:Internet Engineering Task Force (IETF)RFC:9457Obsoletes:7807Category:Standards TrackPublished:July 2023ISSN:2070-1721Authors:
M. Nottingham

E. Wilde

S. Dalal
RFC 9457
Problem Details for HTTP APIs
Abstract
This document defines a "problem detail" to carry machine-readable details of errors in HTTP response content to avoid the need to define new error response formats for HTTP APIs.

This document obsoletes RFC 7807.

Status of This Memo
This is an Internet Standards Track document.

This document is a product of the Internet Engineering Task Force (IETF). It represents the consensus of the IETF community. It has received public review and has been approved for publication by the Internet Engineering Steering Group (IESG). Further information on Internet Standards is available in Section 2 of RFC 7841.

Information about the current status of this document, any errata, and how to provide feedback on it may be obtained at https://www.rfc-editor.org/info/rfc9457.

Copyright Notice
Copyright (c) 2023 IETF Trust and the persons identified as the document authors. All rights reserved.

This document is subject to BCP 78 and the IETF Trust's Legal Provisions Relating to IETF Documents (https://trustee.ietf.org/license-info) in effect on the date of publication of this document. Please review these documents carefully, as they describe your rights and restrictions with respect to this document. Code Components extracted from this document must include Revised BSD License text as described in Section 4.e of the Trust Legal Provisions and are provided without warranty as described in the Revised BSD License.

▲
Table of Contents
```

</div>

---

<div class="rfc-dump">

```text
1. Introduction
HTTP status codes (Section 15 of [HTTP]) cannot always convey enough information about errors to be helpful. While humans using web browsers can often understand an HTML [HTML5] response content, non-human consumers of HTTP APIs have difficulty doing so.

To address that shortcoming, this specification defines simple JSON [JSON] and XML [XML] document formats to describe the specifics of a problem encountered -- "problem details".

For example, consider a response indicating that the client's account doesn't have enough credit. The API's designer might decide to use the 403 Forbidden status code to inform generic HTTP software (such as client libraries, caches, and proxies) of the response's general semantics. API-specific problem details (such as why the server refused the request and the applicable account balance) can be carried in the response content so that the client can act upon them appropriately (for example, triggering a transfer of more credit into the account).

This specification identifies the specific "problem type" (e.g., "out of credit") with a URI [URI]. HTTP APIs can use URIs under their control to identify problems specific to them or can reuse existing ones to facilitate interoperability and leverage common semantics (see Section 4.2).

Problem details can contain other information, such as a URI identifying the problem's specific occurrence (effectively giving an identifier to the concept "The time Joe didn't have enough credit last Thursday"), which can be useful for support or forensic purposes.

The data model for problem details is a JSON [JSON] object; when serialized as a JSON document, it uses the "application/problem+json" media type. Appendix B defines an equivalent XML format, which uses the "application/problem+xml" media type.

When they are conveyed in an HTTP response, the contents of problem details can be negotiated using proactive negotiation; see Section 12.1 of [HTTP]. In particular, the language used for human-readable strings (such as those in title and description) can be negotiated using the Accept-Language request header field (Section 12.5.4 of [HTTP]), although that negotiation may still result in a non-preferred, default representation being returned.

Problem details can be used with any HTTP status code, but they most naturally fit the semantics of 4xx and 5xx responses. Note that problem details are (naturally) not the only way to convey the details of a problem in HTTP. If the response is still a representation of a resource, for example, it's often preferable to describe the relevant details in that application's format. Likewise, defined HTTP status codes cover many situations with no need to convey extra detail.

This specification's aim is to define common error formats for applications that need one so that they aren't required to define their own or, worse, tempted to redefine the semantics of existing HTTP status codes. Even if an application chooses not to use it to convey errors, reviewing its design can help guide the design decisions faced when conveying errors in an existing format.

See Appendix D for a list of changes from [RFC7807].

2. Requirements Language
The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all capitals, as shown here.
```

</div>

---

<div class="rfc-dump">

```text
3. The Problem Details JSON Object
The canonical model for problem details is a JSON [JSON] object. When serialized in a JSON document, that format is identified with the "application/problem+json" media type.

For example:

POST /purchase HTTP/1.1
Host: store.example.com
Content-Type: application/json
Accept: application/json, application/problem+json

{
  "item": 123456,
  "quantity": 2
}
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json
Content-Language: en

{
 "type": "https://example.com/probs/out-of-credit",
 "title": "You do not have enough credit.",
 "detail": "Your current balance is 30, but that costs 50.",
 "instance": "/account/12345/msgs/abc",
 "balance": 30,
 "accounts": ["/account/12345",
              "/account/67890"]
}
Here, the out-of-credit problem (identified by its type) indicates the reason for the 403 in "title", identifies the specific problem occurrence with "instance", gives occurrence-specific details in "detail", and adds two extensions: "balance" conveys the account's balance, and "accounts" lists links where the account can be topped up.

When designed to accommodate it, problem-specific extensions can convey more than one instance of the same problem type. For example:
```

</div>

---

<div class="rfc-dump">

```text
POST /details HTTP/1.1
Host: account.example.com
Accept: application/json

{
  "age": 42.3,
  "profile": {
    "color": "yellow"
  }
}
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
Content-Language: en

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
The fictional problem type here defines the "errors" extension, an array that describes the details of each validation error. Each member is an object containing "detail" to describe the issue and "pointer" to locate the problem within the request's content using a JSON Pointer [JSON-POINTER].

When an API encounters multiple problems that do not share the same type, it is RECOMMENDED that the most relevant or urgent problem be represented in the response. While it is possible to create generic "batch" problem types that convey multiple, disparate types, they do not map well into HTTP semantics.

Note also that the API has responded with the "application/problem+json" type, even though the client did not list it in Accept, as is allowed by HTTP (see Section 12.5.1 of [HTTP]).
```

</div>

---

<div class="rfc-dump">

```text
3.1. Members of a Problem Details Object
Problem detail objects can have the following members. If a member's value type does not match the specified type, the member MUST be ignored -- i.e., processing will continue as if the member had not been present.

3.1.1. "type"
The "type" member is a JSON string containing a URI reference [URI] that identifies the problem type. Consumers MUST use the "type" URI (after resolution, if necessary) as the problem type's primary identifier.

When this member is not present, its value is assumed to be "about:blank".

If the type URI is a locator (e.g., those with an "http" or "https" scheme), dereferencing it SHOULD provide human-readable documentation for the problem type (e.g., using HTML [HTML5]). However, consumers SHOULD NOT automatically dereference the type URI, unless they do so when providing information to developers (e.g., when a debugging tool is in use).

When "type" contains a relative URI, it is resolved relative to the document's base URI, as per [URI], Section 5. However, using relative URIs can cause confusion, and they might not be handled correctly by all implementations.

For example, if the two resources "https://api.example.org/foo/bar/123" and "https://api.example.org/widget/456" both respond with a "type" equal to the relative URI reference "example-problem", when resolved they will identify different resources ("https://api.example.org/foo/bar/example-problem" and "https://api.example.org/widget/example-problem", respectively). As a result, it is RECOMMENDED that absolute URIs be used in "type" when possible and that when relative URIs are used, they include the full path (e.g., "/types/123").

The type URI is allowed to be a non-resolvable URI. For example, the tag URI scheme [TAG] can be used to uniquely identify problem types:

tag:example@example.org,2021-09-17:OutOfLuck
However, resolvable type URIs are encouraged by this specification because it might become desirable to resolve the URI in the future. For example, if an API designer used the URI above and later adopted a tool that resolves type URIs to discover information about the error, taking advantage of that capability would require switching to a resolvable URI, creating a new identity for the problem type and thus introducing a breaking change.
```

</div>

---

<div class="rfc-dump">

```text
3.1.2. "status"
The "status" member is a JSON number indicating the HTTP status code ([HTTP], Section 15) generated by the origin server for this occurrence of the problem.

The "status" member, if present, is only advisory; it conveys the HTTP status code used for the convenience of the consumer. Generators MUST use the same status code in the actual HTTP response, to assure that generic HTTP software that does not understand this format still behaves correctly. See Section 5 for further caveats regarding its use.

Consumers can use the status member to determine what the original status code used by the generator was when it has been changed (e.g., by an intermediary or cache) and when a message's content is persisted without HTTP information. Generic HTTP software will still use the HTTP status code.

3.1.3. "title"
The "title" member is a JSON string containing a short, human-readable summary of the problem type.

It SHOULD NOT change from occurrence to occurrence of the problem, except for localization (e.g., using proactive content negotiation; see [HTTP], Section 12.1).

The "title" string is advisory and is included only for users who are unaware of and cannot discover the semantics of the type URI (e.g., during offline log analysis).

3.1.4. "detail"
The "detail" member is a JSON string containing a human-readable explanation specific to this occurrence of the problem.

The "detail" string, if present, ought to focus on helping the client correct the problem, rather than giving debugging information.

Consumers SHOULD NOT parse the "detail" member for information; extensions are more suitable and less error-prone ways to obtain such information.

3.1.5. "instance"
The "instance" member is a JSON string containing a URI reference that identifies the specific occurrence of the problem.

When the "instance" URI is dereferenceable, the problem details object can be fetched from it. It might also return information about the problem occurrence in other formats through use of proactive content negotiation (see [HTTP], Section 12.5.1).

When the "instance" URI is not dereferenceable, it serves as a unique identifier for the problem occurrence that may be of significance to the server but is opaque to the client.

When "instance" contains a relative URI, it is resolved relative to the document's base URI, as per [URI], Section 5. However, using relative URIs can cause confusion, and they might not be handled correctly by all implementations.

For example, if the two resources "https://api.example.org/foo/bar/123" and "https://api.example.org/widget/456" both respond with an "instance" equal to the relative URI reference "example-instance", when resolved they will identify different resources ("https://api.example.org/foo/bar/example-instance" and "https://api.example.org/widget/example-instance", respectively). As a result, it is RECOMMENDED that absolute URIs be used in "instance" when possible, and that when relative URIs are used, they include the full path (e.g., "/instances/123").
```

</div>

---

<div class="rfc-dump">

```text
3.2. Extension Members
Problem type definitions MAY extend the problem details object with additional members that are specific to that problem type.

For example, our out-of-credit problem above defines two such extensions -- "balance" and "accounts" to convey additional, problem-specific information.

Similarly, the "validation error" example defines an "errors" extension that contains a list of individual error occurrences found, with details and a pointer to the location of each.

Clients consuming problem details MUST ignore any such extensions that they don't recognize; this allows problem types to evolve and include additional information in the future.

When creating extensions, problem type authors should choose their names carefully. To be used in the XML format (see Appendix B), they will need to conform to the Name rule in Section 2.3 of [XML].

4. Defining New Problem Types
When an HTTP API needs to define a response that indicates an error condition, it might be appropriate to do so by defining a new problem type.

Before doing so, it's important to understand what they are good for and what is better left to other mechanisms.

Problem details are not a debugging tool for the underlying implementation; rather, they are a way to expose greater detail about the HTTP interface itself. Designers of new problem types need to carefully take into account the Security Considerations (Section 5), in particular, the risk of exposing attack vectors by exposing implementation internals through error messages.

Likewise, truly generic problems -- i.e., conditions that might apply to any resource on the Web -- are usually better expressed as plain status codes. For example, a "write access disallowed" problem is probably unnecessary, since a 403 Forbidden status code in response to a PUT request is self-explanatory.

Finally, an application might have a more appropriate way to carry an error in a format that it already defines. Problem details are intended to avoid the necessity of establishing new "fault" or "error" document formats, not to replace existing domain-specific formats.

That said, it is possible to add support for problem details to existing HTTP APIs using HTTP content negotiation (e.g., using the Accept request header to indicate a preference for this format; see [HTTP], Section 12.5.1).

New problem type definitions MUST document:

a type URI (typically, with the "http" or "https" scheme)
a title that appropriately describes it (think short)
the HTTP status code for it to be used with
Problem type definitions MAY specify the use of the Retry-After response header ([HTTP], Section 10.2.3) in appropriate circumstances.

A problem type URI SHOULD resolve to HTML [HTML5] documentation that explains how to resolve the problem.

A problem type definition MAY specify additional members on the problem details object. For example, an extension might use typed links [WEB-LINKING] to another resource that machines can use to resolve the problem.

If such additional members are defined, their names SHOULD start with a letter (ALPHA, as per [ABNF], Appendix B.1) and SHOULD comprise characters from ALPHA, DIGIT ([ABNF], Appendix B.1), and "_" (so that it can be serialized in formats other than JSON), and they SHOULD be three characters or longer.
```

</div>

---

<div class="rfc-dump">

```text
4.1. Example
For example, if you are publishing an HTTP API to your online shopping cart, you might need to indicate that the user is out of credit (our example from above) and therefore cannot make the purchase.

If you already have an application-specific format that can accommodate this information, it's probably best to do that. However, if you don't, you might use one of the problem detail formats -- JSON if your API is JSON-based or XML if it uses that format.

To do so, you might look in the registry (Section 4.2) for an already-defined type URI that suits your purposes. If one is available, you can reuse that URI.

If one isn't available, you could mint and document a new type URI (which ought to be under your control and stable over time), an appropriate title and the HTTP status code that it will be used with, along with what it means and how it should be handled.

4.2. Registered Problem Types
This specification defines the "HTTP Problem Types" registry for common, widely used problem type URIs, to promote reuse.

The policy for this registry is Specification Required, per [RFC8126], Section 4.6.

When evaluating requests, the designated expert(s) should consider community feedback, how well-defined the problem type is, and this specification's requirements. Vendor-specific, application-specific, and deployment-specific values are unable to be registered. Specification documents should be published in a stable, freely available manner (ideally located with a URL) but need not be standards.

Registrations MAY use the prefix "https://iana.org/assignments/http-problem-types#" for the type URI. Note that those URIs may not be able to be resolved.

The following template should be used for registration requests:

Type URI:
[a URI for the problem type]
Title:
[a short description of the problem type]
Recommended HTTP status code:
[what status code is most appropriate to use with the type]
Reference:
[to a specification defining the type]
See the registry at <https://iana.org/assignments/http-problem-types> for details on where to send registration requests.
```

</div>

---

<div class="rfc-dump">

```text
4.2.1. about:blank
This specification registers one Problem Type, "about:blank", as follows.

Type URI:
about:blank
Title:
See HTTP Status Code
Recommended HTTP status code:
N/A
Reference:
RFC 9457
The "about:blank" URI [ABOUT], when used as a problem type, indicates that the problem has no additional semantics beyond that of the HTTP status code.

When "about:blank" is used, the title SHOULD be the same as the recommended HTTP status phrase for that code (e.g., "Not Found" for 404, and so on), although it MAY be localized to suit client preferences (expressed with the Accept-Language request header).

Please note that according to how the "type" member is defined (Section 3.1), the "about:blank" URI is the default value for that member. Consequently, any problem details object not carrying an explicit "type" member implicitly uses this URI.

5. Security Considerations
When defining a new problem type, the information included must be carefully vetted. Likewise, when actually generating a problem -- however it is serialized -- the details given must also be scrutinized.

Risks include leaking information that can be exploited to compromise the system, access to the system, or the privacy of users of the system.

Generators providing links to occurrence information are encouraged to avoid making implementation details such as a stack dump available through the HTTP interface, since this can expose sensitive details of the server implementation, its data, and so on.

The "status" member duplicates the information available in the HTTP status code itself, bringing the possibility of disagreement between the two. Their relative precedence is not clear, since a disagreement might indicate that (for example) an intermediary has changed the HTTP status code in transit (e.g., by a proxy or cache). Generic HTTP software (such as proxies, load balancers, firewalls, and virus scanners) are unlikely to know of or respect the status code conveyed in this member.

6. IANA Considerations
In the "application" registry under the "Media Types" registry, IANA has updated the "application/problem+json" and "application/problem+xml" registrations to refer to this document.

IANA has created the "HTTP Problem Types" registry as specified in Section 4.2 and populated it with "about:blank" as per Section 4.2.1.
```

</div>

---

<div class="rfc-dump">

```text
7. References
7.1. Normative References
[ABNF]
Crocker, D., Ed. and P. Overell, "Augmented BNF for Syntax Specifications: ABNF", STD 68, RFC 5234, DOI 10.17487/RFC5234, January 2008, <https://www.rfc-editor.org/info/rfc5234>.
[HTTP]
Fielding, R., Ed., Nottingham, M., Ed., and J. Reschke, Ed., "HTTP Semantics", STD 97, RFC 9110, DOI 10.17487/RFC9110, June 2022, <https://www.rfc-editor.org/info/rfc9110>.
[JSON]
Bray, T., Ed., "The JavaScript Object Notation (JSON) Data Interchange Format", STD 90, RFC 8259, DOI 10.17487/RFC8259, December 2017, <https://www.rfc-editor.org/info/rfc8259>.
[RFC2119]
Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels", BCP 14, RFC 2119, DOI 10.17487/RFC2119, March 1997, <https://www.rfc-editor.org/info/rfc2119>.
[RFC8126]
Cotton, M., Leiba, B., and T. Narten, "Guidelines for Writing an IANA Considerations Section in RFCs", BCP 26, RFC 8126, DOI 10.17487/RFC8126, June 2017, <https://www.rfc-editor.org/info/rfc8126>.
[RFC8174]
Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words", BCP 14, RFC 8174, DOI 10.17487/RFC8174, May 2017, <https://www.rfc-editor.org/info/rfc8174>.
[URI]
Berners-Lee, T., Fielding, R., and L. Masinter, "Uniform Resource Identifier (URI): Generic Syntax", STD 66, RFC 3986, DOI 10.17487/RFC3986, January 2005, <https://www.rfc-editor.org/info/rfc3986>.
[XML]
Bray, T., Paoli, J., Sperberg-McQueen, C. M., Maler, E., and F. Yergeau, "Extensible Markup Language (XML) 1.0 (Fifth Edition)", W3C Recommendation REC-xml-20081126, November 2008, <https://www.w3.org/TR/2008/REC-xml-20081126/>.
7.2. Informative References
[ABOUT]
Moonesamy, S., Ed., "The "about" URI Scheme", RFC 6694, DOI 10.17487/RFC6694, August 2012, <https://www.rfc-editor.org/info/rfc6694>.
[HTML5]
WHATWG, "HTML: Living Standard", <https://html.spec.whatwg.org>.
[ISO-19757-2]
ISO, "Information technology -- Document Schema Definition Language (DSDL) -- Part 2: Regular-grammar-based validation -- RELAX NG", ISO/IEC 19757-2:2008, December 2008, <https://www.iso.org/standard/52348.html>.
[JSON-POINTER]
Bryan, P., Ed., Zyp, K., and M. Nottingham, Ed., "JavaScript Object Notation (JSON) Pointer", RFC 6901, DOI 10.17487/RFC6901, April 2013, <https://www.rfc-editor.org/info/rfc6901>.
[JSON-SCHEMA]
Wright, A., Ed., Andrews, H., Ed., Hutton, B., Ed., and G. Dennis, "JSON Schema: A Media Type for Describing JSON Documents", Work in Progress, Internet-Draft, draft-bhutton-json-schema-01, 10 June 2022, <https://datatracker.ietf.org/doc/html/draft-bhutton-json-schema-01>.
[RDFA]
Adida, B., Birbeck, M., McCarron, S., and I. Herman, "RDFa Core 1.1 - Third Edition", W3C Recommendation, March 2015, <https://www.w3.org/TR/2015/REC-rdfa-core-20150317/>.
[RFC7807]
Nottingham, M. and E. Wilde, "Problem Details for HTTP APIs", RFC 7807, DOI 10.17487/RFC7807, March 2016, <https://www.rfc-editor.org/info/rfc7807>.
[TAG]
Kindberg, T. and S. Hawke, "The 'tag' URI Scheme", RFC 4151, DOI 10.17487/RFC4151, October 2005, <https://www.rfc-editor.org/info/rfc4151>.
[WEB-LINKING]
Nottingham, M., "Web Linking", RFC 8288, DOI 10.17487/RFC8288, October 2017, <https://www.rfc-editor.org/info/rfc8288>.
[XSLT]
Clark, J., Pieters, S., and H. Thompson, "Associating Style Sheets with XML documents 1.0 (Second Edition)", W3C Recommendation, October 2010, <https://www.w3.org/TR/2010/REC-xml-stylesheet-20101028/>.
```

</div>

---

<div class="rfc-dump">

```text
Appendix A. JSON Schema for HTTP Problems
This section presents a non-normative JSON Schema [JSON-SCHEMA] for HTTP problem details. If there is any disagreement between it and the text of the specification, the latter prevails.

# NOTE: '\' line wrapping per RFC 8792
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "An RFC 7807 problem object",
  "type": "object",
  "properties": {
    "type": {
      "type": "string",
      "format": "uri-reference",
      "description": "A URI reference that identifies the \
problem type."
    },
    "title": {
      "type": "string",
      "description": "A short, human-readable summary of the \
problem type."
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status code \
generated by the origin server for this occurrence of the problem.",
      "minimum": 100,
      "maximum": 599
    },
    "detail": {
      "type": "string",
      "description": "A human-readable explanation specific to \
this occurrence of the problem."
    },
    "instance": {
      "type": "string",
      "format": "uri-reference",
      "description": "A URI reference that identifies the \
specific occurrence of the problem. It may or may not yield \
further information if dereferenced."
    }
  }
}
```

</div>

---

<div class="rfc-dump">

```text
Appendix B. HTTP Problems and XML
HTTP-based APIs that use XML [XML] can express problem details using the format defined in this appendix.

The RELAX NG schema [ISO-19757-2] for the XML format is:

   default namespace ns = "urn:ietf:rfc:7807"

   start = problem

   problem =
     element problem {
       (  element  type            { xsd:anyURI }?
        & element  title           { xsd:string }?
        & element  detail          { xsd:string }?
        & element  status          { xsd:positiveInteger }?
        & element  instance        { xsd:anyURI }? ),
       anyNsElement
     }

   anyNsElement =
     (  element    ns:*  { anyNsElement | text }
      | attribute  *     { text })*
Note that this schema is only intended as documentation and not as a normative schema that captures all constraints of the XML format. It is possible to use other XML schema languages to define a similar set of constraints (depending on the features of the chosen schema language).

The media type for this format is "application/problem+xml".

Extension arrays and objects are serialized into the XML format by considering an element containing a child or children to represent an object, except for elements containing only one or more child elements named "i", which are considered arrays. For example, the example above appears in XML as follows:
```

</div>

---

<div class="rfc-dump">

```text
HTTP/1.1 403 Forbidden
Content-Type: application/problem+xml
Content-Language: en

<?xml version="1.0" encoding="UTF-8"?>
<problem xmlns="urn:ietf:rfc:7807">
  <type>https://example.com/probs/out-of-credit</type>
  <title>You do not have enough credit.</title>
  <detail>Your current balance is 30, but that costs 50.</detail>
  <instance>https://example.net/account/12345/msgs/abc</instance>
  <balance>30</balance>
  <accounts>
    <i>https://example.net/account/12345</i>
    <i>https://example.net/account/67890</i>
  </accounts>
</problem>
This format uses an XML namespace, primarily to allow embedding it into other XML-based formats; it does not imply that it can or should be extended with elements or attributes in other namespaces. The RELAX NG schema explicitly only allows elements from the one namespace used in the XML format. Any extension arrays and objects MUST be serialized into XML markup using only that namespace.

When using the XML format, it is possible to embed an XML processing instruction in the XML that instructs clients to transform the XML, using the referenced XSL Transformations (XSLT) code [XSLT]. If this code is transforming the XML into (X)HTML, then it is possible to serve the XML format, and yet have clients capable of performing the transformation display human-friendly (X)HTML that is rendered and displayed at the client. Note that when using this method, it is advisable to use XSLT 1.0 in order to maximize the number of clients capable of executing the XSLT code.
```

</div>

---

<div class="rfc-dump">

```text
Appendix C. Using Problem Details with Other Formats
In some situations, it can be advantageous to embed problem details in formats other than those described here. For example, an API that uses HTML [HTML5] might want to also use HTML for expressing its problem details.

Problem details can be embedded in other formats either by encapsulating one of the existing serializations (JSON or XML) into that format or by translating the model of a problem detail (as specified in Section 3) into the format's conventions.

For example, in HTML, a problem could be embedded by encapsulating JSON in a script tag:

<script type="application/problem+json">
  {
   "type": "https://example.com/probs/out-of-credit",
   "title": "You do not have enough credit.",
   "detail": "Your current balance is 30, but that costs 50.",
   "instance": "/account/12345/msgs/abc",
   "balance": 30,
   "accounts": ["/account/12345",
                "/account/67890"]
  }
</script>
or by defining a mapping into a Resource Description Framework in Attributes (RDFa) [RDFA].

This specification does not make specific recommendations regarding embedding problem details in other formats; the appropriate way to embed them depends both upon the format in use and application of that format.

Appendix D. Changes from RFC 7807
This revision has made the following changes:

Section 4.2 introduces a registry of common problem type URIs
Section 3 clarifies how multiple problems should be treated
Section 3.1.1 provides guidance for using type URIs that cannot be dereferenced
Acknowledgements
The authors would like to thank Jan Algermissen, Subbu Allamaraju, Mike Amundsen, Roy Fielding, Eran Hammer, Sam Johnston, Mike McCall, Julian Reschke, and James Snell for their comments and suggestions.

Authors' Addresses
Mark Nottingham
Prahran
Australia
Email: mnot@mnot.net
URI: https://www.mnot.net/
Erik Wilde
Email: erik.wilde@dret.net
URI: http://dret.net/netdret/
Sanjay Dalal
United States of America
```

</div>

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
  <div class="cell dashed">省略</div><div class="arrow">→</div><div class="text mono">about:blank</div>
</div>

- httpsのURIなら、開くと問題の種類ごとのドキュメントが見られる
- typeを省略すると `about:blank` になる

<!--
typeは問題の種類を識別するURIで、クライアントはこの値で種類を見分けます。
httpsのURIにしておけば、開いたときにその種類のドキュメントが読めます。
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
  <div></div><div class="head">type<br>問題の種類</div><div class="head">instance<br>起きた1回</div>
  <div class="who">Aさん</div><div class="cell mono">…/probs/out-of-credit</div><div class="cell mono mark">/account/12345/msgs/abc</div>
  <div class="who">Bさん</div><div class="cell mono">…/probs/out-of-credit</div><div class="cell mono mark">/account/67890/msgs/xyz</div>
</div>

- typeは同じ残高不足でも、instanceは起きるたびに違う

<!--
typeが問題の種類を表すのに対して、instanceは、その問題が起きた1回を表すURIです。
AさんとBさんが同じ残高不足になったとき、typeは同じですが、instanceはそれぞれ違います。
ユーザーから問い合わせを受けたら、画面に出ていたinstanceを聞けば、どの1回のエラーの話かがわかります。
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

<!--
statusは、ステータスコードと同じ値をボディにも書くプロパティです。
サーバーが返すステータスコードと必ず同じ値にします。
同じ値を2か所に持つのは、途中のプロキシやキャッシュがステータスコードを書き換えることがあるからです。
そうなっても、ボディのstatusから元の値がわかります。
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

<!--
拡張メンバーを足しても、古いクライアントは壊れません。
RFCが、知らない拡張メンバーは無視することをクライアントに必須としているからです。
古いクライアントは、知っているメンバーだけを読みます。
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
- `pointer` はリクエストの中の場所を指す
- 種類が違う問題が重なったら、いちばん重要、または緊急な1つだけ返す

<!--
同じ種類の問題が複数あるときも、拡張メンバーで表せます。
RFCの例では、errorsという配列に、エラーごとのdetailとpointerを入れています。
pointerは、リクエストのどこが間違っているかを指します。
ageが正の整数でないことと、colorが選べない色であることが、それぞれわかります。
一方、種類が違う問題が同時に起きたときは、まとめずに、いちばん重要か緊急な1つだけを返すよう勧められています。
-->

---

<p class="lead-q">
既存のAPIはすぐには変えられない<br>それでも明日からできることは？
</p>

<!--
とはいえ、動いているAPIのエラーの形を、明日すべて変えられる会社はほとんどないと思います。
ここからは、いまのAPIを抱えたままでRFC 9457を実務に取り入れる方法を3つ提案します。
コードはTypeScriptで、バックエンドはHono、フロントエンドはReactとReact Hook Formを例にします。
-->

---

# 形を変えずに考え方を取り入れる

<div class="roles">
  <div class="head">RFC 9457</div><div class="head">考え方</div><div class="head">既存のJSONでやること</div>
  <div class="part mono">type</div><div class="text">種類を識別子で見分ける</div><div class="text">変わらないエラーコードをすべてのエラーに付ける</div>
  <div class="part mono">detail</div><div class="text">文章を解析させない</div><div class="text">画面で使う値は専用のフィールドで返す</div>
  <div class="part mono">instance</div><div class="text">起きた1回を識別する</div><div class="text">リクエストIDをボディに入れる</div>
  <div class="part">拡張メンバー</div><div class="text">知らないものは無視する</div><div class="text">フィールドが増えても壊れないクライアントにする</div>
</div>

<!--
1つめは、レスポンスの形は今のままで、考え方だけを取り入れることです。
typeの考え方は、エラーの種類を識別子で見分けることでした。
既存のJSONでも、メッセージの文字列ではなく、変わらないエラーコードをすべてのエラーに付ければ同じことができます。
detailを解析させないという考え方は、画面で使う値を専用のフィールドで返すことで取り入れられます。
instanceの代わりに、リクエストIDをボディに入れます。
そしてクライアントは、知らないフィールドが増えても壊れないように書いておきます。
ここまでは、エラーの形を変えなくてもできます。
-->

---

# typeの一覧を先に決める

<div class="code-xs">

```ts
// packages/problem/index.ts
export const problemTypes = {
  outOfCredit: "https://example.com/probs/out-of-credit",
  outOfStock: "https://example.com/probs/out-of-stock",
  validation: "https://example.net/validation-error",
} as const;

export type ProblemDetails = {
  type: (typeof problemTypes)[keyof typeof problemTypes] | "about:blank";
  title?: string;
  status: number;
  detail?: string;
  instance?: string;
  [extension: string]: unknown;
};

export class ProblemError extends Error {
  constructor(readonly body: ProblemDetails) {
    super(body.title);
  }
}
```

</div>

- バックエンドとフロントエンドが同じ一覧を使う
- 一覧にないtypeは型エラーになる

<!--
2つめと3つめの準備として、typeの一覧を先に決めておきます。
APIがまだ古い形を返していても、問題の種類に名前を付けることはできます。
モノレポなら共通のパッケージに置いて、バックエンドとフロントエンドの両方から読み込みます。
typeを文字列で直に書かないので、打ち間違えると型チェックで止まります。
-->

---

# フロントエンドで先に形を揃える

<div class="unify">
  <div class="eps">
    <div class="ep mono">{ "error": … }</div>
    <div class="ep mono">{ "message": …, "code": 1001 }</div>
    <div class="ep mono">application/problem+json</div>
  </div>
  <div class="arrow">→</div>
  <div class="one mono">ProblemDetails</div>
</div>

- レスポンスを受け取った直後に、どの形も `ProblemDetails` に変換する
- 最初に見た `??` の連鎖は、変換する関数の中だけになる
- バックエンドが新しい形を返すようになったら、変換を消すだけ

<!--
2つめは、フロントエンドの中だけを先にRFC 9457にすることです。
バックエンドが古い形を返していても、レスポンスを受け取った直後にProblemDetailsへ変換します。
画面のコードは、最初からProblemDetailsだけを相手にします。
最初に見た??の連鎖は、変換する関数の中だけに残ります。
あとでバックエンドがproblem+jsonを返すようになったら、その変換を消すだけで済みます。
画面のコードは書き直しません。
-->

---

# 古い形を変換する

<div class="code-sm">

```ts
const legacyTypes: Record<number, ProblemDetails["type"]> = {
  1001: problemTypes.outOfStock,
};

export const toProblem = async (res: Response): Promise<ProblemDetails> => {
  const body = await res.json();
  if (res.headers.get("Content-Type")?.startsWith("application/problem+json")) {
    return { type: "about:blank", status: res.status, ...body };
  }
  return {
    type: legacyTypes[body.code] ?? "about:blank",
    title: body.error ?? body.message ?? body.errors?.[0]?.msg,
    status: res.status,
  };
};
```

</div>

- 古いエラーコードをtypeに対応づける
- 対応がないエラーは `about:blank` にして、ステータスコードで扱う

<!--
変換する関数はこうなります。
Content-Typeがapplication/problem+jsonなら、ボディをそのまま使います。
古い形なら、エラーコードの1001を在庫切れのtypeに対応づけます。
対応を書いていないエラーはabout:blankにしておけば、ステータスコードで扱えます。
対応は一度に全部書かなくても、画面で分岐したいものから足していけます。
-->

---

# 画面ではtypeで分岐する

<div class="code-sm">

```ts
const res = await fetch("/orders", { method: "POST", body: JSON.stringify(order) });

if (!res.ok) {
  const problem = await toProblem(res);
  switch (problem.type) {
    case problemTypes.outOfStock:
      showSoldOut();
      break;
    case problemTypes.outOfCredit:
      showTopUp(problem.balance);
      break;
    case problemTypes.validation:
      showFieldErrors(problem.errors);
      break;
    default:
      showErrorFor(problem.status);
  }
}
```

</div>

- titleやdetailの文字列では分岐しない
- 知らないtypeと `about:blank` はステータスコードで扱う

<!--
画面のコードは、typeで分岐するだけです。
在庫切れは古い形のエンドポイント、残高不足は新しい形のエンドポイントから来ますが、画面のコードはその違いを知りません。
titleは翻訳されることがあり、detailは毎回変わるので、分岐には使いません。
知らないtypeやabout:blankは、ステータスコードを見て扱います。
-->

---

# 入力エラーをフォームに出す

<div class="split">
<div class="code-sm">

```ts
const { setError } = useForm<Form>();

const showFieldErrors = (errors: { detail: string; pointer: string }[]) => {
  for (const { detail, pointer } of errors) {
    const name = pointer.slice(2).replaceAll("/", ".");
    setError(name as FieldPath<Form>, { message: detail });
  }
};
```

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

- `#/profile/color` を `profile.color` に変えて、その項目にエラーを出す

<!--
入力エラーは、errorsのpointerをフォームの項目名に変えて出します。
React Hook Formの項目名はprofile.colorのようにドットでつなぐので、先頭の#/を外してスラッシュをドットに置き換えます。
あとはsetErrorにdetailを渡せば、右の図のようにそれぞれの項目の下にエラーが出ます。
古い形の入力エラーも、変換する関数でerrorsとpointerの形にしておけば、同じコードで出せます。
-->

---

# 新しいエンドポイントから変える

<div class="code-sm">

```ts
app.use(requestId());

app.onError((err, c) => {
  const instance = `urn:uuid:${c.get("requestId")}`;
  console.error(instance, err);
  const body: ProblemDetails =
    err instanceof ProblemError
      ? { ...err.body, instance }
      : { type: "about:blank", title: "Internal Server Error", status: 500, instance };
  return new Response(JSON.stringify(body), {
    status: body.status,
    headers: { "Content-Type": "application/problem+json" },
  });
});
```

</div>

- 新しいハンドラーは `ProblemError` を投げるだけ
- ステータスコードと `status` を同じ値から作る
- instanceにリクエストIDを入れて、問い合わせとログを突き合わせる

<!--
3つめは、バックエンドを新しいエンドポイントから変えることです。
既存のエンドポイントには手を付けません。
Honoなら、app.onErrorでProblemErrorをproblem+jsonに変換します。
新しく書くハンドラーは、ProblemErrorを投げるだけです。
レスポンスのステータスコードとボディのstatusは同じ値から作るので、ずれることはありません。
想定外の例外は500のabout:blankにして、スタックトレースはレスポンスに入れずログにだけ出します。
instanceにはリクエストIDを入れておきます。
ユーザーから問い合わせが来たら、画面に出たinstanceでログを検索できます。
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
