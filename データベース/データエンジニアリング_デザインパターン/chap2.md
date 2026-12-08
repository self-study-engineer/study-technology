<div class=chap2>

# データ取り込みに関するデザインパターン <!-- omit in toc -->

- データエンジニアリングシステムがデータを生成することはほとんどない。多くの場合、さまざまなデータ生成者からのデータ取得が最初の段階となる。データ生成者は①チーム内の別のパイプラインにいたり、②社内の別チームにいたり、③全く別の組織にいたり、などそれぞれの技術環境やビジネス環境に基づく個々の制約を持っている。
- そして、データを取得した後にも課題がある。①不完全なデータセット、②非効率なデータ構成、③完全に壊れたデータ、など内部でデータを修復するプロセスやバックフィルが必要になることもある。
- 本章では、まず2つの一般的なデータロードのシナリオと、さらにデータコピーの2つのパターンを紹介する。
- データ取り込みはデータ移動そのものとはあまり関係のないトピックも含まれるため、データ取り込みの技術的な部分についても学ぶことになる。まず、**いつ取り込みを開始すべきか**を知る必要があるが、データ準備の節で説明する。次に、ユーザ体験を向上させる方法とデータエンジニアリングにおける最大の悪夢の1つである「**小さいファイル問題**」に対処する方法を知っておく必要がある。最後の節ではデータの取り込みは必ずしも予測可能な家庭ではないことを説明する。本章の最後に取り上げる外部トリガパターンで、この不確実性に対処することができる。

#### 目次
- [フルロード（Full Load）](#フルロードfull-load)
  - [パターン：フルローダ（Full Loader）](#パターンフルローダfull-loader)
- [インクリメンタルロード（Incremental Load）](#インクリメンタルロードincremental-load)
  - [パターン：インクリメンタルローダ（Incremental Loader）](#パターンインクリメンタルローダincremental-loader)
  - [パターン：変更データキャプチャ（CDC: Change Data Cpature）](#パターン変更データキャプチャcdc-change-data-cpature)
- [複製（Replication）](#複製replication)
  - [パターン：パススルー複製（Passthrough Replicator）](#パターンパススルー複製passthrough-replicator)
  - [パターン：変換複製（Transformation Replicator）](#パターン変換複製transformation-replicator)
- [データコンパクション（Data Compaction）](#データコンパクションdata-compaction)
  - [パターン：コンパクタ（Compactor）](#パターンコンパクタcompactor)
- [データ準備（Data Readiness）](#データ準備data-readiness)
  - [パターン：準備マーカ（（Readiness Marker）](#パターン準備マーカreadiness-marker)
- [イベント駆動（Event Driven）](#イベント駆動event-driven)
  - [パターン：外部トリガ（External Trigger）](#パターン外部トリガexternal-trigger)
- [まとめ](#まとめ)

<div style="page-break-before:always"></div>

## フルロード（Full Load）

### パターン：フルローダ（Full Loader）

- フルロードデザインパターンでは、毎回データセット全体に対してデータ取り込みを行う。このパターンはDBのブートストラップや参照データセット生成（Reference dataset generation）など、多くの状況で有用だ。
- フルローダの実装は本書で紹介するパターンの中で最も単純なものの1つであり、2つの単純なステップで構成されているが、フルローダには**落とし穴がいくつかある**。

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

## インクリメンタルロード（Incremental Load）

- 

### パターン：インクリメンタルローダ（Incremental Loader）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：変更データキャプチャ（CDC: Change Data Cpature）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

## 複製（Replication）

- 

### パターン：パススルー複製（Passthrough Replicator）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

### パターン：変換複製（Transformation Replicator）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

## データコンパクション（Data Compaction）

- 

### パターン：コンパクタ（Compactor）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

## データ準備（Data Readiness）

- 

### パターン：準備マーカ（（Readiness Marker）

- 

#### 問題 <!-- omit in toc -->

- 

#### 解決方法 <!-- omit in toc -->

- 

#### 影響 <!-- omit in toc -->

- 

#### 例 <!-- omit in toc -->

- 

## イベント駆動（Event Driven）

- 

### パターン：外部トリガ（External Trigger）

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