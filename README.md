# t-okazaki0805.github.io — Three.js Step-by-Step Lab

Three.js（`0.187.0` / ES Modules）を用いたブラウザ上の 3D / WebGL 実験プロジェクトです。  
ビルドツールを使わず、HTML と JavaScript のみで構成されており、GitHub Pages でそのまま公開・動作します。

## 公開ページ（デモ）

GitHub Pages で公開しています。ブラウザからそのまま動作を確認できます。

- **Virtual Viewpoint Tour**: https://t-okazaki0805.github.io/Virtual_Viewpoint_Tour/

## 構成ファイルとステップ一覧

| ファイル | 内容 |
| --- | --- |
| `index.html` | 各ステップのデモへ移動できるトップページ |
| `code/1st_step.html` | **1st Step** — Three.js の最小構成で回転する立方体を表示 |
| `code/2nd_step.html` | **2nd Step** — 地球テクスチャ（`img/earthmap1k.jpg`）の貼り付けと光源・`OrbitControls` による操作 |
| `code/3rd_step.html` | **3rd Step** — 半透明球体と仮想視点ポイントを配置し、`Raycaster` でマウスホバーを判定 |
| `code/4th_step.html` | **4th Step** — クリックした仮想視点ポイントへカメラを滑らかに移動し、360° 見回せるプロトタイプ |

## ディレクトリ構成

```text
.
├── README.md
├── index.html
├── code/
│   ├── 1st_step.html
│   ├── 2nd_step.html
│   ├── 3rd_step.html
│   └── 4th_step.html
└── img/
    └── earthmap1k.jpg
```

## ローカルでの確認方法

ES Modules（`importmap`）およびテクスチャ画像の読み込みを行うため、ローカル HTTP サーバーを起動してブラウザで確認してください。

```bash
python3 -m http.server 8000
```

起動後、ブラウザで `http://localhost:8000/` にアクセスしてください（インターネット接続が必要です）。
