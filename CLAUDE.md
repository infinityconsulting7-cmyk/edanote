# えだノート

PC と Android のブラウザで使う個人用マインドマップ。GitHub Pages で PWA として公開している。

## 構成
- `index.html` — アプリ本体（HTML/CSS/JS をすべて 1 ファイルに記述。ビルド工程なし）
- `sw.js` — Service Worker（オフライン対応）。**アプリを変更したら `VERSION` を上げる**
- `manifest.webmanifest` — PWA 設定（ホーム画面に追加したときの名前・アイコン）
- `icons/` — アイコン。`icon.svg` が元データ、PNG はそこから生成

## ルール
- 外部ライブラリは使わない（素の JavaScript）。フォントは Google Fonts の Zen Kaku Gothic New のみ
- データは `localStorage` に保存（複数マップ対応、v2）
  - `edanote.maps` — 一覧 `{ v: 2, current, list: [{ id, title, count, updated }] }`
  - `edanote.map.<id>` — 各マップ `{ v: 1, root: { id, text, children[], collapsed, color } }`
  - `edanote.v1` — 旧形式（単一マップ）。初回起動時に v2 へ自動で引き継ぎ、元データは消さずに残す
  - 形式を変えるときはバージョンを上げ、古い形式を読み込める変換処理を必ず入れる（利用者のマップを壊さない）
  - 書き出し形式: 1 件は `{ v: 1, root }`、すべては `{ v: 2, maps: [{ root }] }`。読み込みはどちらも新しいマップとして追加
- 色はすべて `:root` の CSS 変数（トークン）経由。ライト/ダーク両方で確認する
- タッチ（Android）とマウス・キーボード（PC）の両方で操作できること
- UI の文言は日本語

## 確認方法
- ローカル: `python3 -m http.server 8000` → http://localhost:8000
- Playwright で PC 幅（1280px）とスマホ幅（390px）を開き、コンソールエラーがないこと

## 今後の候補
- Google ドライブ同期
- 画像 / テキスト書き出し
