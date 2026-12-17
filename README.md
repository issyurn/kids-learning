# こどもの まなびば (kids-learning)

小さな子ども向けの教育コンテンツを、1つのリポジトリでまとめて公開するための置き場です。GitHub Pages で配信します。

## 構成

```
index.html          # アプリ一覧ページ（apps.json を読み込んで表示）
apps.json           # 一覧に載せるアプリの定義
apps/<app-id>/      # 各アプリ（それぞれ単一の index.html）
```

## アプリを追加する手順

1. `apps/<app-id>/index.html` を作る（外部ファイルに頼らない単一HTMLが前提）
2. `apps.json` に1件追加する（`id` / `title` / `emoji` / `age` / `description` / `path` / `category`）
   - `category` は `kotoba`（ことば・かず）/ `seikatsu`（せいかつ）/ `hito`（ひと・おしごと）/ `sekai`（せかい・のりもの）/ `ohanashi`（おはなし・こころ）。新しいジャンルは `index.html` の `CATS` に追加する
3. `main` に push する。1〜2分で公開される

## 方針

- 外部通信・広告・トラッキングは入れない
- 画像や音は、HTMLに内蔵するかブラウザの機能で出す
- 各アプリは `apps/<app-id>/` の中で完結させる

## プレイ回数の記録

- 各アプリで最初にタッチしたときに1回と数え、ブラウザの `localStorage`（キー `kids-learning:plays`）に保存します。3分以内の再訪は同じプレイとして数えません。
- 保存先はその端末・そのブラウザだけで、サーバーへは送りません。ポータルのカードに回数を表示します。
- 新しいアプリには、既存アプリの末尾にある「プレイ回数」のスニペットをそのまま入れてください。
