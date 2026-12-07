<p align="center">
  <img src="docs/src/badge-for-code-review-comment.png" alt="Badge for Code Review Comment"></img>
</p>

<p align="center">
  <a href="https://github.com/otTATto/code-review-badge/releases"><img src="https://img.shields.io/github/v/release/otTATto/code-review-badge?logo=github&style=for-the-badge" alt="GitHub Release"></a>
  <a href="https://github.com/otTATto/code-review-badge/blob/main/LICENSE"><img src="https://img.shields.io/github/license/otTATto/code-review-badge?style=for-the-badge" alt="License"></a>
</p>

[English](README.md) | 日本語

GitHub などの Pull Request のコードレビュー時に、各レビューコメントに付与するバッジのコレクションです。

## 使い方

### 🤖 AI Agent ユーザー向け

AI Agent を使っている人は、以下の指示をプロンプトに投げつけるのが早いと思います😉

```
ユーザーは https://github.com/otTATto/code-review-badge が気になっていますが、その内容や使い方を調べるのを面倒がっていて、あなたに助けを求めています。したがって、README の内容を踏まえて、概要や使い方を簡潔かつ明瞭にユーザーに伝えてください。もしユーザーが興味を持ってくれたなら、Saved replies の作成を薦めてほしいですが、すべてのバッジに対して作成するのは面倒なので、あなたが代わりに実行するか、それが難しい場合は、丁寧かつ具体的にユーザーに指示してください。
```

### 🚀 クイックスタート

1. 以下のように、使いたいバッジを [#バッジ一覧](#-バッジ一覧) から選んで `<img>` タグで指定します

   ```md
   <img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/q.png?raw=true" alt="Question" height=40></img>
   これは、◯◯◯◯◯◯◯◯◯◯ですか？
   ```

2. すると、以下のようにバッジが表示されます

   ![](docs/src/preview-a-comment.ja.jpg)

### 🪄 もっと手軽に使う

以下のように [Saved replies](https://docs.github.com/ja/get-started/writing-on-github/working-with-saved-replies/about-saved-replies) を作成しておくことで、レビューコメントを書くときに、簡単にバッジを反映させることができます。

1. https://github.com/settings/replies にアクセスし、"Add a saved reply" から、タイトルと本文を以下のように設定します

   <table>
     <thead>
       <tr>
         <th align="left">タイトル</th>
         <th align="left">本文</th>
       </tr>
     </thead>
     <tbody>
       <tr>
         <td align="left">q: Question</td>
         <td align="left"><pre>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/q.png?raw=true" alt="Question" height=40&gt;&lt;/img&gt;&#10;&#10;</pre></td>
       </tr>
     </tbody>
   </table>

2. すると、レビューコメントを書くときに "Saved replies" を押下し、タイトルで検索し、保存したリプライを反映できます

   ![](docs/src/apply-a-saved-reply.jpg)

<details>
<summary><strong>［補足］本文の末尾には改行を入れよう・height 属性を指定しよう</strong></summary>

- 本文の `<img>` タグの後ろに**改行**を含めておくことで、反映後にスムーズに内容を入力することができます

   ![](docs/src/add-a-saved-reply.jpg)
- `<img>` タグに `height` 属性を指定することで、バッジの高さを調整できます（オススメは 40 ～ 50 くらいです）

</details>


## 📛 バッジ一覧

<table>
  <thead>
    <tr>
      <th></th>
      <th align="left">イメージと <code>&lt;img&gt;</code> タグの例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Q</strong></td>
      <td align="left">
        <img src="src/v1/q.png" alt="Question" height="40"><br>
        <code>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/q.png?raw=true" alt="Question" height=40&gt;&lt;/img&gt;</code>
      </td>
    </tr>
    <tr>
      <td><strong>FYI</strong></td>
      <td align="left">
        <img src="src/v1/fyi.png" alt="For Your Information" height="40"><br>
        <code>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/fyi.png?raw=true" alt="For Your Information" height=40&gt;&lt;/img&gt;</code>
      </td>
    </tr>
    <tr>
      <td><strong>IMO</strong></td>
      <td align="left">
        <img src="src/v1/imo.png" alt="In My Opinion" height="40"><br>
        <code>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/imo.png?raw=true" alt="In My Opinion" height=40&gt;&lt;/img&gt;</code>
      </td>
    </tr>
    <tr>
      <td><strong>NIT</strong></td>
      <td align="left">
        <img src="src/v1/nit.png" alt="Nitpick" height="40"><br>
        <code>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/nit.png?raw=true" alt="Nitpick" height=40&gt;&lt;/img&gt;</code>
      </td>
    </tr>
    <tr>
      <td><strong>WANT</strong></td>
      <td align="left">
        <img src="src/v1/want.png" alt="Want to Do" height="40"><br>
        <code>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/want.png?raw=true" alt="Want to Do" height=40&gt;&lt;/img&gt;</code>
      </td>
    </tr>
    <tr>
      <td><strong>MUST</strong></td>
      <td align="left">
        <img src="src/v1/must.png" alt="Must Do" height="40"><br>
        <code>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/must.png?raw=true" alt="Must Do" height=40&gt;&lt;/img&gt;</code>
      </td>
    </tr>
  </tbody>
</table>

## 💛 貢献

<p align="center">
  <em>まずは、ありがとう！💛 でも、ごめんなさい…！</em>
</p>

あくまでも [たと](https://github.com/otTATto) の個人用の装飾として作られているので、現状、導入に手間がかかったり、使い心地の自由度が低かったりします。各バッジの画像は Figma のプライベートなプロジェクトのなかで作られており、ここには書き出された画像しか置かれていないので、リポジトリを Clone する価値はほとんどないでしょう。したがって、何か問題や要望がある場合は、ぜひ issue からお願いしますが、対応するかどうかは、だいぶ [たと](https://github.com/otTATto) の気分次第となります。ご容赦ください。

## 📜 ライセンス

[CC BY 4.0](LICENSE)

ただし、ここで紹介している使い方のように、このリポジトリを直接参照する形でレビューコメントなどに埋め込む場合は、**クレジット表記は不要**です。また、バッジの文字には、[SIL Open Font License 1.1](https://openfontlicense.org/) で提供されているフォント [Shrikhand](https://github.com/jonpinhorn/shrikhand)（Copyright 2015 The Shrikhand Project Authors）を使用しています。