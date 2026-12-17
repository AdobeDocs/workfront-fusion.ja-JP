---
title: Acrobatモジュールのアナライザ
description: Adobe Workfront Fusionでは、AcrobatのAnalyzerにドキュメントをアップロードし、処理済みドキュメントを検索して、そこから抽出された構造化インサイトを取得できます。
author: Becky
feature: Workfront Fusion, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
source-git-commit: 9ac4e656c05bdb453f45bf1c3610d36e2fbbdeef
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 32%
---
# [!DNL Analyzer in Acrobat] モジュール

Adobe Workfront Fusion シナリオでは、ドキュメントを[!DNL Analyzer in Acrobat]にアップロードし、処理済みドキュメントを検索し、そこから抽出された構造化インサイトを取得できます。

[!DNL Analyzer in Acrobat]はドキュメント （PDF、DOC、DOCX）を処理し、構造化された監査可能なインサイトをそれらから抽出します。 抽出した値を使用して、ワークフローを自動化できます。 例えば、リクエストに添付された契約書からフォームに入力できます。

シナリオの作成手順について詳しくは、[シナリオの作成：記事のインデックス](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)の記事を参照してください。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto">
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> <p>任意の Adobe Workfront Workflow パッケージと任意の Adobe Workfront Automation および Integration パッケージ</p><p>Workfront Ultimate</p><p>Workfront Fusion を追加購入した Workfront Prime および Select パッケージ。</p> </td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td role="rowheader">Adobe Workfront ライセンス</td> 
   <td> <p>標準</p><p>Work またはそれ以上</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront Fusion ライセンス</td> 
   <td>
   <p>オペレーションベース：オペレーションベースのライセンスを持つ組織で使用できます</p>
   <p>コネクターベース（レガシー）：Workfront Fusion for Work Automation および Integration </p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">製品</td> 
   <td>
   <p>組織が Workfront Automation および Integration を含まない Select またはPrime Workfront パッケージを持っている場合は、Adobe Workfront Fusion を購入する必要があります。</p>
   </td> 
  </tr>
 </tbody> 
</table>

この表の情報について詳しくは、[ドキュメントのアクセス要件](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)を参照してください。

Adobe Workfront Fusion ライセンスについて詳しくは、[Adobe Workfront Fusion ライセンス](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)を参照してください。

+++

## 前提条件

[!DNL Analyzer in Acrobat] モジュールを使用するには、Adobe Developer Consoleにテクニカルアカウントが必要です。 テクニカルアカウントはOAuth サーバー間認証を使用するため、接続は個々のユーザーのログインに依存しません。

テクニカルアカウントを作成するには、開発者アクセス権があるか、組織のシステム管理者である必要があります。

テクニカルアカウントの作成手順については、Adobe Acrobat Sign開発者向けドキュメントの[Adobe Acrobat Analyzer REST APIの概要](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)を参照してください。

ドキュメントをアップロードするには、接続がユーザーの代理で動作する必要があります。 そのユーザーは、テクニカルアカウントと同じアカウントに属し、それに合わせて許可リストに加えるする必要があります。 ユーザーの許可リストに加えるについて詳しくは、[Adobe Acrobat Analyzer REST APIの概要](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/analyzer)の「X-On-Behalf-of アクセスを有効にする」を参照してください。

## [!DNL Analyzer in Acrobat] を Workfront Fusion に接続 {#connect-analyzer-in-acrobat-to-workfront-fusion}

[!DNL Analyzer in Acrobat]への接続を作成するには、Adobe Developer Console プロジェクトのOAuth サーバー間資格情報からクライアント ID、クライアント秘密鍵、およびスコープが必要です。 詳しくは、[前提条件](#prerequisites)を参照してください。

1. 任意の [!DNL Analyzer in Acrobat] モジュールで、「**[!UICONTROL 接続]**」フィールドの横にある「**[!UICONTROL 追加]**」をクリックします。
1. 次のフィールドに入力します。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>接続に名前を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Environment]</td>
      <td>実稼動環境と非実稼動環境のどちらに接続するかを選択します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>サービスアカウントと個人アカウントのどちらに接続するかを選択します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Adobe IMS環境] （詳細）</td>
      <td>Selectは、資格情報のアクセストークンを発行するAdobe IMS環境です。 デフォルトは<b>[!UICONTROL Production]</b>です。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL On-behalf user]</td>
      <td>
       <p>この接続が代理として機能するユーザーをフォーム <code>email:{email}</code>または<code>userid:{userGuid}</code>に入力してください。</p>
       <p>このフィールドは、ドキュメントをアップロードするために必要です。 他の操作ではオプションです。 ユーザーは、テクニカルアカウントと同じアカウントに属し、許可リストに加えるされている必要があります。 このフィールドを空のままにすると、呼び出し元はアクセストークンから取得されます。</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Adobe Developer Console資格情報からクライアント IDを入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>Adobe Developer Console資格情報からクライアントの秘密鍵を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Adobe Developer Console資格情報からコンマ区切りの範囲を入力します。 デフォルトは <code>openid,AdobeID,additional_info.projectedProductContext</code> です。</td>
     </tr>
    </tbody>
   </table>

1. 「**[!UICONTROL 続行]**」をクリックして接続を作成し、モジュールに戻ります。

## [!DNL Analyzer in Acrobat] モジュールとそのフィールド

[!DNL Analyzer in Acrobat] モジュールを設定すると、Workfront Fusion には以下のフィールドが表示されます。 これらとともに、アプリやサービスのアクセスレベルなどの要因に応じて、追加の「[!DNL Analyzer in Acrobat]」フィールドが表示される場合があります。 モジュール内の太字のタイトルは、必須フィールドを示します。

