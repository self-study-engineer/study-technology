<div class=chap3>

# エラー管理に関するデザインパターン <!-- omit in toc -->

- <font color=red>データは動的であり、各データ処理は別々の人が別々の課題やコンテキストを抱えて開発している</font>。だからこそ、最悪の事態を想定し、それに適応しなければならない。①信頼性のないネットワークが引き起こすデータの配信遅延や一時的な障害、②データセットの重複、③データ配信の再実行とその判断、などだ。
- **本章ではエラー管理に焦点を当てる**。具体的には、処理不能なレコード、遅延データ、重複データなどアップストリームデータ（データを渡す側）の不備に関するパターンを紹介する。さらに、ハードウェア問題に対処するパターンも紹介する。

#### 目次
- [処理できなかったレコード（Unprocessable Records）](#処理できなかったレコードunprocessable-records)
  - [パターン：デッドレター（Dead-Letter）](#パターンデッドレターdead-letter)
- [重複レコード（Duplicated Records）](#重複レコードduplicated-records)
  - [パターン：ウィンドウ内重複排除（Windowed Deduplicator）](#パターンウィンドウ内重複排除windowed-deduplicator)
- [遅延データ（Late Data）](#遅延データlate-data)
  - [パターン：遅延データ検出（Late Data Detector）](#パターン遅延データ検出late-data-detector)
  - [パターン：静的遅延データ統合（Static Late Data Integrator）](#パターン静的遅延データ統合static-late-data-integrator)
  - [パターン：動的遅延データ統合（Dynamic Late Data Integrator）](#パターン動的遅延データ統合dynamic-late-data-integrator)
- [フィルタ（Filtering）](#フィルタfiltering)
  - [パターン：フィルタ傍受（Filter Interceptor）](#パターンフィルタ傍受filter-interceptor)
- [耐故障性（Fault Tolerance）](#耐故障性fault-tolerance)
  - [パターン：チェックポインタ（Checkpointer）](#パターンチェックポインタcheckpointer)
- [まとめ](#まとめ)

<div style="page-break-before:always"></div>

## 処理できなかったレコード（Unprocessable Records）

- データ品質問題はデータプロジェクトで繰り返し発生する。そこで、最初に対処しなければならないのは処理不能なレコードだ。このようなレコードは多くの場合、データ処理ジョブを停止させる致命的な障害を引き起こす。

### パターン：デッドレター（Dead-Letter）

- **簡単な解決方法**は<font color=red>不正なレコードを無視して正しいレコードの処理を続けること</font>だ。たとえば以下が挙げられる。特に、$\text{ii.}$に関しては永久に消してしまっていいならなお簡単だ。また、$\text{iii.}$はあとから調査できるようにするために行う。
  1. 無効なイベントのスキップ
  2. レコードの削除
  3. 不正なレコードを別の場所に保存

#### 問題 <!-- omit in toc -->

- 
- データ処理には2種類のエラーがあり、**一過性エラー**と**非一過性エラー**がある。
  - 【**一過性エラー**】時間が経てば自動的に回復するエラー。例えば、DBへの接続が切断されたが自動再接続によって短時間で解決される場合だ。
  - 【**非一過性エラー**】一時的ではなく、自動的に回復することのないエラー。例えば、**毒薬メッセージ（poison pill message）** と呼ばれる処理不能レコードだ。<font color=red>処理不能レコードはアプリを停止させ、手動での介入を行わないと回復しない致命的な問題</font>となる。

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 日々の保守作業には有益だが、エラーを無視すると本項でみるように深刻な結果を招くことがある。
- 【**雪だるま式に増大するバックフィル[^backfill]**】
- 【**デッドレターレコードの識別**】
- 【**順序と一貫性**】
- 【**エラーセーフ関数**】
- 【**エラーなのか障害なのか**】

#### 例 <!-- omit in toc -->

- 

<div style="page-break-before:always"></div>

## 重複レコード（Duplicated Records）

- 

### パターン：ウィンドウ内重複排除（Windowed Deduplicator）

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

## 遅延データ（Late Data）

- 

### パターン：遅延データ検出（Late Data Detector）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：静的遅延データ統合（Static Late Data Integrator）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：動的遅延データ統合（Dynamic Late Data Integrator）

- 

<div style="page-break-before:always"></div>

## フィルタ（Filtering）

- 

### パターン：フィルタ傍受（Filter Interceptor）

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

## 耐故障性（Fault Tolerance）

- 

### パターン：チェックポインタ（Checkpointer）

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

<!-- 注釈 -->

[^backfill]: まだ処理されていない過去のデータを処理する作業。たとえば、ETLパイプラインを作成する前に生成されたデータを処理する場合などに役立ちます。

</div>