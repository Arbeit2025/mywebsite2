# mywebsite2

ココアが案内役を務める、ドット／ブロック調のポートフォリオサイトです。

- 濃いめの青を基調に、ブロック状のカードとドット絵フォントで構成
- 案内役ココアの画像は cocoweb のものを使用し、画面の下を歩くマスコット（cocoweb風）も実装
- 内容（About / Works / Skills / Contact）は既存の mywebsite と同じ
- 静的HTML（`index.html`）のみで動作し、Render の Static Site として公開

## 構成

- `index.html` — 本体（単一ファイル）
- `render.yaml` — Render Blueprint（Static Site）

## ローカル確認

```bash
python3 -m http.server 8000
# http://localhost:8000 を開く
```
