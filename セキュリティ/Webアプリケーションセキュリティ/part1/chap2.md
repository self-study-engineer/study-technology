<div class=chap2>

# ブラウザのセキュリティ

<div style="padding: 15px 15px 0px 15px; border: 2px solid; border-radius: 5px;">
この章では以下の項目について説明します。
<ol>
    <li>Webブラウザがユーザーを保護する方法</li>
    <li>Webアプリケーションがリソースを読み込む場所を制限するためのHTTPレスポンスヘッダーの設定方法</li>
    <li>ブラウザによるネットワークおよびディスクアクセスの管理方法</li>
    <li>ブラウザによるクッキーの保護方法</li>
    <li>ブラウザが履歴情報を誤って漏洩してしまう可能性</li>
</ol>
</div>

## ブラウザの構成要素

- 

<div style="page-break-before: always;"></div>

## JavaScript サンドボックス

<img src="images/2-1.png" width=85%>

- ブラウザではWebページのHTMLの`<script>`タグによって読み込まれたJavaScriptコードは実行のためにJavaScriptエンジンに渡されます。
- JavaScriptは通常、Webページを動的にするために使用され、ユーザーがページとやり取りするのを待ち、それに応じてページの一部を更新します。
  - <font color=red>`<script>`タグに`defer`属性がある場合、ブラウザはDOMが確定するまでJavaScriptの実行を待ちます</font>が、そうでない場合は即座に実行されます。
  - **インラインJavaScript**の場合はHTMLに直接記述されており、**外部読み込み**の場合は`src`属性で外部URLを指定します。
- JavaScriptエンジンはコードに多くの制限を設けており、これらは**サンドボックス化**と呼ばれる。これにより、ホストシステムに大きなダメージを与えることなく実行できる環境を確保します。<u>具体的にはサンドボックス環境では以下の操作ができません</u>。
  - ディスク上の任意のファイルアクセス
  - 他のOSのプロセスへの干渉や通信
  - OSのメモリの任意の場所を読み取る
  - 任意のネットワークコール
- 【<b>ヒント</b>】ブラウザ上で実行されるJavaScriptの使用目的は一般的にかなり限定的であるため、このトピックでは<u>最初の重要なセキュリティ対策として、Webアプリケーション上のJavaScriptを可能な限り制限することを推奨します</u>。ハッカーはXSS、CSRF、SSRF、XSSIなどの攻撃により被害を引き起こすためリスク軽減のために推奨されます。
- Webページ上のJavaScriptをロックダウンするにはいくつか主要な方法があります。その対策のために次の3つのチェックを行い、安全性を確保します。

> ### JavaScriptコードに対する3つのチェック（質問）
> 1. 【**質問1**】このページで実行できるJavaScriptコードは何か？
> → 【**回答**】コンテンツセキュリティポリシー（**CSP**）を設定する
> 2. 【**質問2**】このページのJavaScriptにどのようなタスクを実行させるべきか
> → 【**回答**】**CSP**を設定し、**同一オリジンポリシー**を制限する。異なるオリジンからの読み込みはクロスオリジンリソース共有（**CORS**）を設定する。
> <font color=red>※ほとんどのシナリオではCORSヘッダーは何も設定しないことが最も安全なオプション</font>
> 3. 【**質問3**】正しいJavaScriptコードを実行しているとどのように確認できるか？
> → 【**回答**】サブリソース完全性（**SRI**：SubResource Integrity）を確保するために、`<script>`タグに`integrity`属性を付与し、実行されるJavaScriptファイル（コード）に対してハッシュ値を求める。

### コンテンツセキュリティポリシー

- 最初の質問（このページで実行できるJavaScriptコードは何か？）への回答はWebアプリにコンテンツセキュリティポリシー（**CSP**）を設定することで得られます。<font color=red>「<b>CSPを設定すること</b>」でJavaScriptファイル、画像ファイル、スタイルシートなどのリソースをどこから読み込むことができるかを指定することができます</font>。これにより、<u>疑わしいURLからのデータ読み込みや、Webページに注入されたJavaScriptの実行を防止できます</u>。
- **CSP**は次の2通りの実装方法があります。
  1. 【**JavaScript**】HTTPレスポンスのヘッダーとして設定する
  2. 【**HTML**】WebページのHTMLの`<head>`タグ内の`<meta>`タグとして設定する

【**JavaScript**】

