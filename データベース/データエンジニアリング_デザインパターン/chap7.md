<div class=chap7>

# データセキュリティに関するデザインパターン <!-- omit in toc -->

- データエンジニアリングはセキュリティの側面、特に**コンプライアンス**の考慮も必要になる。欧州の一般データ保護規則（GDPR：General Data Protection Regulation）やアメリカのカフィロフニア州消費者プライバシー法（CCPA：California Consumer Privacy Act）などのデータプライバシー法はデータプロバイダと顧客（データ消費者）の境界を厳密に定義している。
- 本章では、**アクセス制御**、**データ保護**、**ネットワーク接続**、について紹介する。
- 【**アクセス制御**】データセットは組織内で公開している場合に他のチームが誤って上書きしてしまったとする。この時、<u>データプロバイダやダウンストリームのコンシューマに甚大な影響が及ぶ可能性がある</u>。
- 【**データ保護**】テーブルやファイルシステム内のパスなど、データセットを置いた場所に対するアクセス権を誤って与えてしまったとしてもユーザーがデータを読み込めるとは限らない。<u>暗号化などの保護レイヤを追加で用いていればコンシューマがデータセットにアクセスするには複合化キーが必要</u>になる。
- 【**ネットワーク接続**】人間であればアプリケーションであれ、処理されたデータを読み書きするためにはデータストアに接続しなければならない。たとえば、Gitリポジトリに認証情報を保存することはデータ漏洩のリスクが高まるので明らかにいいアイデアではない。<u>認証情報は外部の安全な場所に保管すべき</u>だ。

