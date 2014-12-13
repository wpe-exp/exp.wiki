* 本リポジトリは EXP のテーマディレクトリのみを管理
* WordPress 本体を git 管理する場合には別リポジトリにて管理
* 運用は GitHub Flow の考え方を採用する

## 運用方法
### branch 
ブランチは master, 作業用ブランチの2種類
#### メインブランチ
* master : 作業用ブランチの派生元とする
#### サポートブランチ
* 作業用ブランチ

### issue (チケット)
* 仕様・要件が確定したものから登録
* バグ報告
* 詳細はコメントにて記載
* ラベル(ここでは exp のものを挙げる)
* design, refactor, bug, hotrfix, docs, feature		

### 作業手順
* 各自ローカルリポジトリの master にチェックアウト
* `git pull` （新たに作業用ブランチを切る前に必ずリポジトリを最新化すること）
* `git checkout -b <new branch name>` (作業ブランチの派生元は必ず master とする)
* `git add <file name>` or `git add -A`
* `git commit -m “commit message”`
* `git push`
* プルリクエスト作成、マージ

#### ブランチ名の付け方
ブランチの名前は担当する issue に付与されたラベル名を冒頭につけ、かつ具体的な名前にすること

	例 : bug/reviews_size_on_menu_show
	例 : design/add_color_variables_scss

#### コミットと issue の紐付け
* 1つの issue (チケット)に対して切るブランチは1つ (1チケット1ブランチ）
* issue がクローズしたらそのブランチでは作業しない

コミットメッセージにはそのコミットがどの issue の対応をしていたのかが分かるようにするため、issue のタイトルを必ず issue 番号も含めてコピペする	

　　　　例1 : `git commit -m “#1260 TOPページ、ヘッダー、フッターの他言語対応”`
　　　　例2 : `git commit -m “#24 fixed_データ登録時にcreated_atが作成されない”`

#24 や #1260 が issue 番号で、番号をクリックすると該当する issue を見ることができる
issue 番号は数字の前に ’#’ をつけないと issue にリンクされないので忘れずに！

### プルリクエストについて
#### 手順（後に作成）
#### プルリク後のソースコードのレビュー方法
ローカルで master にチェックアウト
リモートブランチと同期
master 上で該当するブランチをマージ `git merge <branch name>`
チェック
コンフリクトがなければ、OK
コンフリクトがあった場合、解消してチェックの後コミット

## 参考

### GitHub Flow
* [https://gist.github.com/Gab-km/3705015](https://gist.github.com/Gab-km/3705015) (※ 翻訳版)
* [http://scottchacon.com/2011/08/31/github-flow.html](http://scottchacon.com/2011/08/31/github-flow.html) (※ 元記事)

### git flow
* [いまさら聞けない、成功するブランチモデルとgit-flowの基礎知識 (1/2)](http://www.atmarkit.co.jp/ait/articles/1311/18/news017.html)
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) (元記事)
* [A successful Git branching model を翻訳しました](http://keijinsonyaban.blogspot.jp/2010/10/successful-git-branching-model.html)

### デプロイメント
* [WordPress サイト制作におけるデプロイメントを考える 〜 Git とデプロイメントサービスの活用〜](http://www.slideshare.net/torumiki/20140607-wpkansai-wordpressdeployment)
