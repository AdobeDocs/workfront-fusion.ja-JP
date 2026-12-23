---
title: Adobe Customer Journey Analytics MCP モジュール
description: Adobe Customer Journey Analytics MCP モジュールを使用すれば、自然言語のプロンプトを使用して分析データをクエリし、その結果をAdobe Workfront Fusionのシナリオで活用できます。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '2183'
ht-degree: 12%
---
# Adobe Customer Journey Analytics MCP モジュール

Adobe Workfront FusionでAdobe Customer Journey Analytics MCPを使用し、自然言語のプロンプトを使用してCustomer Journey Analytics（CJA）にクエリを実行して、その結果をシナリオで活用します。 使用可能なデータビュー、指標、ディメンション、その他のコンポーネントを検索し、レポートを実行し、オプションで明示的に選択したツールを使用して、サポートされているコンポーネントを作成または更新できます。

アプリは、Adobe IMS OAuth サーバー間の資格情報を使用してCJAに接続します。 使用可能なデータと操作は、テクニカルアカウントのCJA権限と、モジュールで選択するツールによって異なります。

AI プロバイダーがプロンプトを処理し、許可するツールの中から選択します。 CJAの認証情報とAI プロバイダーの認証情報は別々です。

シナリオの作成手順について詳しくは、[シナリオの作成：記事のインデックス](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)の記事を参照してください。

モジュールについて詳しくは、[モジュール：記事インデックス](/help/workfront-fusion/references/modules/modules-toc.md)の記事を参照してください。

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

* 使用するCustomer Journey Analytics組織とデータビューにアクセスします。
* OAuth サーバー間資格情報とCustomer Journey Analytics APIを使用したAdobe Developer Console プロジェクト。
* 適切なCJA API製品プロファイルに割り当てられたテクニカルアカウント。
* コンポーネントの検索とレポートの実行を行う場合は&#x200B;**MCP読み取り専用アクセス**、サポートされている作成および更新操作を行う場合は&#x200B;**MCP完全アクセス**。 テクニカルアカウントには、リクエストした各アクションの基礎となるCJA権限も必要です。
* モジュールのLLM キーまたはFusion管理者のAdobe Managed AI設定を通じて設定されたAI プロバイダー。

製品プロファイルの設定について詳しくは、Adobe Analytics MCP ドキュメントの[MCP権限](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)を参照してください。

## Adobe Customer Journey Analytics MCPとWorkfront Fusionの連携 {#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion}

1. **[!UICONTROL ユーザープロンプトの処理]** モジュールで、**[!UICONTROL 接続]** フィールドの横にある&#x200B;**[!UICONTROL 追加]**&#x200B;をクリックします。
1. 次のフィールドに入力します。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>新しい接続の名前を入力します。</td>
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
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Adobe Developer Console サーバー間の資格情報からクライアント IDを入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Adobe Developer Console サーバー間の資格情報からクライアントの秘密鍵を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL IMS組織ID]</td>
      <td>資格情報に関連付けられているIMS組織IDと、使用するCJA組織を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td><p>Adobe Developer Consoleのサーバー間資格情報に表示されるスコープの正確なリストを入力します。 資格情報からスコープをコピーします。 古いユーザーとOAuth統合のスコープを使用しないでください。</p><p>テクニカルアカウントには、MCP読み取り専用アクセス、または作成と更新のためのMCP フルアクセス、および基礎となるCJA権限を備えたCJA API製品プロファイルが必要です。</p></td>
     </tr>
    </tbody>
   </table>

1. 「**[!UICONTROL 続行]**」をクリックして接続を作成し、モジュールに戻ります。

この接続では、ブラウザーのログインは使用されません。 リダイレクト URIを設定したり、更新トークンを指定したりする必要はありません。 Workfront Fusionは、資格情報を使用してAdobe IMSからアクセストークンを取得し、必要に応じて更新します。