```js
const express = require("express")
const app = express()
const port = 3000
app.get("/", (req, res) => { // レスポンスヘッダーとして直接設定
    res.set("Content-Security-Policy", "default-src 'self'") // CSP
    res.send("Web app secure!")
})
app.listen(port, () => {
    console.log("Example app listening on port ${port}")
})
```

【**HTML**】

```html
<!doctype html>
<html>
    <head>
        <!-- CSPをmetaタグで設定 -->
        <meta 
            http-equiv="Content-Security-Policy"
            content="default-src 'self'">
        ...
    </head>
    <body>
        <p>Web app secure!</p>
        <script>
            console.log("I am executing inline!") // インラインJavaScript
        </script>
    </body>
</html>
```

【**CSPの解釈**】

- 【**`defalut-src 'self'; script-src ajax.googleapis.com`**】JavaScriptファイルは`ajax.googleapis.com`から読み込むことができます。その他のすべてのリソースはホストドメインから取得する必要があります。
- 【**`script-src 'self' *.googleapis.com; img-src *`**】JavaScriptファイルはgoogleapis.comまたはそのサブドメインから読み込むことができます。<font color=red>画像はどこからでも読み込むことができます</font>。
- 【**`defalut-src 'https: 'unsafe-inline';`**】すべてのリソースはHTTPS経由で読み込まなければなりません。<font color=red>インラインJavaScript（HTMLファイルの中に直接JavaScriptのコードを書き込むこと）は許可されています</font>。
- 【**`defalut-src https: 'unsafe-eval' 'unsafe-inline'`**】すべてのリソースはHTTPS経由で読み込まなければなりません。インラインJavaScriptは許可されています。`eval(...)`関数を使用して文字列をコードとして評価するJavaScriptも許可されています。

### 同一オリジンポリシー

- 例えば、次のオリジンが`https://www.example.com`と同じオリジンかどうかを考える
  - 【`https://www.example.com/profile`】はい。パスが異なっていますが、<font color=red>オリジン（①プロトコル、②ドメイン、③ポート）</font>が一致しています。
  - 【`http://www.example.com`】いいえ。**プロトコル（http）** が異なります。
  - 【`https://www.example.org`】いいえ。**ドメイン（org）** が異なります。
  - 【`https://www.example.com:8080`】いいえ。**ポート（8080）** が異なります。
  - 【`https://blog.example.com`】いいえ。**サブドメイン（blog）** が異なります。
- 

### クロスオリジンリクエスト

- ブラウザでは、他のWebサイトへのリンクをクリックしてブラウザがそのサイトを開く際に発生する**クロスオリジン書き込みは許可されています**。
- クロスオリジン埋め込み（画像インポート）はブラウザのCSPが許可すれば、使用できます。
- **クロスオリジン読み込みは事前にブラウザに明示的に指示しない限り許可されません**。この設定はクロスオリジンリソース共有（CORS）設定と呼ばれ、次の3つが考えられます。
  1. 【**バックエンドコード**】最も一般的な設定箇所。Express、FastAPI、Spring などで使用し、許可するオリジンが複数あるときは許可リストと照合します。`Access-Control-Allow-Credentials: true`と組み合わせると`＊`が使えず、オリジンを明示する必要があります。許可リストを環境変数などで環境ごとに切り替えられます。
  2. 【**Webサーバー／リバースプロキシ（Nginx, Apacheなど）**】静的ファイル（フォント、画像、JSONなど）を直接配信する場合に使います。アプリ側に手を入れられない、または複数のアプリの前段でまとめて制御したい場合にも使います。<font color=red>単一オリジンを固定で返すだけなら簡単ですが複数オリジンの出し分けは map などが必要になり、少し面倒</font>。
  3. 【**クラウドの設定**】サーバーレスやマネージドサービス中心の構成では、ここで設定するのが自然。`S3`の場合、バケットのCORS設定があり、静的ホスティングやブラウザから直接アップロードするときに使います。`API Gateway`の場合、HTTP API には組み込みのCORS設定があります。REST API はプロキシ統合だとLambda側でヘッダーを返す必要があり、ハマりやすいポイントです。`CloudFront`の場合、`Response Headers Policy`で付与します。

#### 色々なCORS設定

【**Express（JavaScript）**】

