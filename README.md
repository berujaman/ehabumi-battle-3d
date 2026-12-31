# エハブミ対決 3D

2Dで作ったオリジナルゲーム「エハブミ対決」を3Dにした、三人称アリーナバトルです。ブラウザで遊べます（スマホ・PC・コントローラー対応）。

遊ぶ：https://berujaman.github.io/ehabumi-battle-3d/

制作：町忍侍べるじゃマン（berujaman）／ Ver.2.0（制作日 2027-01-01）

## Ver.2.0 で変わったこと

- エハブミさん・エハブミオウガ・エハブミちゃんが新しい3Dモデルに（キャラ選択の画面で、元のキャラにも戻せます）
- 剣・黄金のドラゴン・赤い軽トラ・お寿司・木箱も新しい3Dモデルに
- 3つのステージ（天空の島・夕焼けの塔・ネオン都市）の背景を作り直し

## 中身

- `index.html` … ゲーム本体
- `js/three-r128.js` … Three.js r128 と GLTFLoader（MIT License, Copyright 2010-2021 Three.js Authors）
- `models/` … 3Dモデル
- `bgm/` … バトル曲（エハブミさん選択時 `ehabumi.mp3`、エハブミオウガ選択時 `ouga.mp3`）
- `icons/`, `manifest.webmanifest` … ホーム画面に追加したときのアイコンと設定