接続を作成すると、認証がチェックされ、MCP サーバーへの接続が初期化されます。 分析レポートを実行したり、AI プロバイダーを呼び出したりすることはありません。 接続が成功しても、特定のツールまたはデータビューがテクニカルアカウントに対して承認されていることを証明できません。

プロンプト、シナリオ入力テキスト、スクリーンショットに、クライアントのシークレット、アクセストークン、AI プロバイダーのキーを絶対に配置しない。

## Adobe Customer Journey Analytics MCP モジュールとそのフィールド

Adobe Customer Journey Analytics MCP モジュールを設定すると、Workfront Fusionに以下のフィールドが表示されます。 これらと共に、アプリやサービスのアクセスレベルなどの要因に応じて、追加のフィールドが表示される場合があります。 モジュール内の太字のタイトルは、必須フィールドを示します。

フィールドまたは関数の上にマップボタンが表示されている場合は、このボタンを使用すると、そのフィールドの変数や関数を設定できます。 詳しくは、[モジュール間での情報のマッピング](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)を参照してください。

![マップ切り替え](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

現在、Adobe Customer Journey Analytics MCP コネクタには1つのモジュールしかありません。 レポートおよびコンポーネント操作は、このモジュールで使用するツールです。 これらは個別のモジュールではありません。

### ユーザープロンプトの処理

このモジュールは、Customer Journey Analyticsに自然言語プロンプトを送信し、回答を返します。 AI モデルは、ユーザーが選択したツールを使用してリクエストを実行します。

このモジュールはインタラクティブではありません。 書き込み操作を実行する前に承認を求めるチャットセッションのように機能しません。 ビジネスプロセスに承認が必要な場合は、データを作成または変更するステップの前に、シナリオに承認を組み込んでください。

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL LLM キー] <i> （オプション、高度） </i></td>
   <td>
    <p>SelectがAI プロバイダーの鍵となる。 Fusion管理者がAdobe Managed AIを設定している場合にのみ、このフィールドを空白のままにします。</p>
    <ul>
     <li><p><b>OpenAIまたはAnthropic</b>: Selectは、プロバイダーとAPI キーを含むキーです。 モデルとトークンの設定は、キーの設定によって異なります。</p></li>
     <li><p><b>Amazon Bedrock</b>: Selectは、リージョン、アクセスキーID、およびシークレットアクセスキーを含むキーです。</p></li>
    </ul>
    <p>CJAの資格情報は、AI プロバイダーで認証されません。 プロバイダーが設定されていない場合、モジュールはエラーを返します。 プロンプトの処理には、AI プロバイダーから料金が発生する場合があります。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>Customer Journey Analytics アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-adobe-customer-journey-analytics-mcp-to-workfront-fusion" class="MCXref xref">Adobe Customer Journey Analytics MCPをWorkfront Fusionに接続する</a>」を参照してください。</p><p>接続を選択すると、モジュールはツールフィールドを読み込みます。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 読み取り専用ツール （サーバーヒント） &#x200B;]</td>
   <td><p>Selectは、プロンプトで使用できる読み取り専用ツールです。 使用可能なツールの数がフィールドラベルに表示されます。 それらをすべて選択するには、「**[!UICONTROL Select all]**」を選択します。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 書き込みツール （サーバーヒント） &#x200B;]</td>
   <td><p>Selectは、コンポーネントの作成や更新など、プロンプトで変更を加えるために使用できるツールです。 Selectは必要なツールのみを提供します。 使用可能なツールの数がフィールドラベルに表示されます。 それらをすべて選択するには、「**[!UICONTROL Select all]**」を選択します。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools with unknown permissions]</td>
   <td><p>このフィールドは、一部のツールに認識された読み取り専用の注釈がない場合にのみ表示されます。 これらのツールを有効にする前に、確認してください。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL プロンプトを入力してください]</td>
   <td><p>AIに実行させたい質問や操作を入力するか、マッピングします。 プロンプトは、最大10,000個のJavaScript文字列単位にできます。 絵文字を含む一部の文字が2としてカウントされます。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL データ ビューID]</td>
   <td><p>オプション。 データビューのIDを入力またはマッピングします。 モジュールは、AI モデルに対して、このIDを必要とするツールでこのIDを使用するように指示します。 これは、接続がアクセスできるデータを制限するものではありません。 アクセスはCJAによって制御されます。</p></td>
  </tr>
 </tbody>
