# OCEAN HUNTER — 蒼海の銛撃ち 🌊🦈

Three.js製の3Dボートアクションゲーム。港から出航し、島に眠る宝石を集めて
港に帰還すればクリア。宝箱で船を強化しながら、襲い来るサメを銛で迎え撃て。

- 難易度4段階(簡単 / 普通 / 難しい / 激ムズ！)
- 詳細設定: 波の高さ・音量・グラフィック品質(最高✨)・PC/モバイル切替
- 港スタート&港で全回復 / 島に上陸して探索 / B長押し3秒の爆弾(範囲プレビュー付き)

## 📁 構成

```
.
├── app.py              # Flask配信サーバー(このファイルを実行する)
├── static/
│   └── index.html      # ゲーム本体(HTML/CSS/JS 単一ファイル)
├── requirements.txt    # Python依存パッケージ
├── Procfile            # Railway/Heroku系の起動コマンド
├── railway.json        # Railwayのビルド/デプロイ設定
└── README.md
```

## 🖥 ローカルで遊ぶ(VSCode)

1. このフォルダをVSCodeで開く
2. ターミナル(``Ctrl+` ``)で以下を実行:

```bash
# (推奨) 仮想環境を作成
python -m venv .venv
# Windows: .venv\Scripts\activate  /  Mac,Linux: source .venv/bin/activate

pip install -r requirements.txt
python app.py
```

3. ブラウザで **http://localhost:8000** を開く

> サーバーを立てずに `static/index.html` をダブルクリックしても動きますが、
> 本番と同じ構成で確認するため `python app.py` での起動をおすすめします。

## 🐙 GitHubにアップロードする

```bash
git init
git add .
git commit -m "OCEAN HUNTER 初回コミット"
# GitHubで空のリポジトリ(例: ocean-hunter)を作成してから:
git remote add origin https://github.com/<ユーザー名>/ocean-hunter.git
git branch -M main
git push -u origin main
```

## 🚂 RailwayでWeb公開する

1. [railway.app](https://railway.app) にGitHubアカウントでログイン
2. **New Project → Deploy from GitHub repo** で `ocean-hunter` を選択
3. 自動でPythonプロジェクトとして検出され、`Procfile` / `railway.json` の
   設定でビルド&デプロイされます(`PORT` はRailwayが自動注入)
4. デプロイ完了後、**Settings → Networking → Generate Domain** で
   公開URLを発行 → そのURLで世界中どこからでも遊べます

ヘルスチェックは `/health` に設定済みです。

## 🎮 操作方法

| 入力 | 動作 |
|---|---|
| W / S | 前進 / 後退 |
| A / D | 旋回 |
| SHIFT | ブースト(上陸中はダッシュ) |
| SPACE | 銛を発射(短射程・サメは3発) |
| B 長押し3秒 | 爆弾投擲(チャージ中に攻撃範囲をプレビュー) |
| E | 必殺技マシンガン(兵装パーツ入手後・ゲージMAX時) |
| T | 昼 / 夕方の切り替え |

- 島に船で接触すると**上陸**して歩き回れます。船に触れると乗船。
- **港⚓**に戻るとHP全回復。宝石を集めきってから港に入るとゲームクリア。
- モバイルは設定で「モバイル」を選ぶと画面に仮想ジョイスティックとボタンが出ます。
