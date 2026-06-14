# COCOiCO（数学版）

「今日何食べる？を楽しくする」吉祥寺・大学生向け飲食店レコメンドアプリ。
**学んだ数学を“裏方”のエンジンとして実装**し、3ステップで進化させた制作物（東進AIスクール 課題）。

## 入口
- **`index.html`** … トップ（3ステップへのリンク）
- `step1.html` … Step1：診断レコメンド（重み付き最適化・集合論理・二次関数・場合の数・期待値）
- `step2.html` … Step2：蓄積データ＋本物のDB（気分予報・統計・偏差値・飽き度・相関・ルーレット・記録・ログイン＆お店共有）
- `step3.html` … Step3：AI完成版（Geminiチャット＋内積/コサイン・協調フィルタ・ベイズ・マルコフ・回帰）
- `数学の使いどころ.md` … どの機能がどの数学で動くかの解説（積み上げ方式）

## 使い方（公開）
GitHub Pages で公開して利用します。**Step2・3はログイン／AIでサーバ通信するため http(s) で開く必要があります**（`file://` 直開きは不可）。

- 公開URL例：`https://<ユーザー名>.github.io/cocoico-math/`
- バックエンドは Cloudflare Worker（Geminiプロキシ＋ログイン＋KV共有DB）。
- **APIキーはこのリポジトリに含みません**（Worker の Secret のみ）。アプリにはプロキシURLだけ。

## ローカルで動かす
```
python3 -m http.server 8755 --directory .
# → http://localhost:8755/
```
（ポート8755はWorkerのCORS許可済み）

## 技術
単一HTML（外部ライブラリなし）／localStorage／Canvas・SVG描画／Cloudflare Workers＋KV／Gemini 3.1 Flash Lite。