</table>

#### ツール選択

* AI モデルは、選択したツールのみを使用できます。 ツールを選択しない場合、モデルにはツールがありません。 すべてのツールが許可されているわけではありません。
* プロンプトでツールについて言及しても、ツールは有効になりません。
* ツールリストは、接続されたサーバーから取得されます。 選択したツールが使用できなくなったり、グループを変更したりした場合は、モジュールを再度開いて選択範囲を更新します。
* グループは、サーバーからの注釈を反映します。 ツールが無害または許可されていることを保証するものではありません。 例えば、`setDefaultSessionDataViewId`などのツールは、サーバーが読み取り専用として分類する場合でも、永続的なサーバー状態を変更できます。 変更が必要な場合を除き、通常のレポート用に選択しないでください。
* 書き込むには、プロンプトで操作を明示的に要求し、必要なツールのみを選択します。 CJA権限は引き続き適用されます。 選択したツールのリストが適用されます。 プロンプトの指示は、同等のセキュリティ境界ではありません。

#### データビュー

**[!UICONTROL データビューID]** フィールドは、AI モデルをガイドします。 どのツールがどのデータビューにアクセスできるかは制限されません。

* 1つのデータビューで作業するには、フィールドにIDを入力し、プロンプトでデータビューを識別します。 監査証跡を確認して、実際に使用されたIDを確認します。
* 複数のデータビューを使用する場合は、プロンプトでそれらを特定し、それぞれを処理するか、最初のいくつか、または特定のものを処理するかを示します。 「**[!UICONTROL データビューID]**」フィールドを空白のままにします。 IDのリストだけでは、モデルにすべてを確認するように確実に指示するわけではありません。
* 比較可能であり、重複していないことを確認した場合を除き、異なるデータビューから合計を追加しないでください。

#### 出力

モジュールは、**[!UICONTROL Data]** コレクションでその結果を返します。

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>AI モデルの自然言語による最終回答。 保証されたレポートスキーマではありません。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>プロンプト、セッション識別子、タイミング、およびランタイムがレポートする際のツール呼び出しなど、実行に関する詳細。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls[]</code></td>
   <td>呼び出されたツール、引数、出力、成功したかどうか、シーケンス、タイミング。 監査証跡のツール名には、サーバープレフィックスを含めることができます。 例えば、<code>cja__runReport</code>はツールフィールドの<code>runReport</code>に対応します。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>概要カウント、ステータス、処理時間。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>オプション。 ランタイムがレポートするAI リクエストとトークンの数。 CJAのビジネス指標や請求明細ではありません。 カウントが欠落または部分的になる可能性があります。</td>
  </tr>
 </tbody>
</table>

レポートの結果を確認するには、最終的な回答だけでなく、ツールの呼び出しと監査証跡の出力を確認します。 CJA ツールを呼び出さずに応答を成功させることができます。

レポート APIが返すゼロは、そのデータビュー、指標、フィルター、期間に対する有効な結果です。 組織に分析データがないということではありません。 欠落している行、使用できないデータ、およびツールエラーはゼロではありません。

分析結果と監査証跡を機密データとして扱い、通常のアクセス、保持、共有制御を適用できます。

## 例

これらはサンプルプロンプトです。 結果は、権限とデータによって異なります。 プレースホルダーは、使用が許可されている値に置き換えます。 ツールフィールドの各例にリストされているツールをSelectし、書き込みツールと不明な権限ツールを選択しないままにします。

### 例：アクセス可能なデータビューの発見

`findDataViews` ツールをSelectし、次のプロンプトを使用します。

