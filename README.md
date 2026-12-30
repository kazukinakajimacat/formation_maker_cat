<p align="center">
  <img src="assets/logo.svg" alt="Formation Maker" width="560">
</p>

<p align="center">
  <a href="https://kazukinakajimacat.github.io/formation_maker_cat/"><b>▶ アプリを開く</b></a>
</p>

# Formation Maker

サッカーのスターティングメンバー表とフォーメーションを直感的に作れるWebアプリです。

**公開ページ：** https://kazukinakajimacat.github.io/formation_maker_cat/

インストールも登録も不要です。スマホでも PC でも、ブラウザだけで使えます。

---

## できること

### 編成作成
- 7種類のフォーメーションプリセット（4-4-2 / 4-3-3 / 4-2-3-1 / 3-4-3 / 3-5-2 / 5-3-2 / 4-5-1）
- 選手をドラッグで自由に再配置
- 控え選手のベンチ表示（1〜12人まで増減可能）
- 先発⇔ベンチを跨いだ選手の入れ替え

### ユニフォームカスタマイズ
- 12色のフィールド選手用カラー、5色のGK用カラー
- 無地・ストライプ・ボーダーの3パターン

### 保存と共有
- タイトルと副題（試合名・対戦相手など）の設定
- 作成した編成を保存・読み込み（複数件管理）
- PNG画像としてダウンロード
- スマホからはそのままSNS等に共有可能

---

## 使っている部品

アプリの部品は、外部から読み込まずに `lib/` に置いています（配布元が書き換えられても影響を受けないようにするため）。

| ファイル | 中身 | ライセンス |
|---|---|---|
| `lib/preact.umd.js`・`lib/hooks.umd.js` | [Preact](https://preactjs.com/) 10.29.8 | MIT |
| `lib/htm.umd.js` | [htm](https://github.com/developit/htm) 3.1.1 | Apache-2.0 |
| `lib/base.css` | [Tailwind CSS](https://tailwindcss.com/) 3.4.17 から使う分だけを書き出したもの | MIT |

---

## 注意事項

ユーザーが入力した選手名・チーム名等の情報は、SNS等で公開する際にご自身の責任で利用してください。肖像権・パブリシティ権等にご注意ください。
