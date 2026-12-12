<!--
  ソースを読みに来た人へ。ようこそ。

  この README にフラグはありません。フラグは 10 個、ぜんぶサイトの中に隠してあります。
  1 個目は、サイトのトップページで、いまと同じこと（ソースを読む）をすると見つかります。

    → https://shoji.pages.dev
-->

<a href="https://shoji.pages.dev"><img src="image/readme/hero.svg" width="100%" alt="@SHØJI — 元IT科高校生 / Programmer / Penetration Tester。Offensive Security・WEB開発・効率化ツール開発。shoji.pages.dev"></a>

<p align="center">
  <a href="https://shoji.pages.dev"><img src="image/readme/btn-site.svg" height="38" alt="shoji.pages.dev"></a>
  <a href="https://shoji.pages.dev/ctf/"><img src="image/readme/btn-ctf.svg" height="38" alt="CTF: 10 flags"></a>
  <a href="https://shoji.pages.dev/terminal/"><img src="image/readme/btn-terminal.svg" height="38" alt="terminal"></a>
  <a href="https://shoji.pages.dev/contact/"><img src="image/readme/btn-contact.svg" height="38" alt="お仕事のご依頼"></a>
  <a href="https://x.com/i_amshoji_1021"><img src="image/readme/btn-x.svg" height="38" alt="X"></a>
  <a href="https://www.instagram.com/it_gakusei"><img src="image/readme/btn-instagram.svg" height="38" alt="Instagram"></a>
</p>

<p align="center"><sub>A profile site that boots like an OS, runs a working terminal, and hides 10 flags.</sub></p>

<a href="https://shoji.pages.dev"><img src="image/readme/title-profile.svg" width="100%" alt="MY PROFILE PAGE"></a>

<a href="https://shoji.pages.dev"><img src="image/readme/preview.webp" width="100%" alt="shoji.pages.dev の画面。起動ログが流れてトップページが現れ、走査線でページが切り替わり、サイトの色が緑から琥珀、水色、赤へ変わる"></a>

開くと OS が起動して、雨が降ります。ふつうのプロフィールサイトに見えて、あちこちに仕掛けがあります。

| キー | できること |
| :-- | :-- |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | コマンドパレット。どのページへも飛べます |
| <kbd>T</kbd> | ターミナル。`help` でコマンドの一覧が出ます |
| <kbd>?</kbd> | キーボードショートカットの一覧 |
| <kbd>?</kbd> <kbd>?</kbd> <kbd>?</kbd> … | 30 年以上受け継がれている、あの隠しコマンドも効きます |

