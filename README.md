# sim-ninja

「スマホ料金、ほんとのところ」（格安SIM検証サイト）の Ninja ホームページデプロイ用リポジトリ。

- サイト名：スマホ料金、ほんとのところ（2026-12-06、キーワード調査の結果を受けてユーザー決定）
- URL：https://sumaho-ryokin.nomaki.jp/
- 構成：`site/` 以下が公開ファイル一式（トップ＋使用量別5ページ＋昼の速度＋2年総額＋無制限の条件＋落とし穴＋FAQ＋検索＋運営者情報＋プライバシー＝13ページ、sitemap.xml、robots.txt）
- デプロイ：`main` への push で GitHub Actions（`.github/workflows/deploy.yml`）が `site/` を curl FTPS で Ninja サーバーへアップロードする
- 必要な Secrets：`FTP_SERVER` / `FTP_USERNAME` / `FTP_PASSWORD`（スペース取得後に登録する。未登録の間はデプロイを実行しない）
- 正本と分割スクリプト：`~/workspace/sim-site/`（split/）