```js
const express = require("express");
const cors = require("cors");
const app = express();

// CORS設定
app.use(cors({
  origin: ["https://app.example.com", "http://localhost:5173"],
  credentials: true,
  methods: ["GET", "POST", "PUT", "DELETE"],
  allowedHeaders: ["Content-Type", "Authorization"]
}));
app.get("/api/data", (req, res) => { res.json({ message: "ok" }); });
app.listen(3000);
```

【**FastAPI（Python）**】

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# CORS設定
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com", "http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/api/data")
def read_data():
    return {"message": "ok"}
```

【**Sprint Boot（Java）**】

```java
@RestController
@RequestMapping("/api/items")
@CrossOrigin(origins = "http://localhost:3000")
public class ItemController {
    @GetMapping
    public List<String> list() {
        return List.of("item1", "item2");
    }
}
```

【**PHP**】

```php
<?php
$allowed_origins = [
    "https://app.example.com",
    "http://localhost:5173",
];

$origin = $_SERVER["HTTP_ORIGIN"] ?? "";
if (in_array($origin, $allowed_origins, true)) {
    header("Access-Control-Allow-Origin: " . $origin);
    header("Access-Control-Allow-Credentials: true");
    header("Vary: Origin");
}
header("Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS");
header("Access-Control-Allow-Headers: Content-Type, Authorization");

if ($_SERVER["REQUEST_METHOD"] === "OPTIONS") {
    http_response_code(204);
    exit;
}

header("Content-Type: application/json; charset=utf-8");
echo json_encode(["message" => "ok"]);
```

<div style="page-break-before: always;"></div>

### サブリソースの安全性チェック

- 攻撃者がWebサーバにコマンドラインアクセスし、直接既存のJavaScriptコードを編集することを考えます。例えば、**CDN**（コンテンツ配信ネットワーク）にホストされている場合、攻撃者はそれらのシステムを侵害し、悪意のあるスクリプトを置き換えることができます。
- これらの脅威から保護するためにWebページの`<script>`タグにサブリソースの完全性チェックを使用することができます。
    ```html
    <!-- コード例 -->
    <script 
        src="/js/application.js"
        integrity="sha384-503lno38vOKjoSa8HT863w10M7hKzvj+HjknFmPkOJz50htAHuPtPLj6J6lfziE"
    ></script>
    ```
- 実際にハッシュ値を計算する方法としては次の3つがある。
  - **①コマンドで自分で計算する**：例えば以下の実行コマンドの場合、出力された文字列の先頭に sha384- を付けたものが値になります。
    ```bash
    openssl dgst -sha384 -binary lib.js | openssl base64 -A
    ```
  - **②CDNが公開している値を使う**：cdnjsやjsDelivrなどは、ライブラリごとにintegrity付きのscriptタグを用意しています。
  - **③ビルドツールで自動付与する**：webpackやViteのSRIプラグインを使うと、ビルドのたびに自動で付与されます。ファイルを更新するとハッシュも変わるので、<font color=red><b>実運用ではこの方法が確実</b></font>です。
- 【<b>ヒント</b>】SRIチェックはオプションですが、中間者攻撃（MITM）や悪意ある変種から保護する優れた方法であるため、可能な場合は常に使用するべき。

<div style="page-break-before: always;"></div>

## ディスクへのアクセス

<img src="images/2-2.png" width=75%>

- ブラウザ上で実行されるJavaScriptはディスク上の任意の場所にアクセスできないと述べましたが、実際には、制御された方法でのみアクセスできます。
- <u>本節では、ブラウザがどのようにしてディスクへのアクセス許可しているのかを紹介します</u>。

### ファイルAPI

- ブラウザ上で実行されるJavaScriptがローカルPCのディスクにアクセスする最も明白な方法は**ファイルAPI**です。`<input type="file">`を用いてダイアログを開いたり、`DataTransfer`オブジェクトを使用してユーザがファイルをドラッグできる領域を提供することができます。

**【例】コード**

```javascript
const fileInput = document.querySelector("input[type=file]") // HTML内のファイル入力タグ
fileInput.addEventListener("change", () => {
    const [file] = fileInput.files

    // ##### メタデータ出力 #####
    console.log("MIME type: " + file.type) // ファイル種別（テキスト、画像、PDFなど）
    console.log("File size: " + file.size) // ファイルサイズ（バイト単位）
    console.log("Modified: " + file.lastModifiedDate) // 最終更新日時
    // ##### ファイル情報の出力 #####
    const reader = new FileReader()
    reader.addEventListener("load", () => { console.log(reader.result) })
    reader.readAsText(file)
})
```

| プロパティ`file.*` | 内容                                           | 例                                           |
| ------------------ | ---------------------------------------------- | -------------------------------------------- |
| `type`             | ファイルの種類を<br>表すMIMEタイプ             | `text/plain`、`image/png`、`application/pdf` |
| `size`             | ファイルの大きさ                               | `2048`（＝2KB）                              |
| `lastModifiedDate` | ファイルの最終更新日時<br>（Dateオブジェクト） | `Tue Nov 24 2026 23:50:00 GMT+0900`          |

- 上記例のように、ユーザは意図的にファイルの共有を選択しており、また<font color=red>ファイルAPIではファイル自体の操作は許可されていません</font>。この制限により、悪意のあるJavaScriptがディスク上のファイルにウイルスを注入するといったことが防止され、特にJavaScriptコードに対してファイルがどのディレクトリ（フォルダ）から読み込まれたのかを<b>知らせません</b>。

### WebStorage

- JavaScriptでは、ファイルAPIの他にWebStrageのアクセスも存在する。**最大5MB**までのテキストを`Key-Value`のペアとしてディスクに書き込むことができます。
- <font color=red>WebStrorageでは悪意のあるコードとして実行されることはありません</font>。ブラウザは各Webアプリにディスク上の固有のストレージ領域が割り当てられ、ストレージに書き込まれたコンテンツは**不活性**であることを保証します。
- windowオブジェクトには<b>`localStorage`</b>と<b>`sessionStorage`</b>という2つのストレージオブジェクトがあり、変数を通してアクセスできます。
- <font color=red>JavaScriptからいつでも読めるので、XSSがあれば中身を盗まれます</font>。CookieのHttpOnlyのような保護がないため、**セッションIDや認証トークンは保存しない**のが原則です。

**localStorageとsessionStorageの比較**

| 観点     | `localStorage`                                                   | `sessionStorage`                                         |
| -------- | ---------------------------------------------------------------- | -------------------------------------------------------- |
| 保持期間 | **明示的に削除するまで残る**                                     | **タブを閉じると消える**                                 |
| 共有範囲 | 同じオリジンの**すべてのタブ・<br>ウィンドウで共有**             | 同じオリジンでも**タブごとに別の領域**                   |
| 保存容量 | オリジンごとに最大5MB                                            | オリジンごとに最大5MB                                    |
| 主な用途 | 次に来たときにも残したいデータ<br>（買い物かご、表示テーマ設定） | そのタブにいる間だけ使うデータ<br>（入力途中のフォーム） |

**サンプルコード**

```javascript
//##### localStorage #####
// データ取得
const shoppingCartData = localStorage.getItem("shoppingCart") || "[]"
const shoppingCart = JSON.parse(shoppingCartData)

