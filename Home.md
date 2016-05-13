##データベースはどれが良いか？

センサーデータ収集にはCassandraの方が使い勝手が良いと思った。

cqlshの使い勝手が良い。センサーデータを時系列にソートして、分かりやすく表示してくれる。

mongoはnodeベースのCLIを提供するが、どうも、使い勝手が悪い。私とは相性悪し。

APIまわりはSQLライクな方が良さそう。CassandraはSQLライクなCQLを提供。

クラウドにデータベースを配備する場合には、性能面とスケーラビリティーの面でもCassandraの方が良さそう。

AWSだってセンサーデータ集種用にはDynamoDBを提供している。

[参考] http://dev.classmethod.jp/cloud/apache-cassandra-and-amazon-dynamodb-compare/

DynamoDBに比べCassandraはTTL機能ありのところが良い。TTL機能は必須！

MongoDBもTTL機能を提供するが、Cassandraの方がTTL機能の取扱容易。

Cassandraの難点は、これをうまく運用できるエンジニアが少ない事。
