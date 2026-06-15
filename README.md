# 622 — JWT デコーダ + 検証

## 機能
- JWT 文字列（3 部分・ドット区切り）を貼り付けてデコード
- Header / Payload / Signature の 3 カラム表示
- Base64URL → UTF-8 → JSON pretty print
- 既知クレーム自動検出（iss/sub/aud/exp/iat/nbf/jti）の日本語説明
- exp/iat/nbf を JST + UTC + 相対時間で人間可読化
- 有効期限バッジ（valid / expired / not yet valid）
- 履歴 20 件 localStorage 保存・復元

## 使い方
1. 「サンプル」ボタンでサンプル JWT を投入するか、自分の JWT を貼り付ける
2. 自動でデコードされ、3 カラムと既知クレーム情報が表示される
3. 各カラムの「コピー」で個別コピー可能
4. 履歴から過去のトークンをワンクリック復元

## 技術ノート
- Tailwind CSS CDN のみ・単一 `index.html`
- localStorage キー prefix `app622_`
- Base64URL デコードは `atob` + `TextDecoder('utf-8')`
- `Intl.DateTimeFormat('ja-JP')` で JST / UTC 切替

## 制限事項
- 署名検証は未実装（鍵管理を行わない方針）
- アルゴリズム別の鍵フォーマット（JWK / PEM）処理なし
- ES/RS/PS 等の非対称鍵検証は対象外
- 暗号化 JWT (JWE) は非対応
- 表示内容を信頼の根拠にしないこと（複号できるだけ）

ローカル処理のみ・外部送信なし
