# 広告・計測・reCAPTCHA は入れない

このリポジトリは UI モック専用。本番 HTML をコピーしてページを追加・編集するとき、広告・計測・リタゲ・reCAPTCHA は入れない。既存ファイルにあれば削除する。

## 削除対象

- Google Analytics / GTM（`GTM-*`、`googletagmanager`、`google-analytics`、`async-hide`）
- reCAPTCHA（`g-recaptcha`、`data-sitekey`、`www.google.com/recaptcha/api.js`、`.g-recaptcha` 用スタイル）
- KARTE（`krt`、`cdn-edge.karte.io`、`cdn-blocks.karte.io`）
- GAM/DFP（`gpt.js`、`googletag`、`div-gpt-ad-*`）
- BID STRAP / prebid（`adingo.jp`、`bsttag`）
- フッターバナー用 `jquery.cycle.all.js` と `#jquery-cycle` 初期化
- Yahoo リタゲ（`yahoo_retargeting_*`、`s_retargeting.js`）
- Font Awesome Kit（`kit.fontawesome.com`。ページ内未使用かつ 403）
- kaiu-marketing などその他の計測・広告スクリプト

Yahoo リタゲがニマトメカートと同じ `<script>` に同居している場合は、カート関数は残し、Yahoo 変数と `s_retargeting.js` だけ消す。`$(document).ready` の開きだけ消して閉じの `})` を残さない。

## 残すもの

- ニマトメカートなど画面機能の JS
- Facebook ログインボタン、SNS リンク（reCAPTCHA は SNS ログインとは別。残さない）
- OGP / `fb:admins` / `facebook-domain-verification`
- アプリ誘導の Smart Banner