フィールドまたは関数の上にマップボタンが表示されている場合は、このボタンを使用すると、そのフィールドの変数や関数を設定できます。 詳しくは、[モジュール間での情報のマッピング](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)を参照してください。

![マップ切り替え](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [ドキュメント](#documents)
* [属性](#attributes)
* [その他](#other)

### ドキュメント

* [ドキュメントを検索](#find-documents)
* [抽出された値の取得](#get-extracted-values)
* [ドキュメントをアップロード](#upload-a-document)

#### [!UICONTROL &#x200B; ドキュメントを検索]

このモジュールは、ドキュメントを検索するか、処理ステータスを取得します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Analyzer in Acrobat] アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">AcrobatのAnalyzerをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL フィルター式]</td>
   <td>フィルター式を[!DNL Analyzer in Acrobat] <code>FilterExpression</code> オブジェクトとして入力またはマッピングします。 オブジェクトは、ネストされた<code>andExpressions</code>または<code>filter</code>をサポートしています。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Limit]</td>
   <td>シナリオ実行サイクルごとにモジュールから返されるドキュメントの最大数を入力またはマッピングします。 デフォルトは <code>10</code> です。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL ドキュメント ID]</td>
   <td>検索するドキュメントごとに、<b>項目を追加</b>をクリックし、ドキュメントのIDを入力またはマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>検索するドキュメントを含むコレクションのIDを入力またはマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL コネクタ ID]</td>
   <td>ドキュメントの送信元のコネクタのIDを入力またはマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL 属性ID]</td>
   <td>ドキュメントをフィルタリングする各属性について、<b>項目を追加</b>をクリックし、属性のIDを入力またはマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Statuses]</td>
   <td>ドキュメントをフィルタリングする処理ステータスごとに、<b>項目を追加</b>をクリックし、ステータスを選択します。</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL 抽出された値を取得]

このモジュールは、ドキュメントの詳細と抽出された属性値を取得します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Analyzer in Acrobat] アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">AcrobatのAnalyzerをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Document ID]</td>
   <td>詳細と抽出された値を取得する文書のIDを入力またはマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>ドキュメントを含むコレクションのIDを入力またはマッピングします。</td> 
  </tr> 
 </tbody> 
</table>

#### [!UICONTROL &#x200B; ドキュメントをアップロード &#x200B;]

このモジュールは、処理用に文書を[!DNL Analyzer in Acrobat]にアップロードします。

>[!NOTE]
>
>ドキュメントをアップロードするには、接続に「**[!UICONTROL 代理ユーザー]**」フィールドが必要です。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Analyzer in Acrobat] アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">AcrobatのAnalyzerをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Source file]</td>
   <td>以前のモジュールで使用したソースファイルを選択するか、ソースファイルの名前とデータをマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL コレクション ID]</td>
   <td>ドキュメントを追加する各コレクションについて、<b>項目を追加</b>をクリックし、コレクションのIDを入力またはマッピングします。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: The screenshot shows the Source file options (a file from an earlier module, or Map) and the Collection IDs field, with no help text. The Source file description uses the standard wording from other connectors. Confirm the fields that appear when Map is selected, and confirm that Collection IDs are the collections that the uploaded document is added to. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### 属性

* [関連属性の検索](#find-relevant-attributes)

#### [!UICONTROL 関連する属性を検索]

このモジュールは、検索に使用できる属性グループを取得します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Analyzer in Acrobat] アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">AcrobatのAnalyzerをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL INCLUDES]</td>
   <td>応答に含める各属性ソースについて、<b>項目を追加</b>をクリックし、ソースを入力またはマッピングします。 何も追加しない場合、モジュールはデフォルトで<code>user</code>になります。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Expand]</td>
   <td>応答に含める追加フィールドごとに、<b>項目を追加</b>をクリックして、フィールドを入力またはマッピングします。 を追加しない場合、応答は展開されません。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Exclude]</td>
   <td>応答から除外する属性状態ごとに、<b>項目を追加</b>をクリックして、状態を入力またはマッピングします。 何も追加しない場合、属性は除外されません。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Collection ID]</td>
   <td>コレクションのID （UUID）を入力またはマッピングして、属性をフィルタリングします。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm the values that can be added in the Includes, Expand, and Exclude fields, and add them to the descriptions above if users need them. Also confirm whether this is an action, search, or trigger module, and add the type to the description above. -->

### その他

* [カスタム API 呼び出しの実行](#make-a-custom-api-call)

#### [!UICONTROL カスタム API 呼び出しの実行]

このモジュールは、組織の[!DNL Analyzer in Acrobat] APIに対するカスタム API呼び出しを行います。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Analyzer in Acrobat] アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-analyzer-in-acrobat-to-workfront-fusion" class="MCXref xref">AcrobatのAnalyzerをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL URL]</p> </td> 
   <td> <p>[!DNL Analyzer in Acrobat]のベース URLに関連するパスを入力します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"> <p>[!UICONTROL Method]</p> </td> 
   <td> <p>API 呼び出しの設定に必要な HTTP リクエストメソッドを選択します。 詳しくは、<a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref">HTTP リクエスト方法</a>を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Headers]</td> 
   <td> <p>リクエストのヘッダーを標準 JSON オブジェクトの形式で追加します。</p> <p>例： <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion は認証ヘッダーを自動的に追加します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Query String]</td> 
   <td> <p>リクエストクエリ文字列を入力します。 キーと値のペアごとに、<b>項目を追加</b>をクリックし、キーと値を入力します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!UICONTROL Body]</td> 
   <td> <p>標準の JSON オブジェクトの形式で、API 呼び出しの本文の内容を追加します。</p> <p>メモ：  <p><code>if</code> などの条件文を JSON で使用する場合は、条件文を引用符で囲みます。</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td> 
  </tr> 
 </tbody> 
</table>

