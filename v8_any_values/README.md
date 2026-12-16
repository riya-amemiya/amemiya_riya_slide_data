# V8がなぜJSの値をanyのように扱えるのか

型のないJavaScriptの値を、C++で書かれたV8がどう処理しているのかを紹介するSlidevスライドです。
V8がどの値も同じ型で持ち、使うたびに種類を調べてC++の型に変える仕組みを、Node.jsの出力とV8のソースで追います。

Slidevで作成されています。

<a href="https://github.com/sponsors/riya-amemiya"><img alt="Sponsor" src="https://img.shields.io/badge/sponsor-30363D?style=for-the-badge&logo=GitHub-Sponsors&logoColor=#white" /></a>

作者ポートフォリオやSNS等: <https://riya-amemiya-links.tokidux.com/>

このスライドは **CC BY-SA 4.0** でライセンスされています。
**より自由な翻訳を可能にするため**、翻訳は例外的に **CC BY 4.0** での配布が許可されています。
Required Attribution: Riya Amemiya (<https://github.com/riya-amemiya>)
