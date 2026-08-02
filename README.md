# 物理学と数学のノート

物理学・数学について学んだことを記録していく個人サイトです。素のHTML/CSSのみで作られていて、
ビルドツールは不要です。ファイルを編集してGitHubにアップロードするだけで公開できます。

## フォルダ構成

```
index.html                    トップページ
subjects/physics.html         物理学のトピック一覧
subjects/math.html            数学のトピック一覧
notes/xxxxx.html              個別のノート本体(1トピック=1ファイル)
templates/note-template.html  新しいノートを作るときにコピーするひな形
css/style.css                 全ページ共通のデザイン
```

## GitHub Pagesで公開する手順(初めての方向け)

コマンド操作は一切使わず、すべてブラウザだけで完結する方法です。

1. **GitHubアカウントを作る**(すでにお持ちなら不要)
   https://github.com で登録します。

2. **新しいリポジトリを作る**
   - 右上の「+」→「New repository」
   - Repository name は好きな名前でOK(例: `physics-math-notes`)
   - 「Public」を選ぶ
   - そのまま「Create repository」

3. **このフォルダの中身をアップロードする**
   - 作成したリポジトリのページで「Add file」→「Upload files」をクリック
   - このフォルダの中身(index.html, css, subjects, notes, templates, README.md)を
     **フォルダごとドラッグ&ドロップ**する
   - 下の方にある「Commit changes」を押す

4. **GitHub Pagesを有効にする**
   - リポジトリの「Settings」タブを開く
   - 左メニューの「Pages」をクリック
   - 「Build and deployment」→「Source」で **Deploy from a branch** を選択
   - 「Branch」を **main** / **/(root)** にして「Save」

5. **数分待ってからアクセスする**
   - 少し待つと、Pages画面に
     `https://あなたのユーザー名.github.io/リポジトリ名/`
     というURLが表示されるので、そこにアクセスすれば公開されています。

## 新しいノートを追加する方法

1. `templates/note-template.html` をコピーして、`notes/` フォルダの中に
   わかりやすいファイル名で置く(例: `physics-momentum-conservation.html`)。
2. コピーしたファイルの中の【ここにタイトル】や【YYYY-MM-DD】などを書き換える。
3. パンくずリストと最下部のリンクを、物理学のノートなら `physics.html`、
   数学のノートなら `math.html` に合わせて直す(テンプレート内にコメントで案内あり)。
4. `subjects/physics.html` または `subjects/math.html` を開き、
   `<ul class="topic-list">` の中に新しい `<li>` をひとつ追加して、
   新しく作ったノートへのリンクを書く。
5. 変更したファイルをGitHubにアップロードし直す(同じ「Add file」→「Upload files」でOK。
   既存ファイルは上書きされます)。

数式は `$ ... $`(文中の数式)と、`eq-block` の中の `$$ ... $$`(独立した数式)で書けます。
表示にはMathJaxを使っているので、ページを開くと自動でレンダリングされます。

## 慣れてきたら

- Gitコマンドを使えるようになると、`git add` → `git commit` → `git push` で
  もっと速く更新できるようになります。
- ノートの数が増えてきたら、トピック一覧を自動生成する仕組み(Jekyllなど)への
  移行も検討できますが、最初はこのシンプルな構成で十分です。
