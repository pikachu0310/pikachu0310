# pikachu0310

**I make games and web services that people keep using, then I run them and make them faster.**

Backend engineer (Go) and VR creator, student at Institute of Science Tokyo. Building and running software since 2019. Also known as teruki0310.

[LinkedIn](https://www.linkedin.com/in/pikachu0310/) · [日本語はこちら](#日本語)

## 📌 Portfolio — [pichu.dev/en](https://pichu.dev/en/)

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pichu.dev/en/"><img src="./profile/portfolio/pichu-dev-home.jpg" alt="pichu.dev home: my avatar surrounded by cards for NeoShowcase, Massive Medal Pusher, the LayerX hackathon and VRChat worlds" width="100%"></a>
      <p align="center"><b><a href="https://pichu.dev/en/">pichu.dev</a></b> — projects, talks and articles</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pichu.dev/en/map/"><img src="./profile/portfolio/pichu-dev-map.jpg" alt="pichu.dev map: my life and projects as items joined by lines" width="100%"></a>
      <p align="center"><b><a href="https://pichu.dev/en/map/">Activity map</a></b> — everything I have done so far</p>
    </td>
  </tr>
</table>

## Main work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pichu.dev/en/works/massive-medal-pusher-cloud-save/"><img src="./profile/works/massive-medal-pusher.jpg" alt="Massive Medal Pusher: the game logo over a VRChat world piled high with medals" width="100%"></a>
      <h3>Massive Medal Pusher</h3>
      <p><b>Over 5 million visits<br>Up to 1,700 players at once</b></p>
      <p>A giant coin-pusher game in VRChat, the social VR platform, made by a team of four. I am its only backend engineer (Go API, MariaDB, cloud saves, world rankings), and I work on the world itself: direction, balance and performance.</p>
      <p>
        <a href="https://github.com/pikachu0310/very-big-medal-pusher-data-server">Server code</a> ·
        <a href="https://push.trap.games/">Live rankings</a> ·
        <a href="https://www.youtube.com/watch?v=A6BQCL79juM">Video</a> ·
        <a href="https://vrchat.com/home/world/wrld_1af53798-92a3-4c3f-99ae-a7c42ec6084d/info">Play</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pichu.dev/en/works/neoshowcase/"><img src="./profile/works/neoshowcase.jpg" alt="NeoShowcase: title slide with the dashboard and the development team" width="100%"></a>
      <h3>NeoShowcase</h3>
      <p><b>Over 1,500 apps registered<br>Over 1,100 running</b></p>
      <p>The hosting platform of traP, a student tech club: push to Git and your app is online. I was one of four early core developers and built the app creation form and the user settings screen in SolidJS.</p>
      <p>
        <a href="https://github.com/traPtitech/NeoShowcase">Code</a> ·
        My pull requests: <a href="https://github.com/traPtitech/NeoShowcase/pull/542">#542</a>, <a href="https://github.com/traPtitech/NeoShowcase/pull/594">#594</a>, <a href="https://github.com/traPtitech/NeoShowcase/pull/698">#698</a>
      </p>
    </td>
  </tr>
</table>

| Also in use | Who uses it | What I did |
| --- | --- | --- |
| **[Calls in traQ](https://github.com/pikachu0310/livekit-server)** | traP's chat app, over 800 members | Wrote most of the Go service that adds voice, video and screen sharing through LiveKit |
| **[grpc-federation](https://github.com/mercari/grpc-federation)** | Mercari's open-source Go project | Added over 100 URL, string and type-conversion functions, with the specification, tests and documentation ([#244](https://github.com/mercari/grpc-federation/pull/244), [#245](https://github.com/mercari/grpc-federation/pull/245), [#247](https://github.com/mercari/grpc-federation/pull/247)) |
| **[MaiRec](https://mairec.pichu.dev/)** | Over 350 registered players of an arcade rhythm game | Built it and run it alone (TypeScript, Deno, SQLite) |

### Three pieces of code to read first

1. **[World rankings, from 27.99 seconds to 0.19](https://github.com/pikachu0310/very-big-medal-pusher-data-server/blob/f7f086b1e156f8c6f73bfd0972fa012f89d0987c/internal/repository/data_v3.go#L191-L226)**: one row per player, updated in the same transaction as the save. Go, MariaDB.
2. **[Checking who is calling](https://github.com/pikachu0310/livekit-server/blob/9dab69e0f272a0dfa72d8715efa3649451543eaf/internal/pkg/util/auth.go#L33-L68)**: a call server that trusts only logins signed by the chat app (ES256 JWT). Go.
3. **[Go's `net/url`, inside another language](https://github.com/mercari/grpc-federation/blob/d2be03fe8ad8bea1bd399b2b44c12fe24c241dc5/grpc/federation/cel/url.go#L20-L102)**: converting URLs to Protocol Buffers and back without losing a field. Merged into mercari/grpc-federation.

### Speed and graphics

- **ISUCON14**, a contest to make a slow web service fast in eight hours: 32nd of 834 teams, 5th among student teams. I also wrote [a full course on it](https://isucon-workshop.trap.show/) (in Japanese) and taught it at traP.
- **[Ray marching in HLSL](https://x.com/pikachu0310VRC/status/1592480622291079168)** for VRChat (video), and **[Henge Jizai](https://merge.pichu.dev/)**, a browser game that runs a language model on the player's own GPU with WebGPU.

### Awards

**LayerX Autonomous AI Agent Hackathon 2026**: 1st place and CTO Award · **MIXI Bug Shooting Challenge 2024**: 2nd place · **IVRC 2024**: Unity Award for [School Breakin' Tag](https://trap.jp/post/2026/) · **Gikuten 2023**: finalist and GMO Internet Award for NeoShowcase · **ICTSC2025**, a server and network troubleshooting contest: [1st in the first qualifier](https://icttoracon.net/archives/10166), 6th in the finals

---

## 日本語

良い体験をつくるのが好き！ Go のサーバー開発を軸に、Web サービスと VRChat のゲームを作っています。

**📌 作品・登壇・記事は [pichu.dev](https://pichu.dev)、これまでの歩みは [活動マップ](https://pichu.dev/map/) にまとめています。**

### 使われている物と、自分の担当

| 作品 | 使っている人 | 自分がしたこと |
| --- | --- | --- |
| **[クソでっけぇプッシャーゲーム](https://pichu.dev/works/massive-medal-pusher-cloud-save/)**<br>VRChat の巨大メダルプッシャー | 500万 Visits 以上<br>最大同接 1,700 人 | 4人チームで、サーバーは1人で担当。ワールドも、初期の実装・方針決定・バランス調整・高速化まで。クラウドセーブ、[Go のデータサーバー](https://github.com/pikachu0310/very-big-medal-pusher-data-server)、[Web](https://push.trap.games/)（[記事](https://trap.jp/post/2573/)） |
| **[NeoShowcase](https://pichu.dev/works/neoshowcase/)**<br>Git から作品を公開できる traP の内製 PaaS | 登録 1,500 件以上<br>稼働 1,100 件以上 | 初期のメイン開発者 4 人の 1 人。アプリの作成画面（[#542](https://github.com/traPtitech/NeoShowcase/pull/542)）とユーザー設定（[#594](https://github.com/traPtitech/NeoShowcase/pull/594)）を SolidJS で実装（[記事](https://trap.jp/post/2271/)・[開発ログ](https://trap.jp/post/2088/)） |
| **[traQ の通話・画面共有](https://github.com/pikachu0310/livekit-server)** | 800 人以上のサークルのチャット | traQ と LiveKit をつなぐ Go サーバーの大部分。本番に統合（[記事](https://trap.jp/post/2598/)） |
| **[grpc-federation](https://github.com/mercari/grpc-federation)** | メルカリの OSS | URL・文字列・型変換の関数を100以上追加。仕様・実装・テスト・ドキュメントまで（[#244](https://github.com/mercari/grpc-federation/pull/244)・[#245](https://github.com/mercari/grpc-federation/pull/245)・[#247](https://github.com/mercari/grpc-federation/pull/247)） |
| **[MaiRec](https://mairec.pichu.dev/)**<br>maimai のスコア管理 | 登録 350 人以上 | 個人で開発・運用 |
| **[マスコットにべろべろ舐められるワールド](https://vrchat.com/home/world/wrld_1dcfd5d2-f86e-4883-ad8d-4d171023189c/info)** | 6.9万 Visits<br>約5,800 Favorites | VRChat のワールドを制作 |

### 実績

| 時期 | 主な活動 |
| --- | --- |
| 2026 | **[LayerX 自律型AI Agentハッカソン](https://x.com/pikachu0310main/status/2126617345485615286) 優勝・CTO 賞** |
| 2025–26 | **ICTSC2025 [一次予選 1 位](https://icttoracon.net/archives/10166)・本戦 6 位** |
| 2024 | **[MIXI Bug Shooting Challenge](https://x.com/traPisct/status/1863193830478024789) 2 位**（個人参加） |
| 2024 | **traP 冬ハッカソン 最優秀賞** — traQ の通話・画面共有 |
| 2024 | **IVRC2024 LEAP STAGE Unity 賞** — [School Breakin' Tag](https://trap.jp/post/2026/)（プログラミング担当） |
| 2024 | **TGS2024 Selected Indie 80** — [Stellagate](https://store.steampowered.com/app/2721030/Stellagate/)（プログラマー） |
| 2024 | **ISUCON14 834 チーム中 32 位・学生 5 位**（前年の ISUCON13 は学生 6 位） — 初心者向け [ISUCON 講習会](https://isucon-workshop.trap.show/) を主催し、教材を執筆 |
| 2023 | **技育展2023 ファイナル・GMO インターネット企業賞** — NeoShowcase（[発表スライド](https://docs.google.com/presentation/d/1yT5eRL5MlHdntEvaViytcA9luwsCvG79p68yMV0JgE4/edit?slide=id.kf32iJYF)） |
| 2023 | **traP 春ハッカソン 最優秀賞** — [イカンデミンドコントロール](https://trap.jp/post/1903/) |
| 2023 | [Webエンジニアになろう講習会](https://traptitech.github.io/naro-text/) のサーバー講師。Go の教材を執筆 |
| 2019– | Discord Bot を作って動かし始める（高校） |
| 中高 | コンピュータ部で競技プログラミングとゲーム制作 |
| 幼稚園 | この頃から Flash ゲームで遊んだり、ニコニコ動画を見たりしていた |

**→ 全部の作品と担当範囲は [pichu.dev](https://pichu.dev) へ**

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/snake-dark.svg">
  <img alt="A snake eating its way across the GitHub contribution graph" src="./profile/snake.svg">
</picture>

[![trophy](./profile/trophy.svg)](https://github.com/ryo-ma/github-profile-trophy)

[![GitHub stats](./profile/github-stats.svg)](https://github.com/anuraghazra/github-readme-stats)
[![Top languages](./profile/top-langs.svg)](https://github.com/anuraghazra/github-readme-stats)
