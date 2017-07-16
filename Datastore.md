# 公式

- [データストアのクエリ  |  Cloud Datastore のドキュメント  |  Google Cloud Platform](https://cloud.google.com/datastore/docs/concepts/queries?hl=ja#datastore-array-value-inequality-range-go)
- [The datastore package  |  App Engine standard environment for Go  |  Google Cloud Platform](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#index)
- [整合性について](https://cloud.google.com/datastore/docs/articles/balancing-strong-and-eventual-consistency-with-google-cloud-datastore/?hl=ja)
- [Google Cloud Datastoreでのデータ整理の考え方](https://cloudplatform-jp.googleblog.com/2015/08/google-cloud-datastore.html)

# 有志記事

- [GAE/Go - Datastoreでの保存、取得、更新、削除 - The Round](http://knightso.hateblo.jp/entry/2014/05/19/102249)
- [GCP上のKey-Value型データベースCloud Datastore | Think IT（シンクイット）](https://thinkit.co.jp/story/2015/02/05/5594)
- [Datastore/Go のデータ設計と struct の振る舞いについて - pospomeのプログラミング日記](http://pospome.hatenablog.com/entry/2017/04/28/000625)
- [DatastoreのParentKey(AncestorQuery)の特徴と使い所（datastore when to use parentkey） - pospomeのプログラミング日記](http://pospome.hatenablog.com/entry/20161009/1475990332)
- [GAE/Go Datastoreの基本的なクエリ - The Round](http://knightso.hateblo.jp/entry/2014/05/26/103458)
- [Cloud Datastore 活用術](https://sinmetal-slide.appspot.com/2016/gaejanight0607/gaejanight0607.slide#1)
- [GAE/Goのdatastoreの挙動について - Qiita](http://qiita.com/vvakame/items/f98b5189b302cd729734)
- [Cloud Datastoreをざっくり理解する - ぺい](http://tikasan.hatenablog.com/entry/2017/07/15/202449)
- [GAE/Go Datastore特有の機能~PropertyLoadSaver~](http://knightso.hateblo.jp/entry/2014/06/04/084324)
- [GAE/Go Ancestorクエリについて](http://knightso.hateblo.jp/entry/2014/08/28/083545)
- [Go+GAE+Cloud Datastoreで簡単なREST APIを構築](http://qiita.com/silverfox/items/81769425e51f24e676d2)
- [GAE/Goの自動キャッシュ付きDatastoreライブラリGoonを使う](http://qiita.com/soundTricker/items/194d4067b0e145544b56)
- [GAE/Go トランザクション](http://knightso.hateblo.jp/entry/2014/06/02/102029)
- [（継続的に追記）Datastore/Go のデータ設計のコツ](http://pospome.hatenablog.com/entry/2017/02/05/171635)
- [DatastoreからGetした時に余計なPropertyがある場合エラーになるが無視してもいい - Qiita](http://qiita.com/vvakame/items/e017e7d955f82ddd8af1)
- [GAE Datastore について - Sojiro’s Blog](http://blog.sojiro.me/blog/2016/08/07/about-gae-datastore/)

## ソース

- [ソース検索](https://github.com/search?l=Go&q=goon.FromContext&type=Code&utf8=%E2%9C%93)
- [keima/machiasobi-tools](https://github.com/keima/machiasobi-tools)
- [lyokato/go-appengine-boilerplate](https://github.com/lyokato/go-appengine-boilerplate)
- [laco0416/lacolaco-sandbox](https://github.com/laco0416/lacolaco-sandbox)
- [Golang basics with Google Datastore](https://stevenlu.com/posts/2015/03/23/google-datastore-with-golang/)
- [goon-practice](https://github.com/raindrop-aqua/learn-go/tree/master/goon-practice)

***参考になるやつ***
- [プッシュ通知](https://github.com/Logiraptor/nemesis/blob/1c5afb99883ad50dbc5fcaf3c079730886c3f72d/gae/push.go)
- [エラーハンドリング](https://github.com/grapswiz/board-gamers-refactor/blob/master/api/src/app/shop_model.go)
- [色んな種類のプロパティ](https://github.com/info-matopush/GoodJob/blob/f1fbc10da19ea56e86e20a6f13674ea718422116/src/data/endpoint/endpoint.go)
- [クエリの投げ方](https://github.com/siocchi/etango/blob/047436825364eaa4f360587910f19cb2dbe0feec/api/db_goon.go)
- [模範回答っぽいやつ](https://github.com/sinmetal/gcpug/blob/develop/src/gcpug/pugevent.go)