#### 目次
- [データ削除（Data Removal）](#データ削除data-removal)
  - [パターン：垂直分割（Vertical Partitioner）](#パターン垂直分割vertical-partitioner)
  - [パターン：インプレース上書き（In-Place Overwriter）](#パターンインプレース上書きin-place-overwriter)
- [アクセス制御（Access Control）](#アクセス制御access-control)
  - [パターン：テーブルへの細粒度アクセス制御（Fine-Grained Accessor for Tables）](#パターンテーブルへの細粒度アクセス制御fine-grained-accessor-for-tables)
  - [パターン：リソースへの細粒度アクセス制御（Fine-Grained Accessor for Resources）](#パターンリソースへの細粒度アクセス制御fine-grained-accessor-for-resources)
- [データ保護（Data Protection）](#データ保護data-protection)
  - [パターン：暗号化（Encryptor）](#パターン暗号化encryptor)
  - [パターン：匿名化（Anonymizer）](#パターン匿名化anonymizer)
  - [パターン：擬似匿名化（Pseudo-Anonymizer）](#パターン擬似匿名化pseudo-anonymizer)
- [接続（Connectivity）](#接続connectivity)
  - [パターン：シークレットポインタ（Secrets Pointer）](#パターンシークレットポインタsecrets-pointer)
  - [パターン：シークレットレス接続（Secretless Connector）](#パターンシークレットレス接続secretless-connector)
- [まとめ](#まとめ)

<div style="page-break-before:always"></div>

## データ削除（Data Removal）

- CCPAやGDPRなどのデータプライバシ規則においてはいくつかの重要なコンプライアンス要件が定義されている。その中で重要なものの1つは個人データの削除要求に焦点を当てたもので、ユーザから削除要求を受けた場合、データ管理者はユーザのデータを削除しなければならない。
- 本節ではこの問題に対処する2つの実装アプローチを紹介する。

### パターン：垂直分割（Vertical Partitioner）

- データ構成やワークフローの分離を賢く行えば、非常に困難な問題でも解決できることが多い。最初のデータ削除パターンにも垂直分割パターンを用いる。

#### 問題 <!-- omit in toc -->

- 最近個人データ削除パイプラインの設計書を発表したが、重要なストレージのオーバーヘッドの指摘があった。具体的には、<font color=red>誕生日や個人IDなどの不変な属性は1度だけ保存するように</font>し、データ削除要求があった場合に削除しなければならないデータを最小化することを求められた。

#### 解決方法 <!-- omit in toc -->

- **データセットを可変部分と不変部分の2つに分割する**。このような場合は垂直分割パターンが有効だ。データエンジニアリングではデータセットを水平または垂直に分割できる。
  - 【**水平分割**】最もよく使われるのは日付に基づくパーティション分割が挙げられる。このストレージの使い方は「**8章 データストレージに関するデザインパターン**」で説明する。
  - 【**垂直分割**】列方向で分割し、分割したそれぞれの部分を異なる場所（テーブルやDB）に書き出す。垂直分割は効率的な個人データ削除パイプラインの実装に有効である。
- 手順は次の通り
  - 【**ステップ1**】分割すべきカラムと分割したレコードを結合するために使用する属性を特定する。
  - 【**ステップ2**】データ取り込みジョブに属性に基づく分割ロジックを追加する。このステップでは不変データと個別データの2つに分けて別のストレージ空間に書き出す。
- 分割を実装する最も簡単な方法は`SELECT`文、もしくはデータ処理フレームワークの持つ`SELECT`相当の属性プロジェクションを用いる方法があり、次のような効果がある。
  - 【**効果1**】異なるカラムセットを対象とした複数のクエリを発行し、結果をそれぞれ個別のデータストアに書き出すことができる。
  - 【**効果2**】<font color=red>個々のクエリに重複排除などの個別のビジネス規則を指定することができる</font>。
- 垂直分割パターンを用いると削除するデータ量が大幅に削減され、計算コストや経済的な費用を抑えることができる。また、新たなビジネス規則やデータアクセスを適用しやすい。

#### 影響 <!-- omit in toc -->

![alt text](images/7-1-1.png)

- 垂直分割パターンはデータ削除に適した性能最適化手法ではあるが、コンシューマにとっては欠点もある。
- 【**クエリの性能**】垂直分割は一種のデータ正規化を導入し、不変と可変のプロパティを分離する。これにより、書き出し容量が減るため書き出し性能は最適化されるが、<font color=red>読み出し時に毎回レコードを結合（`JOIN`）しなければならないので読み込み性能は低下する</font>。また、読み出し時にネットワーク通信が必要になる。
- 【**クエリの複雑さ**】<font color=red>データ分離することでクエリも複雑になる</font>。この問題の緩和は容易であり、例えば、ビューを作成する、**データカタログなどのドキュメントを提供する**、データリネージ（**10.3.1 データセット追跡**）を明確に公開する、などがある。
- 【**ポリグロット世界における複雑性**】ポリグロット永続化とは1つのデータセットを複数の異種ストレージ（NoSQLのDBとRDBなど）に同時に保存することであり、これはデータを読み出す側にとっては素晴らしい一方、<font color=red>データを書き出す側にとっては複数のストレージシステムに対してこのデータの垂直分割を適用する必要がある</font>。
- 【**未加工データ**】未加工の（分割されていない）データをしばらくの間保持する必要がある場合、データ削除に対応するために補完的な解決方法が必要になる。分割されていないデータの保持期間を短くすることでデータ削除要求の許容遅延時間を満たすことができるなら、それが一番簡単な解決方法だ。しかし、それはバックフィルで利用するデータの可用性を低下させる可能性がある。

#### 例 <!-- omit in toc -->

- 垂直分割パターンをApache Kafka、Apache Spark、Delta Lakeを用いて実装する方法を見ていく。まず受信レコードを分割するジョブを考える。
- 【**例7-1：カラムベースの分割**】訪問データセットからユーザ情報を削除し、ユーザコンテキスト（`context`）のユーザ情報（`user`）を削除して変換する。
  ```python
  def split_visit_attributes(visits_to_save: DataFrame, batch_number: int):
    visits_to_save.persist()
    visits_without_user_context = (visits_to_save
      .filter('user_id IS NOT NULL AND context.user.login IS NOT NULL')
      .withColumh('context', F.col('context').dropFields('user'))
      .select(F.col('visit_id').alias('key'), F.to_json(F.struct('*')).alias('value'))
    )
    user_context_to_save = (visits_without_user_context
      .selectExpr('context.user.*', 'user_id')
      .select(F.col('user_id').alias('key'), F.to_json(F.struct('*')).alias('value'))
    )
    visits_to_save.unpersist()
  ```
- 次に分割されたユーザコンテキストをマージ（`merge`）して重複排除を行い、Delta Lakeテーブルに変換する。
- 【**例7-2：重複排除（deduplicate）とDelta Lakeテーブルへの変換**】
  ```python
  def save_most_recent_user_context(context_to_save: DataFrame, batch_number: int):
    deduplicated_context = context_to_save.dropDuplicates(['user_id']).alias('new')

    current_table = DeltaTable.forPath(spark_session, get_delta_users_table_dir())
    current_talbe.alias('current')
      .merge(deduplicated_context, 'current.user_id = new.user_id')
      .whenMatchedUpdateAll().whenNotMatchedInsertAll()
      .execute()
  ```
- 例7-1,2でデータ削除の準備が完了したため、次にデータ削除処理を行う。
- 【**例7-3：テーブル削除**】Delta Lakeテーブルにdeleteを用いる。このとき、<font color=red>追加で保持期間を超えた削除済みユーザのファイル削除（VACUUM操作）も必要</font>になる。そうしないと、<u>テーブルの旧バージョンからユーザデータを取り出すことができてしまう</u>。
  ```python
  user_id_to_delete = '140665101097856_0316986e-9e7c-448f-9aac-5727dde96537'
  user_table = DeltaTable.forPath(spark_session, get_delta_users_table_dir())
  users_table.delete(f'user_id="{user_id_to_delete}"')
  ```

<div style="page-break-before:always"></div>

### パターン：インプレース上書き（In-Place Overwriter）

![alt text](images/7-1-2.png)

- 垂直分割パターンは新しいプロジェクトを開始するときや、既存のワークロードをマイグレート（`migrate`）するための時間と計算資源が潤沢にある場合には素晴らしい。しかし、<font color=red>時間や計算資源がない場合には古くて確実な「上書き」を使うしかない</font>。

#### 問題 <!-- omit in toc -->

- 何TBものデータが時間に基づく水平分割で保存されているレガシーシステムが社内で広く使われているが、<font color=red>もともと個人データ管理戦略は定義されていなかった</font>。
- このレガシーシステムは政府が策定した新しい個人情報保護規制に従う必要があり、そのうちの1つは<font color=red>ユーザ要求に応じて個人データを削除すること</font>である。

#### 解決方法 <!-- omit in toc -->

- アーキテクチャの現状とリファクタリングするにはリソースが不足していることから**インプレース上書きパターン**を適用するしかない。実装はデータストレージ技術に大きく依存し、データストアがネイティブにインプレースオペレーションをサポートしている場合、<font color=red>実装は`WHERE`条件で削除する対象を指定して`DELETE`文を実行すればいい</font>。
- データ削除後はデータクリーニング操作が必要になる可能性がある。特にApache IcebergやDelta Lakeのようなオープンテーブルフォーマットでは誤操作に備えて、以前のデータセットバージョンに戻す「**タイムトラベル機能**」を提供している場合が多い。
- ここで、オープンテーブルフォーマットにおける削除管理は2つある。まず、プロデューサ側で処理する場合、<font color=red>読み込み時に「削除レコード」を小さなサイドファイルに書き出し、フットプリント（実行時のメモリ消費量）を減らす方法</font>がある。次に、コンシューマ側で処理する場合、<font color=red>削除されていないファイルから不要なデータを指定する方法</font>がある。
- ネイティブな削除機能がサポートされていないストレージ、例えば<u>JSONやCSVなどの生ファイル形式を使用している場合には削除機能をシミュレートしなければならない</u>。具体的には<font color=red>既存データをフィルタリングされたデータセットで置き換える処理</font>であり、計算負荷の高い操作になる。
```mermaid
---
title: データセットの置き換えフロー
---
flowchart LR
  json_raw_db[(JSON公開<br>データセット)]
  delete_job(データ削除<br>ジョブ)
  staging[(ステージング<br>領域)]
  data_promote_job(データ昇格<br>ジョブ)
  json_filtered_db[(JSON公開<br>データセット)]

  json_raw_db --> delete_job --> staging --> data_promote_job --> json_filtered_db
```
- ここで、データは法的な猶予期間内にいつか（自動的に）削除されるため、<u>データ保持期間がデータ削除措置の猶予期間よりも短ければ</u>、これをデータ削除コンパクション戦略として検討してもいい。ただ、最終的な解決方法として検討する場合はCDOや法務に確認すべきである。

#### 影響 <!-- omit in toc -->

- ここまで読めば、すでに問題はわかったことだろう。<u>インプレース上書きパターンは多くの読み込みと書き出し操作を行う</u>。
- 【**I/Oオーバーヘッド**】ファイル読み出し→上書きは深刻なI/Oオーバーヘッド（手間）を発生させ、スループット（作業量）も増加する。フィルタ条件に関係のないファイルの読み込みをスキップできるデータストレージレイヤを使用していれば、このオーバーヘッドを小さくすることができる。例えば、Apache Parquetや、Apache Parquetを用いるDelta LakeやApache Icebergなどのオープンテーブルフォーマットがこれに該当する。Apache Parquetには各データブロックのレコードに関する統計情報を保存するメタデータレイヤがある。クエリエンジンがこの統計情報を分析し、あるデータブロックに削除されたユーザに一致するレコードがないことを確認できるなら、コストのかかるデータprettierの読み込みをスキップできる。
- 【**コスト**】インプレース上書きパターンは全てのデータを読み込む必要があるので、<font color=red>「垂直分割パターン」よりも<b>コストがかかる</b></font>。例えば、2,000レコード中の1つに削除すべきレコードがあった場合、垂直分割では1レコードだけ読み出して削除すれば良いが、インプレース上書きパターンでは2,000レコードを読み書きしなければならない。この影響を軽減するためにデータ削除リクエストをグループ化し、リクエストグループに対してパイプラインを実行することも考えられる。

<div style="page-break-before:always"></div>

#### 例 <!-- omit in toc -->

- インプレース上書きパターンの複雑さを理解するために、Apache Sparkを使ってDeltaほうでLakeとJSONファイル形式のレコードを削除する方法を見る。
- 【**例7-5：Apache Sparkジョブを用いた特定ユーザを含むJSON形式のレコード削除**】
  ```python
  # user_id取得
  input_raw_data = spark_session.read.text(get_input_table_dir())
  df_w_user_column = input_raw_data.withColumn('user', F.from_json('value', 'user_id STRING'))

  # userレコード
  user_id = '1339621130423168_029fba78-15dc-4944-9f65-00636566f75b'
  to_save = df_w_user_column.filter(f'user.user_id != "{user_id}"').select('value')
  to_save.write.mode('overwrite').format('text').save(get_staging_table_dir())
  ```
- 例7-5の注意点は3つある。
  - 【**1つ目の注意点**】データセットを変更したくないのでテキストAPI（最もシンプルなAPI）を使っている
  - 【**2つ目の注意点**】メモリを節約するためにフィルタ（`filter`）で属性（ここでは`user_id`）だけを抽出していること
  - 【**3つ目の注意点**】ライタはまずデータセットをステージング領域に生成してから、ファイル名変更操作を用いて最終出力に昇格させる。
- 【**例7-6：AWS CLIを用いたデータセットの公開**】
  ```bash
  aws s3 rm ${BUCKET}/output --recursive # 公開データセット削除
  aws s3 mv ${BUCKET}/staging ${BUCKET}/output --recursive # ステージング領域のデータセットを公開
  ```
- 【**補足：ロールバック不能**】ステージングを用いたアプローチについて、データ削除作業にバグがあり、再実行することになったとする。この場合、元のデータセットはすでに上書き（処理が正常終了）してしまっているので使えない。<font color=red>この問題を軽減するには「**4.4.1 プロキシパターン**」を用いるか、インフラレベルでのデータ分割（バージョンニング、タイムトラベル機能）を有効にするといい</font>。

<div style="page-break-before:always"></div>

## アクセス制御（Access Control）

- コンプライアンスを遵守するだけでなく、<font color=red>許可されたユーザーだけにデータの最も重要な部分にアクセスを許したい</font>。個人データを機密に保つことは非常に重要だが、データそのものが最大の競争資産である。

### パターン：テーブルへの細粒度アクセス制御（Fine-Grained Accessor for Tables）

- 最初のパターンはユーザやグループを作成し、特定のテーブルにアクセス権限を割り当てるような古典的な分析の世界に適している。実はテーブル単位よりも細かいアクセス制御が可能だ。

#### 問題 <!-- omit in toc -->

- HDFS（ストレージ）やHive（DWH）上で動作していたワークロードをクラウドDWHに移行したので、安全なアクセスポリシーを実装しなければならない。要件の一部は比較的簡単に満たすことができた。
- 新しいDWHにも古典的なユーザーの概念があり、ユーザグループを使ってテーブルへのアクセスを制御できる。しかし、利害関係者からの追加の要求があった。<font color=red>あるテーブルのアクセス権限を持っているユーザであっても、すべてのカラムとレコードを読み込む権限を与えないようにしたい</font>、というのだ。このような細粒度の資源に対しても<b>認可</b>機構を実装しなければならない。

#### 解決方法 <!-- omit in toc -->

<img src="images/7-2-1.png" width=90%>

- **テーブルへの細粒度アクセス制御パターン**を用いて低レベルのデータアクセスの問題を解決することができる。
  - 【**1つ目の解決方法**】`GRANT`を用いたカラムベースのアクセス制御
  - 【**2つ目の解決方法**】データカタログのポリシータグ用いた細粒度読み出しロール割り当てによるアクセス制御
  - 【**3つ目の解決方法**】データマスキング関数を用いたアクセスポリシーに従ったアクセス制御
- カラムベースのアクセスに関しては`GRANT`を用いた実装が最も容易だ。`GRANT`を用いると認可されたアクションのスコープを定義することができる。これはAmazon RedshiftとPostgreSQLでサポートされている。
- 【**例7-7：2つのカラムだけ読み込み許可する**】`col_A`と`col_B`だけを許可
  ```sql
  GRANT SELECT(col_A, col_B) ON my_table TO some_user;
  ```
- カラムレベルアクセス制御を実装するもう一つの方法はデータカタログを用いてタグをカラムに設定する方法だ。このパターンをGCP BigQueryで使用する際には、この方法を用いる。
  1. Data Catalogでポリシータグを作成し、テーブルの保護対象カラムにそのタグを設定する。
  2. 各ポリシータグに対して細粒度読み出しロールを割り当てる。
  3. 認可されたユーザーに保護されたテーブルにアクセスする権限を付与することができる。
- もう一つ、データマスキング関数を用いた実装方法がある。ユーザーは保護されたカラムを見ることができるが、ユーザーがそのカラムにアクセスする権限がない場合、そのカラムのコンテンツは隠される。これはDatabricks with Unity CatalogおよびSnowflakeで絡むレベルのアクセスポリシーを実装する方法だ。
- 【**例7-8：所属グループに応じてカラムをマスクする**】ユーザーがエンジニアグループに所属していればカラムを表示する。
  ```sql
  CREATE FUNCTION ip_mask(ip STRING)
    RETURN CASE WHEN is_member('engineers') THEN ip ELSE '.' END;
  CREATE TABLE visits (visit_id STRING, ip STRING MASK ip_mask);
  ```
- カラムレベル（列方向）のセキュリティでは細かいレベルのアクセス保護は完全にはできないが、レコードレベル（行方向）のセキュリティを組み合わせることで完全なものにすることができる。レコードレベルのアプローチは多くの場合、動的な関数を用いて実行されるクエリにその場で`WHERE`条件を追加する。
- 【**例7-9：ビュー（`VIEW`）を用いたレコードレベルのアクセス制御**】現在のログインアカウントのレコード情報のみ取得
  ```sql
  CREATE VIEW users_blogs AS
  SELECT ... FROM blogs WHERE table.blog_author = current_user
  ```

#### 影響 <!-- omit in toc -->

<img src="images/7-2-1-2.png" width=95%>

- この機能はDBでネイティブにサポートされているので、これまで見てきた他のパターンに比べて欠点は少ない。
- 【**レコードレベルのセキュリティの限界**】<font color=red>レコードレベルセキュリティ実装のほとんどは接続セッションから直接取得できる属性による制限しか実装できない</font>。使用できる属性は<u>ユーザー名、ユーザーグループ、IPなど</u>である。
- 【**データ型**】カラムが入れ子構造の複雑な型を持つ場合、単純なカラムベースのアクセス戦略を適用できない場合がある。カラムに基づく権限はカラムを参照するので、入れ子になった属性にこの方法を適用するには、①入れ子構造を解除して別テーブルとして公開するか、②**8.3.2 データセット実体化パターン**を使用する。
- 【**クエリのオーバーヘッド**】レコード/カラムレベルのセキュリティ保護は保護されたテーブルに対して実行されるクエリに動的に追加されるSQL関数として表現される場合が多い。オーバーヘッドによって予期せぬ遅延が発生する場合は「**8.3.2 データセット実体化パターン**」を使用することで軽減できる。具体的には、ユーザまたはグループが読み込みを許可されているデータのみを持つ専用のテーブル（`TABLE`）またはビュー（`VIEW`）を作成する。ただし、データセット実体化パターンでも制限や問題があり、「**データの重複**」や「**アクセスグループに対するガバナンス**」の2つがある。

<div style="page-break-before:always"></div>

#### 例 <!-- omit in toc -->

- PostgreSQLは素晴らしいOSSのDBで絡むレベルとレコードレベルの両方のアクセスポリシーをサポートする。
- 【**例7-10：カラムレベルでのアクセス制御**】`dedp`スキーマの`users`テーブルにおいて、`user_a`がアクセス可能なカラムを制限する。
  ```sql
  GRANT SELECT(id, login, registered_datetime) ON dedp.users TO user_a;
  ```
- 【**例7-11：レコードレベルでのアクセス制御**】`dedp`スキーマの`users`テーブルは`login=current_user`の条件に一致するレコードのみにアクセスできるポリシーを作成する。
  ```sql
  ALTER TABLE dedp.users ENABLE ROW LEVEL SECURITY; -- RLS設定
  CREATE POLICY user_row_access ON dedp.users USING (login = current_user); 
  ```
- PostgreSQLの他にも、NoSQL DBである`AWS DynamoDB`はレコードレベルアクセスをサポートする。
- 【**例7-12：`DynamoDB`における`IAM`アクセスポリシー**】`IAM（Identity and Access Management）`ポリシーを用いてレコードアクセスポリシーを実装
  ```json
  {
    "Statement":[{
      "Sid": ...,
      "Effect": "Allow",
      "Action": [...],
      "Resource": ["arn:aws:dynamodb:us-west-1:123456789012:table/users"],
      "Condition":{
        "ForAllValues:StringEquals":{
          "dynamodb:LeadingKeys":["${www.amazon.com:user_id}"]
        }
      }
    }]
  }
  ```
- 例7-12において、DynamoDBの`Condition`ではdynamodb:LeadingKeys」を使用しており、各ユーザは自分の`user_id`値（`${www.amazon.com:user_id}`）で始まるレコードのみを読むことができる。

<div style="page-break-before:always"></div>

### パターン：リソースへの細粒度アクセス制御（Fine-Grained Accessor for Resources）

- アクセス制御に基づくパターンはテーブルベースのデータセットに関してはうまく機能するが、データストアはDBだけではない。多くのデータエンジニアはクラウドプロバイダによって完全に管理されたデータストアを使用している。このパターンはこれらのクラウドベースのデータストアに適用できる。

#### 問題 <!-- omit in toc -->

- セキュリティ監査で<font color=red>クラウドアカウントに対して過度に広範なパーミッションが付与されている</font>ことが見つかった。発見された危険性の1つは、1つのデータ処理ジョブがオブジェクトストアで利用可能なすべてのデータセットを上書きできることであった。
- 監査人は「**最小権限の原則**」と呼ばれるセキュリティのベストプラクティスを提示した。これにより、システムの各コンポーネントに必要最低限の権限のみを与え、データ処理ジョブが実際に作業に用いるデータセットしか操作できないようにできる。<font color=red>本節ではクラウドプロバイダ上で最小権限の原則を実装する方法を探す</font>。

#### 解決方法 <!-- omit in toc -->

<img src="images/7-2-2.png" width=95%>

- すべての主要なクラウドプロバイダ（AWS、Azure、GCPなど）にはリソースの細粒度アクセス制御パターンの基盤となる最小権限の原則を実装する方法が用意されている。リソースへのアクセス制御に関して2つの戦略がありうる。
- 【**リソースへのアクセス制御戦略1：<font color=red>リソースベース</font>**】直接アクセス可能なスコープを定義するからだ。例えば、GCP上のGCSバケットへのアクセス制御を以下に示す。
  ```terraform
  # Terraform GCS用IAMポリシー
  data "google_iam_policy" "admin_access" {
    binding {
      role = "roles/storage.admin"
      members = ["user:admingcs@waitingforcode.com",]}
  }
  resource "google_storage_bucket_iam_policy" "policy" {
    bucket = google_storage_bucket.default.name
    policy_data = data.google_iam_policy.admin_access.policy_data
  }
  ```
- 【**リソースへのアクセス制御戦略2：<font color=red>アイデンティティ</font>**】アイデンティティ（人間やアプリケーションユーザ）に対して直接定義する。AWSではこの手法をIAMロールで実装できる。
  ```terraform
  # TerraformでAW Kinesisデータストリームに読み込みと書き出しを行う
  data "aws_iam_policy_document" "emr_assume_role" {
    statement {
      effect = "Allow"
      principals {
        type        = "Service"
        identifiers = ["elasticmapreduce.amazonaws.com"]
      }
      actions = ["sts:AssumeRole"]
    }
  }
  resource "aws_iam_role" "job_role" {
    name               = "visits-processor-role"
    assume_role_policy = data.aws_iam_policy_document.emr_assume_role.json
  }
  resource "aws_iam_policy" "visits_read_writer_policy" {
    name   = "visits_rw"
    policy = jsonencode({
      Version = "2012-10-17"
      Statement = [{
        Action = ["kinesis:Get*", "kinesis:Describe*", "kinesis:List*", "kinesis:Put*"]
        Effect = "Allow"
        Resource = ["arn:aws:kinesis:us-east-1:1234567890:streams/visits"]
      }]
    })
  }
  ```
- 以上のように、アクセス制御が**①各リソースに課される**か、**②各ユーザに課される**か、もしくは**③その組合せ**のアプローチがある。細粒度権限は多くの場合柔軟に設定することができる（が、これが複雑さのデメリットにつながる）。特定のリソース、ある接頭辞で始まる一連のリソース、さらには実行時の条件（ユーザIDやIPアドレスなど）で絞り込んだリソースを対象にすることができる。
- 【**例7-15：タグベースのアクセスポリシー**】インフラの最も低いレベルでアクセス制御。
  ```json
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:PutObject",
    "Resource": "*",
    "Condition": {
      "ForAllValues: StringEquals": {"aws:TagKeys": ["${www.amazon.com:user_id}"]}
    }
  }]
  ```

#### 影響 <!-- omit in toc -->

- アクセスポリシーの定義は技術的には難しくはない。コードとしてのインフラ（IaC：Infrastracture as Code）ツールやカスタムスクリプトを用いれば良い。だからと言って副作用が伴わないわけではない。
- 【**厳密すぎるセキュリティによるトレードオフ**】セキュリティの経験則として**最小権限の原則**（$\text{Least Privilege Principle}$）がある。これは、個々のユーザもしくはユーザグループに、その時点で必要なリソースにのみアクセスする権限を与える。素晴らしい原則である一方で、<font color=red>小さなアクセスポリシー定義が大量に作成されてしまい、複雑な環境では維持が困難になるという問題が発生する</font>。<u>リソース管理しやすいサイズに抑えるにはワイルドカードを用いたアクセス制御をするといい</u>。つまり、`visits*`のような対象リソースのプレフィックス（接頭辞）を指定する。ただし、将来作成されるすべての`visits`で始まるリソースにアクセスする権限が付与されるため、**セキュリティ部門と話し合うべきだ**。
- 【**複雑さ**】同じプロジェクトでリソースベースとIDベースの両方のアプローチを使用すると、意図せずにシステムの複雑性を増大させてしまう。<font color=red>可能な限り、（リソースベースかIDベースの）どちらか1つを選ぶべきであり、より多くのユースケースをカバーできる方を選ぶといい</font>。
- 【**クォータ**】他のクラウド上のリソースと同様にアクセスポリシーにも制限がある。例えば、AWS IAMサービスではデフォルトで許可されるカスタムポリシー数の上限は1,500である。GCP IAMではプロジェクトごとにカスタムロールに上限300個の制限がある。ただし、制限には緩和可能なものもありクラウドプロバイダにリクエストすることで上限値を大きくすることができる。

<div style="page-break-before:always"></div>

#### 例 <!-- omit in toc -->

- リソースへの細粒度アクセス制御パターンを理解するためにS3バケットからデータを読み込むときの挙動を見る。
- 【**例7-16：**】テスト対象のバケットにアクセスできない場合には


<div style="page-break-before:always"></div>

## データ保護（Data Protection）

- 

### パターン：暗号化（Encryptor）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：匿名化（Anonymizer）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：擬似匿名化（Pseudo-Anonymizer）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

<div style="page-break-before:always"></div>

## 接続（Connectivity）

- 

### パターン：シークレットポインタ（Secrets Pointer）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：シークレットレス接続（Secretless Connector）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

## まとめ

- 

</div>