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
  - `edanote.map.<id>` — 各マップ `{ v: 1, layout, floats[], root: { id, text, children[], collapsed, color, dx?, dy?, side? } }`
    - `layout`: `balanced`（左右・既定）/ `right` / `left` / `down`
    - `dx`, `dy`: 手動で動かした量（自動配置の位置からのずれ、子孫も一緒に動く）。`side`: 左右配置で第1階層を左右どちらに置くか（`L`/`R`）
    - 自動配置は常に計算し、その上に手動のずれを足す。配置の切り替え・付け替え時は手動のずれを消す
    - `floats`: フロートトピック（テーマにつながらないトピック）の配列。各要素はトピックと同じ形に `x`, `y`（ワールド座標の中心位置）を加えたもの。子はマップの配置に従って自動配置
    - `floats` がない古いマップは空配列として扱う（`normDoc`）
  - `edanote.v1` — 旧形式（単一マップ）。初回起動時に v2 へ自動で引き継ぎ、元データは消さずに残す
  - 形式を変えるときはバージョンを上げ、古い形式を読み込める変換処理を必ず入れる（利用者のマップを壊さない）
  - 書き出し形式: 1 件は `{ v: 1, root }`、すべては `{ v: 2, maps: [{ root }] }`。読み込みはどちらも新しいマップとして追加
- Google ドライブ同期（任意）
  - Google Identity Services のトークン方式（ブラウザだけで完結、サーバーなし）。スコープは `drive.appdata`（アプリ専用の非表示フォルダ）
  - `index.html` の `GOOGLE_CLIENT_ID` に OAuth クライアント ID を設定（公開してよい値。承認済み JavaScript 生成元で制限）
  - ドライブ上は 1 ファイル `edanote-sync.json`: `{ v: 1, maps: { <id>: { updated, doc } | { updated, deleted: true } } }`
  - マップ単位でマージ：新しい方を採用。前回同期後に両方の端末で変更されていたら、両方残す（片方を「（別の端末の版）」として追加）
  - ローカル: `edanote.sync`（接続設定）、`edanote.token`（アクセストークン、約 1 時間で失効）、一覧の `deleted`（削除の記録）、各エントリの `synced`
  - テストはドライブ API と GIS を Playwright の route でモックして 2 端末を再現する
- 色はすべて `:root` の CSS 変数（トークン）経由。ライト/ダーク両方で確認する
- タッチ（Android）とマウス・キーボード（PC）の両方で操作できること
- UI の文言は日本語

## 確認方法
- ローカル: `python3 -m http.server 8000` → http://localhost:8000
- Playwright で PC 幅（1280px）とスマホ幅（390px）を開き、コンソールエラーがないこと

## 今後の候補
- 画像 / テキスト書き出し