```text
List the CJA data views accessible to this connection.
Return their actual names and IDs.
Report errors or empty results honestly.
Do not create or modify anything.
```

### 例：指標とディメンションの確認

`findMetrics`および`findDimensions` ツールをSelectし、次のプロンプトを使用します。

```text
For data view <DATA_VIEW_ID>, retrieve up to five metrics and five
dimensions. Return the actual names and IDs, grouped by type.
Use only retrieved results. Do not create or modify anything.
```

### 例：日次レポートの実行

`describeCja`、`findMetrics`、`findDimensions`および`runReport`のツールをSelectし、次のプロンプトを使用します。

```text
For data view <DATA_VIEW_ID>, discover an available count metric
and daily time dimension. Run a daily report from <START_DATE>
through <END_DATE>, inclusive, using the tool's supported date format.

Return the actual data-view ID, metric and dimension names and IDs,
the exact date range, and the daily values.
Do not invent values or substitute missing data with zero.
Report any error or missing required component.
Do not create or modify anything.
```

明示的な日付を使用し、データが含まれていることがわかっている期間を使用します。

## トラブルシューティング

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe IMSトークンを取得できません</td>
   <td>クライアント ID、クライアントの秘密鍵、スコープ、および組織を確認します。 Adobe Developer Consoleの資格情報からスコープをコピーします。 資格情報をサポートスレッドに貼り付けないでください。</td>
  </tr>
  <tr>
   <td role="rowheader">認証または権限エラーが発生しました</td>
   <td>テクニカルアカウントの製品プロファイル、MCP アクセス、リクエストしたアクションの基礎となるCJA権限を確認します。 権限を変更したら、Adobe MCP権限ガイドの指示に従って再接続します。</td>
  </tr>
  <tr>
   <td role="rowheader">ツールフィールドが読み込まれないか、選択したツールが使用できなくなりました</td>
   <td>接続を確認し、モジュールを再度開いて、ツールの選択を更新します。</td>
  </tr>
  <tr>
   <td role="rowheader">このモジュールは、Adobe Managed AIにゲートウェイ URLとAPI キーが必要なエラーを返します</td>
   <td>Fusion管理者にAdobe Managed AIの設定を依頼するか、モジュールでサポートされているLLM キーを選択します。 これらはCJAの資格情報ではありません。</td>
  </tr>
  <tr>
   <td role="rowheader">応答は友好的ですが、CJAの結果はありません</td>
   <td>監査証跡を確認する： Selectは、リクエストに必要なツールのみです。 挨拶にCJAは必要ありません。</td>
  </tr>
  <tr>
   <td role="rowheader">レポートは成功しますが、0が表示されます</td>
   <td>CJA Workspaceのデータビュー、指標、フィルター、日付は同じです。 すべてのデータが空であると仮定しないでください。</td>
  </tr>
  <tr>
   <td role="rowheader">1つのデータビューのみがクエリされますが、複数のデータビューが一覧表示されます</td>
   <td>各データビューを確認し、範囲を制限するようにプロンプトに指示します。 監査証跡で各ツール呼び出しの<code>dataViewId</code>を確認してください。</td>
  </tr>
  <tr>
   <td role="rowheader">プロンプトの実行中にトークンが期限切れになります</td>
   <td>監査証跡を確認し、再試行する前に接続を検証します。 モジュールは、401 エラーの後にプロンプトを自動的に再生しません。以前の呼び出しでは、既に書き込まれたデータがある可能性があります。</td>
  </tr>
 </tbody>
</table>

## 制限事項

* モジュールは、ツールリストの1 ページをサーバーから読み取ります。 サーバーのカタログに複数のページがある場合、後のページのツールが表示されない場合があります。
* ツールの実行は、AI プロバイダーとモデル、ツールスキーマ、権限、データによって異なります。 ツールの呼び出し数、時間、トークンのコストは異なります。
* 書き込みワークフローは自動的に実行されます。 Workfront Fusionでは、一般的な承認ステップやロールバックは提供されていません。

