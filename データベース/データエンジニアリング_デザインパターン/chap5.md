<div class=chap5>

# データの価値に関するデザインパターン <!-- omit in toc -->

- 

#### 目次
- [データリッチ化（Data Enrichment）](#データリッチ化data-enrichment)
  - [パターン：静的ジョイン（Static Joiner）](#パターン静的ジョインstatic-joiner)
  - [パターン：動的ジョイン（Dynamic Joiner）](#パターン動的ジョインdynamic-joiner)
- [データ装飾（Data Decoration）](#データ装飾data-decoration)
  - [パターン：ラッパ（Wrapper）](#パターンラッパwrapper)
  - [パターン：メタデータ装飾（Metadata Decorator）](#パターンメタデータ装飾metadata-decorator)
- [データ集約（Data Aggregation）](#データ集約data-aggregation)
  - [パターン：分散集約（Distributed Aggregator）](#パターン分散集約distributed-aggregator)
  - [パターン：ローカル集約（Local Aggregator）](#パターンローカル集約local-aggregator)
- [セッション分割（Sessionization）](#セッション分割sessionization)
  - [パターン：インクリメンタルセッション分割（Incremental Sessionizer）](#パターンインクリメンタルセッション分割incremental-sessionizer)
  - [パターン：ステートフルセッション分割（Stateful Sessionizer）](#パターンステートフルセッション分割stateful-sessionizer)
- [データの順序（Data Oodering）](#データの順序data-oodering)
  - [パターン：瓶パック順序付け（Bin Pack Orderer）](#パターン瓶パック順序付けbin-pack-orderer)
  - [パターン：FIFO順序付け（FIFO Orderer）](#パターンfifo順序付けfifo-orderer)
- [まとめ](#まとめ)

<div style="page-break-before:always"></div>

## データリッチ化（Data Enrichment）

- 

### パターン：静的ジョイン（Static Joiner）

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

### パターン：動的ジョイン（Dynamic Joiner）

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

## データ装飾（Data Decoration）

<img src="images/5-1.png" width=95%>

- データは未加工であったり、構造化されていなかったりするため、データが最終的な形になっていることはほとんどない。データを理解し、把握しやすくするためにデータ装飾を行う。

### パターン：ラッパ（Wrapper）

<img src="images/5-2-1-1.png" width=90%>

- ソフトウェア工学ではオブジェクトにふるまいや属性を追加することを「ラップ（wrap）」と呼ぶ。この言葉はデータの世界でも用いられる。<font color=red>ラップすることでレコードの元の部分と変換された部分を分離することができる</font>。

#### 問題 <!-- omit in toc -->

- 訪問データを処理するストリーミングレイヤを考える。<font color=red>訪問イベントはさまざまなデータプロバイダで発生するので、それぞれ出力スキーマが異なる</font>。
- 下流のコンシューマが簡単に処理できるように異なるフィールドを抽出し、一箇所にまとめるジョブを書く必要がある。ここで必要なのは<font color=red>処理ロジックを単純化するために計算した値を元の値から明確に分離しつつ、デバッグのために元の構造も維持すること</font>である。

#### 解決方法 <!-- omit in toc -->

- <u>元のレコードに手を加えないという条件</u>によって変換のスコープが狭くなる。元の値が失われてしまうため、単純にレコードを解析して新しい構造を生成することはできない。
- **ラッパーパターン**では元の値を高レベルでラップする。具体的には、<font color=red><u>入力データそのものから新たに値を計算</u>したり、<u>処理時間やバージョンなどの実行コンテキスト</u>から得たりする</font>。
- ラッパーパターンはApache Avro、Protobuf、JSONなどの形式以外にテーブルなどの構造化形式でも使用できる。この場合には、必要に応じて元のデータとジョイン（`JOIN`）して別テーブルとして実装したり、元テーブルにカラムを追加して実装することもできる。
- 上図の**実装1〜3**は非正規化アプローチを使用しており、読み込みが高速になる可能性がある。一方で、**実装4**は正規化アプローチである。この方法は読み出しが遅くなる場合があるが、データセットを論理的に分離する必要がある場合や元の構造を変更できない場合に適している。

#### 影響 <!-- omit in toc -->

- 論理的、物理的に分離することでデータセットに深刻な影響が発生する場合がある。多くの場合はストレージのフットプリント（占有領域）が問題になる。
- 【**ドメイン分割**】ラッパーパターンは<font color=red>与えられたドメイン属性を「<b>①生データ</b>」と「<b>②ラップされたデータ</b>」の2つに分割するため、論理的な帰結として1つのドメインが分割されてしまう</font>。そのため、コンシューマはデータがこの2種類にあることを認識しておく必要がある。この時の<u>1つの管理方針として、ラップされたデータは1章で示したシルバーレイヤに属するデータのように扱い、ユーザの混乱を避けるためにユーザに公開しない方法もある</u>。
- 【**サイズ**】<font color=red>ラッパーパターンを使うと全体のサイズとネットワークトラフィックに影響が発生</font>する。もしデータストレージ形式がデータソースのプロジェクション（投影）をサポートしていれば、制限を緩和することができる。この機能を使って興味のあるカラムを選択し、物理的にそのカラムだけにアクセスするようにデータソースに要求することができる。<u>この方法はDWH（RedshiftやBigQuery）などのカラム型データストレージ（列指向DB）を使用するシステムでは広く用いられる</u>。

#### 例 <!-- omit in toc -->

- <font color=red>ラッパーパターンはビジネス関連の属性にも技術関連の属性にも使用できる</font>。後者には実行コンテキストのメタデータ値、例えばジョブバージョンや実行時間などがある。これらの情報は実行時に問題が発生した際のデバッグ情報として使用できる。
- 【**例5-7：Apache Sparkにおけるカラム追加**】メタデータのラップ処理
  ```python
  # 技術的コンテキストの生成
  visits_w_processing_context = visits
    .withColumn('processing_context', F.struct(
      F.lit(job_version).alias('job_version'),  # メタデータ
      F.lit(batch_number).alias('batch_number') # メタデータ
    ))
  # 技術的コンテキストの書き出し
  visits_to_save = visits_w_processing_context
    .withColumn('value', F.to_json(
      F.struct(
        F.col('value').cast('string').alias('raw_data'),
        F.col('processing_context'))
    ))
  ```
- 【**例5-8：解決方法セクションの実装2**】構造体`decorated`を用いた入力レコードのリッチ化
  ```sql
  SELECT *, NAMED_STRUCT(
    'is_connected',
    CASE WHEN context.user.connected_since IS NULL
      THEN false ELSE true
    END,
    'page_referral_key', CONCAT_WS('-', page, context.referral)
  ) AS decorated -- 構造体
  FROM input_visits
  ```
- 例5-8では`NAMED_STRUCT`関数を使用している。この関数はキー1、値1、キー2、値2、...、キーn、値n、のような形で構造体を構成する便利な方法を提供する。
- 【**例5-9：解決方法セクションの実装1**】ラップされたデータをテーブルカラムとみなす。
  ```sql
  SELECT
    CASE WHEN context.user.connected_since IS NULL
      THEN false ELSE true
    END AS is_connected,
    CONCAT_WS('-', page, context.referral) AS page_referral_key,
    STRUCT(visit_id, event_time, user_id, page, context) AS raw
  FROM input_visits
  ```
- 例5-9では、計算した値を個別のテーブルカラムとして扱っている。このように、ラッパーパターンの実装方法によっては、<font color=red>計算して得られたカラムと入力カラムが全て同じレベルになっているため、エンドユーザが生の値と計算された値とを明確に区別できる工夫が必要になる</font>。

### パターン：メタデータ装飾（Metadata Decorator）

![alt text](images/5-2-2-1.png)

- **ラッパーパターンはどこでも使える**。しかし追加した値をエンドユーザに直接公開すべきではない場合、コンシューマに処理を委譲させる（混乱させる）可能性がある。
- メタデータ装飾パターンはラッパーパターンで見たものと似ているが公開範囲が異なる。<u>ラッパーはユーザに公開することになるが、メタデータはユーザに公開されることを想定していない</u>。
- エンドユーザはレコードを生成したジョブのバージョンが1でも2でも気にしない。この問題を克服するには追加レコードをデータストアのメタデータレイヤに隠せば良い。

#### 問題 <!-- omit in toc -->

- 頻繁にバージョンアップされるストリーミングジョブがある。ほぼ1週間に1度は新バージョンがリリースされる。デプロイはスムーズであるが、生成データに各バージョンが与える影響についての可視性が不足している。
- <font color=red><b>保守作業を簡素化</b>するために生成された各レコードにジョブバージョンなどの技術的なコンテキストを追加したい。しかしエンドユーザにはこの情報（ジョブバージョン）を含めたくない</font>。

#### 解決方法 <!-- omit in toc -->

<img src="images/5-2-2-2.png">

- <font color=red><b>メタデータ装飾パターン</b>はデータストアのメタデータレイヤを活用するため、実装方法はデータストアのメタデータ機能に依存する</font>。データストアが直接メタデータを扱う機能を持つなら、書き出したレコードとそれぞれのメタデータ属性とを関連づけることができる。
- 例えば、Apache Kafkaでは、各レコードに対してキーと値という属性の他にオプションのKey-Valueペアのヘッダのリストを付加することが出来る。AWS S3のようなオブジェクトストアの場合、ファイルに関連づけられたタグとしてメタデータ属性を定義することができる。
- タグが使用できないデータストアの場合、直接メタデータ装飾パターンを利用することはできない。例えば、RDBやNoSQL DBなどが該当する。このときは、データの一部としてカラムにメタデータを格納しつつエンドユーザには見せないようにする。実装例は次のとおり。
  - 「**7.2.1 テーブルへの細粒度アクセス制御**」のようにカラムにパーミッションを設定する
  - 「**8.3.2 データセット実体化パターン**」のようにエンドユーザ用のビューを作成する

#### 影響 <!-- omit in toc -->

- メタデータ装飾パターンはデータストアがサポートしているかどうかが最大の制約となる。
- 【**実装**】<font color=red>ネイティブにメタデータ機能をサポートしていない場合、このパターンは実装できない</font>。例えば、Amazon Kinesis Data Streamsはヘッダをサポートしていない。また、前述のテーブル型の場合は**①メタデータ用のカラム追加**もしくは**②メタデータ用テーブル作成**が必要であり、この作業自体がそもそも手間である。
- 【**データ**】<font color=red>メタデータレイヤに書き出せる情報の種類に技術的な制限はないが、ビジネス関連の属性をかくべきではない</font>。メタデータはデータに関するデータであり、コンシューマにとって隠れたデータである。

#### 例 <!-- omit in toc -->

- まず簡単な例を示す。
- 【**例5-10：Apache Kafkaレコードにメタデータを追加する**】Apache Spark Structured Streamingジョブから書き出されたデータをメタデータ装飾する
  ```python
  visits_with_metadata = visits_to_save.withColumn('headers', F.array(
    F.struct(F.lit('job_version').alias('key'),               # キー（job_version）
    F.lit(job_version).alias('value')),                       # 値（job_version）
    F.struct(F.lit('batch_version').alias('key'),             # キー（batch_version）
    F.lit(str(batch_version).encode('UTF-8')).alias('value')) # 値（batch_version）
  ))
  visits_with_metadata.write.format('kafka')
    .option('kafka.bootstrap.servers', 'localhost:9094')
    .option('includeHeaders', True) # 1行目にカラム名（ヘッダー）を出力する設定
    .option('topic', 'visits-decorated')
    .save()
  ```
- 例5-10には2つの重要なことがある。1つ目は、メタデータはキーと値のペアの配列であること。2つ目は、`includeHeaders`オプションで生成されたレコードにヘッドカラムをそのまま含めるようにApache Sparkに命令している。
- 【**例5-11：メタデータテーブルの初期化**】
  ```sql
  CREATE TABLE dedp.visits_context (
    execution_date_time TIMESTAMPTZ NOT NULL,
    loading_time        TIMESTAMPTZ NOT NULL,
    code_version        VARCHAR(15) NOT NULL,
    loading_attempt     SMALLINT    NOT NULL,
    PRIMARY KEY (execution_date_time)
  )
  ```
- 例5-11の`visits_context`にはメタデータが追加される。その上で、訪問データと組み合わせるために、訪問の週次テーブルには`visits_context`の主キー（`execution_date_time`）を追加しておく必要がある。
- 【**例5-12：メタデータテーブルを用いて新しい訪問イベントを挿入**】訪問イベント挿入の際、`visits_context`の主キーも追加している。
  ```sql
  {% set weekly_table = get_weekly_table_name(execution_date) %}
  INSERT INTO dedp.visits_context (
    execution_date_time, loading_time,
    code_version, loading_attempt
  ) VALUES (
    '{{ execution_date }}', '{{ dag_run.start_date }}',
    '{{ params.code_version }}', '{{ task_instance.try_number }}'
  )

  INSERT INTO {{ weekly_table }} (
    SELECT tmp_devices.*, '{{ execution_date }}' AS visits_context_execution_date_time 
    FROM tmp_devices
  )
  ```

<div style="page-break-before:always"></div>

## データ集約（Data Aggregation）

- 

### パターン：分散集約（Distributed Aggregator）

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

### パターン：ローカル集約（Local Aggregator）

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

## セッション分割（Sessionization）

- 

### パターン：インクリメンタルセッション分割（Incremental Sessionizer）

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

### パターン：ステートフルセッション分割（Stateful Sessionizer）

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

## データの順序（Data Oodering）

- 

### パターン：瓶パック順序付け（Bin Pack Orderer）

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

### パターン：FIFO順序付け（FIFO Orderer）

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