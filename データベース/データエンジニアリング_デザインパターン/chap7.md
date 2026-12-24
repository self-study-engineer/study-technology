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

- 

### パターン：垂直分割（Vertical Partitioner）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：インプレース上書き（In-Place Overwriter）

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
  
  CREATE TABLE visits (
    visit_id STRING,
    ip STRING MASK ip_mask);
  ```
- カラムレベル（列方向）のセキュリティでは細かいレベルのアクセス保護は完全にはできないが、レコードレベル（行方向）のセキュリティを組み合わせることで完全なものにすることができる。レコードレベルのアプローチは多くの場合、動的な関数を用いて実行されるクエリにその場で`WHERE`条件を追加する。
- 【**例7-9：ビュー（`VIEW`）を用いたレコードレベルのアクセス制御**】現在のログインアカウントのレコード情報のみ取得
  ```sql
  CREATE VIEW users_blogs AS
  SELECT ... FROM blogs WHERE table.blog_author = current_user
  ```

#### 影響 <!-- omit in toc -->

- この機能はDBでネイティブにサポートされているので、これまで見てきた他のパターンに比べて欠点は少ない。
- 【**レコードレベルのセキュリティの限界**】<font color=red>レコードレベルセキュリティ実装のほとんどは接続セッションから直接取得できる属性による制限しか実装できない</font>。使用できる属性は<u>ユーザー名、ユーザーグループ、IPなど</u>である。
- 【**データ型**】カラムが入れ子構造の複雑な方を持つ場合、単純なカラムベースのアクセス戦略を適用できない場合がある。カラムに基づく権限はカラムを参照するので、入れ子になった属性にこの方法を適用するには、①入れ子構造を解除して別テーブルとして公開するか、②**8.3.2 データセット実体化パターン**を使用する。
- 【**クエリのオーバーヘッド**】レコード/カラムレベルのセキュリティ保護は保護されたテーブルに対して実行されるクエリに動的に追加されるSQL関数として表現される場合が多い。オーバーヘッドによって予期せぬ遅延が発生する場合は「**8.3.2 データセット実体化パターン**」を使用することで軽減できる。具体的には、ユーザまたはグループが読み込みを許可されているデータのみを持つ専用のテーブル（`TABLE`）またはビュー（`VIEW`）を作成する。ただし、データセット実体化パターンでも制限や問題があり、「**データの重複**」や「**アクセスグループに対するガバナンス**」の2つがある。

#### 例 <!-- omit in toc -->

- 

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

- 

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