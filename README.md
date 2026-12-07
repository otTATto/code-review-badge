<p align="center">
  <img src="docs/src/badge-for-code-review-comment.png" alt="Badge for Code Review Comment"></img>
</p>

<p align="center">
  <a href="https://github.com/otTATto/code-review-badge/releases"><img src="https://img.shields.io/github/v/release/otTATto/code-review-badge?logo=github&style=for-the-badge" alt="GitHub Release"></a>
  <a href="https://github.com/otTATto/code-review-badge/blob/main/LICENSE"><img src="https://img.shields.io/github/license/otTATto/code-review-badge?style=for-the-badge" alt="License"></a>
</p>

English | [日本語](README.ja.md)

A collection of badges to put on your code review comments in GitHub pull requests and the like.

## Usage

### 🤖 For AI Agent Users

If you use an AI agent, the quickest way is to give it the prompt below 😉

```
The user is curious about https://github.com/otTATto/code-review-badge but doesn't want to bother reading up on what it is and how to use it, so they're asking you for help. Based on the README, explain what it is and how to use it, briefly and clearly. If the user gets interested, recommend creating saved replies. Creating one for every badge is tedious, so either do it for them, or, if you can't, walk them through it step by step in clear, specific terms.
```

### 🚀 Quick Start

1. Pick a badge from the [badge list](#-badges) and add it with an `<img>` tag, like this:

   ```md
   <img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/q.png?raw=true" alt="Question" height=40></img>
   Is this ...?
   ```

2. The badge shows up like this:

   ![](docs/src/preview-a-comment.jpg)

### 🪄 Make It Even Easier

If you create [saved replies](https://docs.github.com/en/get-started/writing-on-github/working-with-saved-replies/about-saved-replies) like the one below, you can add a badge to a review comment in a few clicks.

1. Go to https://github.com/settings/replies, click "Add a saved reply", and set the title and body like this:

   <table>
     <thead>
       <tr>
         <th align="left">Title</th>
         <th align="left">Body</th>
       </tr>
     </thead>
     <tbody>
       <tr>
         <td align="left">q: Question</td>
         <td align="left"><pre>&lt;img src="https://github.com/otTATto/code-review-badge/blob/main/src/v1/q.png?raw=true" alt="Question" height=40&gt;&lt;/img&gt;&#10;&#10;</pre></td>
       </tr>
     </tbody>
   </table>

2. When you write a review comment, click "Saved replies", search by title, and pick the reply to insert it.

   ![](docs/src/apply-a-saved-reply.jpg)

<details>
<summary><strong>Tips: end the body with a line break, and set the height attribute</strong></summary>

- Put a **line break** after the `<img>` tag in the body, so you can start typing right away after inserting it.

   ![](docs/src/add-a-saved-reply.jpg)
- Set the `height` attribute on the `<img>` tag to adjust the badge's height (40 to 50 works well).

</details>


## 📛 Badges

<table>
  <thead>
    <tr>
      <th></th>
      <th align="left">Image and <code>&lt;img&gt;</code> tag</th>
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

## 💛 Contributing

<p align="center">
  <em>Thank you first of all! 💛 But I'm sorry...!</em>
</p>

These badges were made as personal decorations for [otTATto](https://github.com/otTATto), so for now they take some effort to set up and aren't very flexible to use. The badge images are made in a private Figma project, and this repository only holds the exported images, so there is little point in cloning it. If you run into a problem or have a request, please open an issue, but whether I act on it depends largely on my mood. Thanks for understanding.

## 📜 License

[CC BY 4.0](LICENSE)

However, if you embed the badges in review comments and the like by referencing this repository directly, as described here, **no credit is required**. The text on the badges uses the font [Shrikhand](https://github.com/jonpinhorn/shrikhand) (Copyright 2015 The Shrikhand Project Authors), licensed under the [SIL Open Font License 1.1](https://openfontlicense.org/).
