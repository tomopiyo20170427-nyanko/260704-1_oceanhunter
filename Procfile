"""
OCEAN HUNTER — 蒼海の銛撃ち 配信サーバー
=========================================

Three.js製のブラウザゲーム(static/index.html)を配信するFlaskサーバー。

■ ローカル実行(VSCode)
    pip install -r requirements.txt
    python app.py
    → http://localhost:8000 をブラウザで開く

■ 本番(Railway)
    Procfile の gunicorn 経由で起動される。
    Railwayが割り当てる PORT 環境変数を自動で使用する。
"""

import os

from flask import Flask, send_from_directory

app = Flask(__name__, static_folder="static")


@app.route("/")
def index():
    """ゲーム本体を返す。"""
    return send_from_directory(app.static_folder, "index.html")


@app.route("/health")
def health():
    """Railway等のヘルスチェック用エンドポイント。"""
    return {"status": "ok", "game": "OCEAN HUNTER"}, 200


@app.route("/<path:path>")
def assets(path):
    """static/ 配下の追加アセット(画像・音声などを将来置く場合)を配信。"""
    return send_from_directory(app.static_folder, path)


if __name__ == "__main__":
    # ローカル開発用。Railway上では gunicorn が起動するためここは通らない。
    port = int(os.environ.get("PORT", 8000))
    app.run(host="0.0.0.0", port=port, debug=True)
