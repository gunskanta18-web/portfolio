# Kanta Yamamoto — Portfolio 2025

静的なポートフォリオサイト。HTML / CSS / 純JS のみで動作するので、ビルド不要・サーバー不要で
任意の静的ホスティングに丸ごとアップすればそのまま公開できる。

このサイトは **限定公開** を前提にしているので、すべてのページに `noindex` メタタグと
`robots.txt` でクローラーをブロックする設定を入れてある。検索エンジンには載らないが、
URL を知っている人は誰でも閲覧できる状態。

---

## ファイル構成

```
portfolio/
├── index.html               # 表紙 + プロジェクトグリッド + About + Contact
├── aima.html                # Project 01
├── voter.html               # Project 02
├── sierra.html              # Project 03
├── echoshield.html          # Project 04
├── modoshell.html           # Project 05
├── stomaid.html             # Project 06
├── nyorai.html              # Project 07 (機慧如来)
├── other-works.html         # Appendix
├── style.css                # 全ページ共通のスタイル
├── images/                  # 各プロジェクトの画像 (約 244MB)
├── downloads/               # CV PDF を置く場所 (要作成)
├── robots.txt               # クローラー全拒否
├── .gitignore               # GitHub 経由デプロイ時の不要ファイル除外
└── README.md                # この文書
```

---

## 公開前の TODO

`index.html` 内に `<!-- TODO -->` コメントで残してある未入力項目があります。

1. **肖像写真**: `images/about-portrait.jpg` を追加（4:5 縦長推奨）
2. **CV PDF**: `downloads/yamamoto-kanta-cv.pdf` を追加（無くても動くが、CVリンクが404になる）

連絡手段は **Email + CV ダウンロード** の2つのみのシンプル構成。
SNS や他の連絡先を後から足したい場合は `index.html` の `.contact__links` ブロックに
`<a>` を追加するだけで対応可能。

---

## 公開方法 — Cloudflare Pages（推奨・無料・日本最速）

### 1. アカウント準備
[dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up) で無料アカウント作成。

### 2. プロジェクト作成
1. ダッシュボード → **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. プロジェクト名を入力（例: `kanta-portfolio` → `kanta-portfolio.pages.dev` になる）
3. `portfolio/` フォルダの中身を全部選択してドラッグ＆ドロップ
4. **Deploy site** をクリック → 数十秒で完了

### 3. （任意）独自ドメインを当てる
- Settings → Custom domains → `kanta-yamamoto.com` などを追加
- DNS 設定は Cloudflare 側で自動

### 4. 限定公開化（Cloudflare Access、50ユーザー無料）
1. Zero Trust ダッシュボードに移動 → Access → Applications → **Add an application**
2. **Self-hosted** を選択
3. Application domain に `kanta-portfolio.pages.dev` を入力
4. Identity provider に **One-time PIN** を選択（メールで使い捨てログインリンクが届く方式）
5. Policy → Include → Emails → 許可するメールアドレスを列挙
6. 保存

これで指定したメールアドレス以外は Cloudflare のログイン画面で弾かれる。

---

## 公開方法 — Netlify Drop（一番手軽）

1. [app.netlify.com/drop](https://app.netlify.com/drop) を開く
2. `portfolio/` フォルダをドラッグ＆ドロップ
3. アカウント作成（無料）→ サブドメイン名を変更可能
4. パスワード保護したい場合は Netlify Pro（$19/月）が必要

---

## 公開方法 — GitHub Pages（GitHub アカウントがある場合）

```bash
# このフォルダを Git リポジトリ化
cd portfolio
git init
git add .
git commit -m "Initial commit"

# GitHub に空リポジトリを作って push
git branch -M main
git remote add origin https://github.com/<username>/portfolio.git
git push -u origin main
```

GitHub の Settings → Pages → Source を `main` ブランチに設定 → 数分で
`<username>.github.io/portfolio` で公開される。

> Note: GitHub Pages は無料アカウントだとリポジトリが Public でないと使えない
> （= ソースは公開される）。サイトは noindex なので検索には載らないが、
> 誰でもコードは見られる。気になる場合は Cloudflare Pages を推奨。

---

## ローカルでプレビュー

```bash
# Python 3 の場合
cd portfolio
python3 -m http.server 8000
# → http://localhost:8000 で開く
```

---

## 技術メモ

- **ビルド不要**: 純粋な HTML / CSS / JS。Webpack 等のセットアップ不要
- **依存**: Google Fonts のみ（Inter, Oswald, Fraunces, Noto Serif JP, Space Grotesk,
  JetBrains Mono, Quicksand, Nunito, M PLUS Rounded 1c, Doto, Major Mono Display）
- **画像**: 全ページで `loading="lazy"` を採用済み。Hero 画像のみ `fetchpriority="high"`
- **アクセシビリティ**: skip-to-content リンク、`<main>` タグ、`prefers-reduced-motion` 対応

---

## 隠れミニゲーム

トップページのテキストはクリックすると花火エフェクトで消滅する仕様。
全ターゲットを撃破すると画面いっぱいに **CLEAR** エフェクトが走る。
リロードで全部復活する。

操作:
- 単語をクリック → 爆散
- ホバーで下線が出るのが「押せます」のサイン
- 上部に進捗バー（％表示）

---

最終更新: 2025
