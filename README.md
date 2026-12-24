# onegames

X などの SNS から、そのまま遊べるワンゲーム置き場。

## 構成

| パス | 内容 |
| --- | --- |
| `index.html` | ゲーム一覧。ゲームを足したら `GAMES` に 1 行足す |
| `<ゲーム名>/index.html` | ゲーム本体。1 ゲーム 1 フォルダ |
| `<ゲーム名>/og.png` | SNS に貼ったときのカード画像（1200×630） |

## 作るときの決まり

- **1 ファイルで完結させる。** フレームワークもビルドも使わない。絵はインライン SVG か canvas。
  アプリ内ブラウザで開いた瞬間に遊べることが最優先。
- **スマホの縦持ちが基準。** 幅 460px 前後に収め、`100dvh` と `env(safe-area-inset-*)` を使う。
- **記録は `localStorage` だけ。** サーバーもアカウントも持たない。キーは `<ゲーム名>_` で始める。
- **OGP を必ず入れる。** `og:title` `og:description` `og:image` `og:url` と
  `twitter:card=summary_large_image`。
- **結果はポストできるようにする。** `https://x.com/intent/post?text=...&url=...` を使う。
  勝った人だけでなく、負けた人にもポストする理由を用意する。

## 公開

静的ファイルだけなので、Cloudflare Pages か GitHub Pages にこのリポジトリをつなげば、
ビルド設定なし（出力先はリポジトリの直下）で公開できる。