// データ保存
shoppingCart.push({
    item: "Tenor Saxophone",
    sku: "CO9XXVHV35",
    quantity: 1,
    price: "219.99"
})
localStorage.setItem("shoppingCart", JSON.stringify(shoppingCart))

//##### sessionStorage #####
const username = sessionStorage.getItem('username'); // データの取得
sessionStorage.setItem('username', 'John'); // データの保存
sessionStorage.removeItem('username'); // データの削除
```

### Indexed DB

- WebStorageの他に、`IndexedDB`と呼ばれるオブジェクトがあり、より大規模で構造化された操作を可能にします。従来のDBと同様の方法でトランザクションを使用します。
- WebStorageと同様、<font color=red>`IndexedDB`もまた同一オリジンポリシーに従っており、悪意のあるWebサイトがクライアント側から機密データを収集されることを防ぎます</font>。そのため、WebアプリによってDBに書き込まれたデータは、そのWebアプリのみが読み取ることができます。

**サンプルコード**

```javascript
const request = window.indexedDB.open("shoppingCart", 1); // 1. データアクセス
request.onsuccess = (event) => {
    const db = event.target.result;
    db.transaction(["items"], "readwrite") // 2. トランザクション開始
        .objectStore("items") // 3. itemsオブジェクト取得
        .add({ // 4. データ保存
            item: "Tenor Saxophone",
            sku: "CO9XXVHV35",
            quantity: 1,
            price: "219.99"
        })
}
```

## クッキー（Cookie）

```mermaid
---
title: 【Cookieの処理フロー】
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    actor U as ユーザ
    participant B as ブラウザ<br/>（Cookie保存領域）
    participant S as Webサーバ<br/>（www.example.org）

    U->>B: ID・PWを入力
    B->>S: POST /login（Cookieはまだない）
    S->>S: 認証OK → Session作成
    S-->>B: HTTP/2.0 200 OK<br/>Set-Cookie: session_id=9264be3c7df12505<br/>Set-Cookie: accepted_terms=1
    B->>B: Cookieをローカルに保存

    loop 以降、Cookie情報を引き継ぎながら通信する
        B->>S: GET /home<br/>Cookie: session_id=9264be3c7df12505#59; accepted_terms=1
        S-->>B: そのユーザ向けのページを返す
    end

    alt ① 有効期限が切れる
        B->>B: 期限切れのCookieを削除（以降は送らない）
    else ②-a ユーザがCookieを削除する
        U->>B: 設定からCookie削除
    else ②-b サーバがCookieを削除する（ログアウトなど）
        B->>S: POST /logout<br/>Cookie: session_id=9264be3c7df12505
        S->>S: セッション無効化
        S-->>B: Set-Cookie: session_id=#59; Max-Age=0
        B->>B: Cookieを削除
    end
