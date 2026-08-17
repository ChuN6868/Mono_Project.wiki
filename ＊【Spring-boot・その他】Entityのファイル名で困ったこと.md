[SpringBoot目次](https://github.com/ChuN6868/Mono_Project/wiki/%E3%80%90Spring-boot%E3%80%91%E7%9B%AE%E6%AC%A1)

---

* 前提として、Entity.javaのファイルは<テーブル名>Entity.javaで命名するとする。
* Entityのファイルを各APIごとの複数のフォルダで作成してしまうと、いずれ使用するテーブルが重複し同名のclass名（Entity名）が発生し、ビルドエラーとなる
* 各APIごとのフォルダ内に作ってしまうからこうなるので、Entity関連は共通のどこかのフォルダにまとめておくのが良い気がする。
* Angularのフォルダ構造のベストプラクティスのように、Spring bootの構造のベストプラクティスもAIにまとめさせたい。