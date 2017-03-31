# API設計


[Swagger APIドキュメント](https://app.swaggerhub.com/api/tikasan/eventory/2.1)

## HTTP ステータスコード(eventoryにおいての認識)

### 200 OK
GET, PUT, PATCH, DELETE リクエストが成功した場合に応答。もしくは、POST リクエストが結果的に何もリソースを作らなかった場合に応答。

### 304 Not Modified
HTTP キャッシュが有効な場合に応答

### 400 Bad Request
パース不可能なリクエストボディが来た場合に応答

### 401 Unauthorized
認証がされていない、もしくは不正なトークンの場合に応答

### 403 Forbidden
認証はされているが、認可されていないリソースへのリクエストに応答

### 404 Not Found
存在しないリソースへのリクエストに応答

### 500 Internal Error
サーバー側で問題が発生した。 

## 全てのリクエスト共通（仮ユーザー作成後）

### リクエストヘッダ

以下をヘッダに含めてリクエストを投げる

```
X-Auth-Token = AuthToken
```

curlコマンドの例

```
curl -i \
    -H "X-Authorization: az31e85g219491271529068e996f763d2924fbfw947211ffa8c4daafa5ce23b5" \
    "http:/eventory/api/v2/events?q=イベント&sort=desc"
```

足りない項目があると、401 Unauthorizedが返ってきます。

## ユーザー認証

### 仮ユーザー作成フロー


/users/tmpへリクエストを投げる  
↓  
返ってくるtokenを端末に保存する。(keychainのようなものに)  
今後のやり取りは、そのtokenをHeaderに含めることでユーザーを識別する。

### 正規ユーザー登録フロー

/users/new  
↓  
メールからユーザIDを一意に発見し、そのユーザーの持っている端末のidentifierをチェックして、既に登録済みの端末なら、新規Tokenを発行せずに、処理が完了したことだけを通知する。  

### 端末間の共有

/users/new  
↓  
メールからユーザIDを一意に発見し、そのユーザーの持っている端末のidentifierをチェックして、もし同じidentifierがなければ、新規にTokenを発行して返す。

#### SNS Authで欲しい情報
主に使用しているメールアドレス（現時点では複数メールアドレスは許容しない）


## 参考文献

- [翻訳: WebAPI 設計のベストプラクティス - Qiita](http://qiita.com/mserizawa/items/b833e407d89abd21ee72)
- [Web API 設計のベストプラクティス集 "Web API Design - Crafting Interfaces that Developers Love" - フリーフォーム フリークアウト](http://d.hatena.ne.jp/cou929_la/20130121/1358776754)
- [「WebAPI 設計のベストプラクティス」に対する所感 - Qiita](http://qiita.com/ryo88c/items/0a3c7861015861026e00)
- [GoogleのWebAPI設計とWebAPI設計のベストプラクティスを比較してみる - Qiita](http://qiita.com/howdy39/items/3b2b14ce73ec44c54f7b)