```

- `WebStorage`や`IndexedDB`により、Webアプリはブラウザに状態を保存することができます（**ステートフル**）。これにより、ブラウザがHTTPリクエストを送信した際にWebサーバはユーザが誰なのかを認識することができ、これを「**ステートフルブラウジング**」と呼びます。
- ステートフルブラウジングを実装するもう一つの一般的な方法は「**クッキー（Cookie）**」を使用することです。<font color=red>クッキーとはWebサーバがHTTPレスポンスで提供できる最大4KBの小さなテキストの断片</font>です。<u>クッキーはユーザがWebサイトに認証を行うための主な仕組み</u>です。
  ```bash
  HTTP/2.0 200 OK
  Content-Type: text/html
  Set-Cookie: session_id=9264be3c7df12505   # セッションID
  Set-Cookie: accepted_terms=1              # 規約同意フラグ
  ```
- ブラウザが1つ以上の`Set-Cookie`ヘッダーに遭遇すると、それらのクッキー値はローカルに保存され、以降、同じドメインのページからのすべてのHTTPリクエストとともに送信されます。
  ```bash
  GET /home HTTP/2.0
  Host: www.example.org
  Cookie: session_id=9264be3c7df12505; accepted_terms=1 # 以前設定されたCookie情報
  ```
- 前述の通り、<u>クッキーはユーザがWebサイトに認証を行うための主な仕組み</u>です。
  1. Webサイトにログインします。
  2. Webアプリが`Set-Cookie`ヘッダーを書き込み、**セッション**（ユーザの身元と最近Webサイトで行った操作の記録）を作成します。
  3. 以降、Webサイトとのやり取りのたびにセッション情報がCookieヘッダーに書き戻され、Webアプリがユーザを認識できるようになります。これは<font color=red><b>①有効期限が切れる</b>、または<b>②ユーザかサーバがCookieを削除する</b>まで続きます</font>。
- クッキーは機密データを保存するために使用されるため、ブラウザはドメインごとに分離されるようにします。そして、サブドメインがある場合はさらに複雑になります。サブドメインごとに読み取り許可する情報がある場合などは第7章で説明します。

<div style="page-break-before: always;"></div>

### HTTPS通信の強制（`Secure`属性）

- <u>Webアプリは悪意のある侵入者によって傍受および読み取られることがないようにする必要があります</u>。一般的にHTTPSの設定には①ドメイン登録、②証明書の生成、③Webサーバー上での証明書のホスティング、の3つが必要です。これにより、ブラウザは証明書に添付された暗号化キーを使用してHTTPS接続を行うことができます。
- HTTPS経由でクッキーを送信することでクッキーが盗まれるのを防ぐことができます。<font color=red>HTTPSを強制するために`Cookie`に`Secure`属性を追加し、ブラウザがHTTPSリクエストを行う場合にのみCookieを送信するように設定</font>します。
  ```bash
  HTTP/2.0 200 OK
  Content-Type: text/html
  Set-Cookie: session_id=9264be3c7df125; Secure # HTTPS通信を強制（ブラウザに指示）
  ```

### JSからのCookieアクセスの制御（`HttpOnly`属性）

- Cookieは<font color=red>デフォルトではブラウザで実行されているJavaScriptからもアクセス可能です</font>。一般的にJavaScriptがCookieを操作する必要性はほとんどなく、XSSによるクッキー盗難のリスクがあります。そこで、`HttpOnly`属性を設定し、ブラウザにJavaScriptがそのクッキー値にアクセスできないように指示する必要があります。
  ```bash
  HTTP/2.0 200 OK
  Content-Type: text/html
  Set-Cookie: session_id=9264be3c7df125; Secure; HttpOnly # JSからCookieへのアクセス拒否
  ```
- <font color=red>基本的には`Secure`属性と`HttpOnly`属性は必ず一緒に使用してください</font>。

### クッキー送信の制御（`SameSite`属性）

| Same<br>Site | 同一<br>サイト | 他サイト<br>GET | 他サイト POST /<br>fetch | iframe | Secure<br>必須 | 主な用途                   |
| ------------ | :------------: | :-------------: | :----------------------: | :----: | :------------: | -------------------------- |
| Strict       |       ✅        |        ❌        |            ❌             |   ❌    |       ❌        | 高セキュリティな管理画面   |
| Lax          |       ✅        |        ✅        |            ❌             |   ❌    |       ❌        | 一般的なログインセッション |
| None         |       ✅        |        ✅        |            ✅             |   ✅    |       ✅        | 外部連携 / iframe / SSO    |

<div style="page-break-before: always;"></div>

- インターネット上のすべてのリンクが無害なことはなく、攻撃者は**クロスサイトリクエストフォージェリ（CSRF）** 攻撃を使用して、悪意を持って作成されたリンクがあなたのサイトに貼られ、クッキーが添付されたHTTPリクエストが生成される可能性があります。例えば、<u>誤ってリンクをクリックした場合でも被害者のソーシャルメディアページにクリックイベントを投稿したり、アカウントを削除するように仕向けたりします</u>。
- CSRFを防ぐ仕組みとして`SameSite`属性があり、「**Cookieを送信するかどうか**」を制御します。
  - `SameSite=Strict`：同一サイトからのリクエストにのみCookieを送信。<font color=red>外部サイトからリンクで飛んできた場合もCookieが送られない</font>。
    ```bash
    HTTP/2.0 200 OK
    Content-Type: text/html
    Set-Cookie: session_id=9264be3c7df1250; Secure; HttpOnly; 
        SameSite=Strict # 同一サイトのみCookie送信
    ```
  - `SameSite=Lax`：`<a>`タグのリンクやGETリクエストのみCookieを送信。<font color=red>POST、PUT、DELETEなどの他のメソッドではCookie**なし**で送信</font>。最新のブラウザのデフォルト設定。
    ```bash
    HTTP/2.0 200 OK
    Content-Type: text/html
    Set-Cookie: session_id=9264be3c7df1250; Secure; HttpOnly;
        SameSite=Lax # 同一サイト、またはGETリクエストのみCookie送信
    ```

### 有効期限付きクッキー（`Expires`属性、`Max-Age`属性）

| パターン             | Expires | Max-Age | 有効期限                   | 備考                                                               |
| -------------------- | :-----: | :-----: | -------------------------- | ------------------------------------------------------------------ |
| Expires<br>のみ      |    ✅    |    ❌    | Expires の<br>指定日時まで | 絶対日時で指定。<br>クライアント時計が<br>ずれていると期限もずれる |
| Max-Age<br>のみ      |    ❌    |    ✅    | `Max-Age`<br>秒後まで      | 相対時間（秒）で指定。<br>0 以下なら即時削除                       |
| 両方指定             |    ✅    |    ✅    | **Max-Age が優先**         | Expires は無視される<br>（RFC 6265）                               |
| どちらも<br>指定なし |    ❌    |    ❌    | ブラウザを<br>閉じるまで   | セッションCookie                                                   |

<div style="page-break-before: always;"></div>

- クッキーは一定期間後に有効期限が切れるように設定すべきであり、その設定は`Expires`属性で設定可能です。
  ```bash
  HTTP/2.0 200 OK
  Content-Type: text/html
  Set-Cookie: session_id=9264be3c7df12505; Secure; HttpOnly; SameSite=Lax;
    Expires=Sat, 14 Mar 2026 03:14:15 GMT # 指定日付以降にCookieを破棄
  ```
- また`Max-Age`属性を使用して、クッキーが有効な秒数を設定することもできます。
  ```bash
  HTTP/2.0 200 OK
  Content-Type: text/html
  Set-Cookie: session_id=9264be3c7df12505; Secure; HttpOnly; SameSite=Lax;
    Max-Age=604800 # 604,800秒後（1週間後）にCookieを破棄
  ```
- 【**ヒント**】長時間のログインはセキュリティリスクになるため、セッションクッキーは適時に期限切れにする必要があります。**`Expires`や`Max-Age`がないとブラウザやOSは無期限にクッキーを保持します**。

### クッキーの無効化（`Max-Age=-1`）

- ユーザはいつでもブラウザ内のクッキーを消去することができます。Webサーバーがクッキーを消去するには、`Max-Age`値を-1にセットしたSet-Cookieヘッダーを返すのが標準的な方法です。
  ```bash
  HTTP/2.0 200 OK
  Content-Type: text/html
  Set-Cookie: session_id=;
    Max-Age=-1 # クッキーを破棄
  ```
- <font color=red>`Max-Age=-1`にすると「**このクッキーは1秒前に期限切れとなった**」と解釈され、破棄されます</font>。

<div style="page-break-before: always;"></div>

## クロスサイトトラッキング

<img src="images/2-3.png" width=75%>

- <font color=red>**クロスサイトトラッキング**はサードパーティCookieなどを利用してユーザが複数の異なるWebサイトをまたいで閲覧・行動した履歴を追跡・紐づける仕組み</font>です。この仕組みによって訪問したWebサイトを知ることはマーケティング担当者にとって貴重な情報であり、情報を収集、商品化、再販する、あるいい身武器なインターネット監視の大規模な産業が存在しています。
- **クロスサイトトラッキング**に対抗するためにブラウザは**履歴の分離**を実装し、ページ上のJavaScriptがブラウザ履歴にアクセスできないようにし、また、訪問する新しいWebサイトはそれぞれ別のプロセスで開くようにしています。
- 次に、**変更の分離**を破るためにサードパーティのクッキーを使用することになりました。しかし現在では多くのブラウザがデフォルトでサードパーティのクッキーを禁止しているため、追跡者はより新しい技術に移行しています。
- 変更の分離を破る方法は以下の二つがある。
  1. 【**フィンガープリンティング**】IPアドレス、ブラウザのバージョン、言語設定、JavaScriptで利用可能なシステム情報などを組み合わせて、Webユーザのユニークなプロファイルを作成するプロセスを指します。フィンガープリンティングは正当な理由で公開された情報を利用するため対策が困難です。
  2. 【**サイドチャネル攻撃**】機器が動作するときに外部へ漏れ出る「副次的な情報」を観測・解析して暗号鍵や秘密情報を盗み出す攻撃手法。例えば、ブラウザではすでに訪問済みのハイパーリンクに異なるスタイル情報を適用することができることを利用して、JavaScriptを用いて各リンクのスタイルを検査し、ユーザが訪問したサイトに対応するリンクを特定することができます。

## まとめ

- ブラウザは①ドメイン（ホスト）、②ポート、③プロトコルが一致する限り、Webページによって読み込まれたJavaScriptが他のWebページと相互に作用できる同一オリジンポリシーを実装しています。
- CSPはWebアプリケーションでJavaScriptが読み込まれる場所を制限することができ、インラインJavaScript（HTMLに埋め込まれたスクリプト）を禁止するために使用することができます。
- CORSヘッダーを慎重に設定することで、悪意のあるWebサイトによるリソースの読み取りを防止することができます。
- `<script>`タグのサブリソースの改善性チェックは悪意のあるJavaScriptに差し替えようとする攻撃から保護します。
- Set-Cookieヘッダーの`Secure`属性を設定すると、クッキーは安全なチャネルでのみ受け渡しされるようになります。
- Set-Cookieヘッダーの`HttpOnly`属性を設定すると、JavaScriptがそのクッキーにアクセスできなくなります。
- Set-Cookieヘッダーの`SameSite`属性を設定すると、クロスオリジンリクエストからクッキーを削除するために使用できます。
- Set-Cookieヘッダーの`Expires`または`Max-Age`属性はおりよくクッキーを期限切れにするために使用できます。
- `WebStorage`および`IndexedDB`APIを介したローカルディスクへのアクセスも同一オリジンポリシーに従います。各ドメインにはそれぞれ独立したストレージの場所が割り当てられます。

</div>