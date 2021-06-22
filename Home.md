Welcome to the board wiki!

# 開発前の準備手順
1. spring-bootのプロジェクトを作成する（サンプルアプリと同じ手順で実施）。
2. サンプリアプリのpom.xmlから「dependencies」部分をまるごとコピーして貼り付ける。プロジェクト更新を行う。
3. githubに新規プロジェクトを作成(空で作成)
4. workspaceの新規プロジェクト配下に行き、githubに記載された手順で、pushまで行う。
5. workspaceの新規プロジェクトを削除する。（物理削除）
6. eclipseのgitパースペクティブにて、githubのリポジトリを登録。プロジェクトのインポートまで行う。

※ここまでが開発前の準備手順
　
# 開発手順(初期)
1. まずは"/"でアクセスするトップページを作成する(controllerとhtml)。
2. SecurityConfigクラスを作成し、「webjars,css,js,h2-console」のセキュリティ対象外を設定する(cssやjsと同じ階層にimageを作っておくのがオススメ)。
3. SecurityConfigにて、"/"の「ログイン不要」設定を行う。
4. アンプルアプリのapplication.propertiesの中身をまるごとコピーして貼り付ける。(mybatis設定やlogging設定は、パッケージ名が入るので、新規アプリのパッケージに修正しておく)
5. application.propertiesの「spring.datasource.schema」「spring.datasource.data」で使用する「schema.sql」「data.sql」を作成する。(整理のために、databaseフォルダに入れるのをオススメする)
6. 「schema.sql」「data.sql」は空だとエラーとなるので、簡易的なテーブルCREATE文と初期データのINSERT文を記述する。(questionsテーブルなどが適しているでしょう)
7. アプリケーションを実行し、"/"にアクセスし、表示されることを確認する。
8. アプリケーションを実行し、"/h2-console"にアクセスし接続。テーブルが作成されており、データがINSERTされていることを確認する。

※ここまでが開発手順(初期)

# 開発手順(実践)
1. トップページでquestionsテーブルのレコードをすべて表示する。
2. トップページのレイアウト化を行う。(最低限 header, footer, contentに分解する。) この段階で、ある程度整頓された見た目になるようにcssの調整も行う。
3. questionの個別詳細ページを作成する。
4. ユーザー情報(usersテーブル)を作成し、ログイン機能とログアウト機能を実装する。
5. ユーザー新規会員登録機能を作成する。
6. questionを新規投稿できるようにする。→questionテーブルにも投稿者カラムが必要。
7. questionを編集できるようにする。(投稿者のみが編集できる)→questionテーブルにも投稿者カラムが必要。
8. questionに対して、コメントを書けるようにする。(コメントの表示 → コメントの登録 → (コメントの編集/削除))

# 開発手順(おまけ)
9. コメントに対して、ベストアンサーを設定できる機能を作成。