> **このサイトには、フラグが 10 個隠してあります。**<br>
> 隠し場所は、ソース・HTTP ヘッダー・404 ページ・ターミナルの中…。集めると隠しテーマが解放され、全部見つけると証明書が出ます。<br>
> 提出はこちら → [shoji.pages.dev/ctf/](https://shoji.pages.dev/ctf/)

フレームワークなし、ビルドなし。素の HTML / CSS / JavaScript だけで動いています。仕組みは [このサイトについて](https://shoji.pages.dev/colophon/) に、ソースは [shoji1021/SHOJI](https://github.com/shoji1021/SHOJI) にあります。

<a href="https://shoji.pages.dev/terminal/"><img src="image/readme/terminal.svg" width="100%" alt="ターミナルの画面。neofetch で自己紹介（OS: SHOJI-OS 2.0、Role: 元IT科高校生 / Programmer / Penetration Tester など）を表示したあと、隠しファイル .flag を読もうとして、パスワードを聞かれている"></a>

ここから下は、押すと開きます。

<details>
<summary><code>guest@shoji:~$ cat about.txt</code></summary>

| | |
| :-- | :-- |
| 職業 | 元IT科高校生 |
| 特技 | Offensive Security・WEB開発・効率化ツール開発 |
| 好物 | Coffee・ラーメン |
| 使用言語 | Python, Java, Rust, PHP, TypeScript, JavaScript, HTML, CSS など |
| 好きなOS | Kali Linux |

</details>

<details>
<summary><code>guest@shoji:~$ sudo cat .flag</code></summary>

```text
[sudo] guest のパスワード: ********
残念、もう一度。
```

ここでは開きません。続きは本物のターミナルでどうぞ → [shoji.pages.dev/terminal/](https://shoji.pages.dev/terminal/)<br>
総当たりは要りません。手がかりは、ターミナルの履歴の中にあります。

</details>

<details>
<summary><code>guest@shoji:~$ echo "fubwv.cntrf.qri/pgs/" | rot13</code></summary>

```text
shoji.pages.dev/ctf/
```

この手の変換は、サイトの [LAB](https://shoji.pages.dev/lab/) でもできます。

</details>

<a href="https://shoji.pages.dev/works/"><img src="image/readme/title-works.svg" width="100%" alt="MY WORKS"></a>

| 作品 | 内容 | 種類 | |
| :-- | :-- | :-- | :-- |
| **RubyTech** | Ruby をブロックで学ぶための学習コンテンツ | `Web` `App` | [View Site](https://rubycon.pages.dev/) |
| **SENDMAIL-WEB** | 動作検知メール送信 Web アプリ | `Web` `App` | [View Site](https://contest-winter25-2-5.lifeistech-lesson.jp/) |
| **Secure Chat** | 安全なチャットアプリ。チャット内容を暗号化 | `Tool` `EXE` `APK` | [詳細](https://shoji.pages.dev/works/#secure-chat) |
| **GPS ToDo** | 位置連動の忘れ物チェック | `Web` `GPS` | [View Site](https://gps-1hf.pages.dev/) |
| **SENDMAIL Tool** | 動作検知メール送信ツール（exe 形式） | `Tool` `EXE` | [詳細](https://shoji.pages.dev/works/#sendmail-tool) |
| **Snake Game** | クラシックなスネークゲーム | `Web` `JavaScript` `Game` | [Play Game](https://shoji1021.github.io/Snake-Game/) |
| **Digital Clock** | 時間によって背景色が変わるデジタル時計 | `Web` `Utility` | [View Site](https://clock-c5l.pages.dev/) |

画面写真つきの一覧と絞り込みは [shoji.pages.dev/works/](https://shoji.pages.dev/works/) にあります。

<a href="https://shoji.pages.dev/item/"><img src="image/readme/title-item.svg" width="100%" alt="MY ITEM"></a>

<p align="center">
  <img src="https://skillicons.dev/icons?i=kali,php,python,java,rust,typescript,js,html,css,dart,kotlin,firebase" alt="Kali Linux, PHP, Python, Java, Rust, TypeScript, JavaScript, HTML, CSS, Dart, Kotlin, Firebase"><br>
  <img src="https://skillicons.dev/icons?i=windows,vscode,androidstudio,vue,react,vite,npm,git,github,nodejs,nextjs,raspberrypi" alt="Windows, VS Code, Android Studio, Vue, React, Vite, npm, Git, GitHub, Node.js, Next.js, Raspberry Pi">
</p>

<a href="https://shoji.pages.dev/stats/"><img src="image/readme/title-stats.svg" width="100%" alt="MY STATS"></a>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=shoji1021&theme=chartreuse_dark" width="100%" alt="GitHub のプロフィール詳細とコントリビューションの推移">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=shoji1021&theme=chartreuse_dark" width="49%" alt="リポジトリごとの言語の割合">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=shoji1021&theme=chartreuse_dark" width="49%" alt="コミットの多い言語の割合">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=shoji1021&theme=chartreuse_dark" width="49%" alt="スター・コミット・プルリクエストなどの数">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=shoji1021&theme=chartreuse_dark&utcOffset=9" width="49%" alt="コミットの多い時間帯（日本時間）">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shoji1021/shoji1021/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/shoji1021/shoji1021/output/github-contribution-grid-snake.svg">
  <img width="100%" alt="コントリビューションの草をヘビが食べていくアニメーション" src="https://raw.githubusercontent.com/shoji1021/shoji1021/output/github-contribution-grid-snake.svg">
</picture>

<a href="https://shoji.pages.dev"><img src="image/readme/footer.svg" width="100%" alt="exit — 続きはサイトで: https://shoji.pages.dev"></a>
