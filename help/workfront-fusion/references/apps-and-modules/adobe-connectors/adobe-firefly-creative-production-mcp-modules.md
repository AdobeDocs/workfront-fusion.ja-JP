---
title: Adobe Firefly Creative実稼動MCP モジュール
description: Adobe Firefly Creative Production MCP モジュールを使用すると、Workfront Fusion シナリオから自然言語のプロンプトを送信し、AI モデルで選択したFirefly Creative Production ツールを使用できます。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: ee2719b9b3452b9203f2d0f4a550c87ff8a3b433
workflow-type: tm+mt
source-wordcount: '2087'
ht-degree: 6%
---
# Adobe Firefly Creative実稼動MCP モジュール

Adobe Workfront FusionでAdobe Firefly Creative本番環境のMCP コネクタを使用して、Firefly Creative本番環境ツールで自然言語リクエストを処理します。

コネクターは、接続されたFirefly Model Context Protocol （MCP）サーバーを通じて使用できるツールを検出します。 モジュールがリクエストに使用できるツールを選択できます。 Adobe アカウントで使用できるツールとモジュールで選択したツールに応じて、リクエストで次の操作を行うことができます。

* ワークフローとアクションの詳細。
* ワークフローの作成と検証：
* 実行を送信し、進行状況を確認します。
* 出力URLを取得します。
* サーバーのツールがサポートしている場合は、編集可能なワークフロードラフトを保存します。

このコネクタは、Firefly Creative実稼動環境を対象としています。 これはFirefly Boards コネクタではなく、すべてのCreative Cloud アプリケーションの一般的なコネクタではありません。

Fusion シナリオのMCPについて詳しくは、[AI プロンプトをシナリオに追加する](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md)を参照してください。

<!-- BECKY CHECK ME: The request asks you to confirm the customer-facing name of the connector, its beta or release status, its availability, its access requirements, and screenshots with the product and engineering owners before publication. Confirm each item, and add a beta note at the top of the article if the connector is released as a beta. -->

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
   <td role="rowheader">製品</td> 
   <td>
   <p>組織が Workfront Automation および Integration を含まない Select またはPrime Workfront パッケージを持っている場合は、Adobe Workfront Fusion を購入する必要があります。</p>
   <p>また、この記事の<a href="#prerequisites">前提条件</a>の説明に従って、Adobe Firefly Creativeの実稼動環境へのアクセス権も必要です。</p>
   </td> 
  </tr>
 </tbody> 
</table>

この表の情報について詳しくは、[ドキュメントのアクセス要件](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

Adobe Firefly Creative実稼動MCP モジュールを使用する前に、次の要件を満たしている必要があります。

* このコネクタが有効になっている環境でのAdobe Workfront Fusionへのアクセス。
* 要求された操作に必要なFirefly Creative実稼動アクセス権と権限を持つAdobe アカウント。
* ワークフローを実行するために必要なクレジットまたは使用権限。
* Fusion管理者が設定したAdobe Managed AI アクセス、またはモジュールの詳細設定で選択したサポートされているLLM キー。

Fireflyの認証とLLMの認証情報は、異なる目的に使用されます。 LLM キーを選択しても、Firefly ツールへのアクセス権は付与されません。

## Adobe Firefly Creative Production MCPとWorkfront Fusionの連携

1. **[!UICONTROL Adobe Firefly Creative実稼動MCP]** > **[!UICONTROL ユーザープロンプトの処理]**&#x200B;をシナリオに追加します。
1. 「**[!UICONTROL 接続]**」フィールドの横にある「**[!UICONTROL 追加]**」をクリックします。
1. **[!UICONTROL 接続を作成]** ウィンドウで、次のフィールドに入力します。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
      <tr>
        <td role="rowheader">接続名</td>
        <td>
          <p>この接続の名前を入力します。</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">環境</td>
        <td>
          <p>実稼動環境と非実稼動環境のどちらに接続するかを選択します。</p>
        </td>
      </tr>
      <tr>
        <td role="rowheader">タイプ</td>
        <td>
          <p>サービスアカウントと個人アカウントのどちらに接続するかを選択します。</p>
        </td>
      </tr>
    </tbody>
   </table>

1. 「**[!UICONTROL 続行]**」をクリックします。
1. 認証フローに従い、適切なAdobe アカウントでログインし、アクセスを認証します。
1. モジュールに戻り、接続用に読み込まれたツールを確認します。

Workfront Fusionは、OAuth クライアントの登録とトークン管理を処理します。 アクセストークン、クライアント ID、クライアント秘密鍵、またはAPI キーを入力しないでください。 接続する前に、管理者がこのフローの設定を完了している必要があります。

認証に失敗した場合、または想定しているツールが表示されない場合は、管理者にアクセス権と環境の設定を確認します。

<!-- BECKY CHECK ME: The Environment and Type fields are described the same way as in the Adobe Fusion MCP connection. The screenshot shows only the selected values (Production and Service account). Confirm the available options for each field, and whether a personal account is supported. -->

## Adobe Firefly Creative実稼動MCP モジュールとそのフィールド

### ユーザープロンプトの処理

このアクションモジュールは、選択したLLMと、許可するFirefly Creative実稼動ツールを使用して、プロンプトを処理します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL LLM キー] <i> （オプション、高度） </i></td> 
   <td> <p>Fusion管理者が設定したAdobe Managed AIを使用するには、このフィールドを空のままにします。 独自のキーを使用するには、既存のOpenAI キー、Anthropic キー、またはAmazon Bedrock キーを選択するか、<b>[!UICONTROL Add]</b>をクリックしてキーを作成します。</p><p>Firefly ログインは、LLM資格情報とは別のものです。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Connection]</td> 
   <td> <p>モジュールがツールの検索と呼び出しに使用するAdobe Firefly Creative実稼動接続。 手順については、この記事の「<a href="#connect-adobe-firefly-creative-production-mcp-to-workfront-fusion" class="MCXref xref">Adobe Firefly Creative実稼動MCPをWorkfront Fusion</a>に接続する」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 読み取り専用ツール &#x200B;] <i> （オプション） </i></td> 
   <td> <p>サーバーが読み取り専用として識別するツールを選択します。 現在表示されているすべてのツールを選択するには、<b>すべてを選択</b>します。</p><p>リストされたツールの数がフィールドのラベルに表示されます。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 書き込み/削除ツール &#x200B;] <i> （オプション） </i></td> 
   <td> <p>サーバーが読み取り専用として識別しないツールを選択します。 これらの操作は、データの変更やワークフローの実行が可能です。 現在表示されているすべてのツールを選択するには、<b>すべてを選択</b>します。</p><p>リストされたツールの数がフィールドのラベルに表示されます。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL その他のツール （不明な権限） &#x200B;] <i> （オプション） </i></td> 
   <td> <p>認識された読み取り専用の注釈を持たないツールを選択します。 このフィールドは、そのようなツールが使用可能な場合にのみ表示されます。 ツールを有効にする前に、これらのツールがどのように動作するかを確認します。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL プロンプトを入力してください]</td> 
   <td> <p>ワークフローの検索、構成、実行を記述します。 最大長は10,000 JavaScript文字列単位です。 多くの絵文字を含む一部の文字は、2つのユニットとしてカウントされます。</p><p>必要なときに、実行または公開を明示的にリクエストできます。 ワークフローを実行すると、クレジットを使用できます。 非同期実行では、実行が完了する前にバッチ IDを返すことができます。</p> </td> 
  </tr> 
 </tbody> 
</table>

**[!UICONTROL 詳細設定を表示]**&#x200B;を選択すると、**[!UICONTROL LLM キー]** フィールドが表示されます。

<!-- BECKY CHECK ME: The screenshot does not show the Other tools (unknown permissions) field, because it appears only when the server returns tools without a read-only annotation. Confirm its label, and confirm the order of the fields. Also confirm that the tool lists are not required. -->

ツールリストは、サーバーの可用性とアカウントのアクセスによって異なります。 各セレクターのラベルに表示されるツールの数。

#### モジュールで使用できるツールを選択します

* モジュールは、選択したツールのみを使用できます。
* カテゴリを空のままにすると、そのカテゴリのツールをモジュールで使用できなくなります。
* すべてのカテゴリを空のままにすると、モジュールはツールなしでプロンプトを処理します。 すべてのツールにアクセスできるわけではありません。
* **[!UICONTROL すべてを選択]**&#x200B;は、現在そのカテゴリにリストされているすべてのツールを選択します。 後で追加されるツールは自動的には含まれません。
* 選択したツールが使用できなくなったり、別のカテゴリに移動したりした場合は、モジュールをもう一度開いて選択範囲を確認します。

>[!NOTE]
>
>サーバーの注釈はツールの分類に役立ちますが、権限を保証するものではありません。 シナリオに必要なツールのみを有効にします。

#### 出力

モジュールは、**[!UICONTROL Data]**&#x200B;の下に次の情報を返します。 シナリオの後続のモジュールでマッピングできます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!UICONTROL Response] （<code>data.response</code>）</td> 
   <td> <p>最後のテキスト応答。 その内容は、プロンプトとツールの結果によって異なります。 URLや構造化JSONである必要はありません。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL 監査証跡] （<code>data.auditTrail</code>）</td> 
   <td> <p>引数、結果、タイミング、成功情報など、プロンプトの処理方法やツールの呼び出しに関する詳細。 組織のデータ処理要件に従って、これらの詳細を処理します。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL Summary] （<code>data.summary</code>）</td> 
   <td> <p>ツール呼び出しの数、処理時間、実行ステータス。 <code>partial_success</code>の結果を含め、概要を応答と監査証跡と共に確認します。</p> </td> 
  </tr> 
  <tr> 
   <td>[!UICONTROL LLMの使用状況] （<code>data.usage</code>）</td> 
   <td> <p>オプション。 観察されたLLM応答からのトークン使用合計。 これは、Fusionが監視できないFirefly サーバー内でのプロバイダーの請求、Firefly クレジットの使用、またはLLM アクティビティではありません。</p> </td> 
  </tr> 
 </tbody> 
</table>

##### LLM使用フィールド

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td><code>status</code></td> 
   <td> <p>次のいずれかです。</p><ul><li><code>complete</code>：観察されるすべてのリクエストは、すべてのメイントークン数でカバーされます。</li><li><code>partial</code>：一部の使用情報がありません。</li><li><code>unavailable</code>：リクエストは確認されましたが、使用可能な使用状況は報告されませんでした。</li><li><code>not_applicable</code>:LLM リクエストは観察されませんでした。</li></ul> </td> 
  </tr> 
  <tr> 
   <td><code>llmRequests</code></td> 
   <td> <p>ランタイムが観測したLLM要求の数。</p> </td> 
  </tr> 
  <tr> 
   <td><code>requestsWithUsage</code></td> 
   <td> <p>使用可能なトークン使用情報を持つ監視リクエストの数。</p> </td> 
  </tr> 
  <tr> 
   <td><code>inputTokens</code>, <code>outputTokens</code>, <code>totalTokens</code></td> 
   <td> <p>合計数。 監視されたリクエストがそのカウントを報告しない場合、または監視されたリクエストがない場合、各カウントは<code>null</code>です。 レポートされたゼロはゼロのままです。</p> </td> 
  </tr> 
  <tr> 
   <td><code>cacheReadInputTokens</code>, <code>cacheWriteInputTokens</code></td> 
   <td> <p>キャッシュされたトークンのオプション数。 リクエストで番号が報告されない場合、これらのフィールドは省略されます。 一部のリクエストのみが数値を報告する場合は<code>null</code>、すべてのリクエストが数値を報告する場合は数値です。 これらのカウントを合計に追加しないでください。</p> </td> 
  </tr> 
 </tbody> 
</table>

キャッシュフィールドが`null`の場合、メイン使用ステータスは`complete`になる可能性があります。 使用ステータスは、実行ステータスとは独立しています。 ランタイムが使用状況の情報を提供しない場合、使用状況コレクションはゼロを示す代わりに存在しません。

## モジュールの実行方法

* **一部の操作は非同期です。** リクエストは、出力が使用可能になる前にバッチ IDを返すことができます。 長いジョブの場合は、別の実行を使用してリクエストを送信し、後でステータスを確認して、バッチ IDを保存します。 このデザインのURLのみを含む応答に依存しないでください。
* **エラーが発生すると、モジュールエラーが発生します。** 認証、検証、および失敗したランタイム処理は、出力バンドルの代わりにモジュールエラーを生成する可能性があります。 Fusion エラー処理ルートを使用します。
* **応答は成功を証明しません。** 一部の操作が失敗した場合でも、モジュールは応答を返すことができます。 応答を使用する前に、概要、監査証跡、ツール結果を確認します。
* **出力URLはダウンロードされたファイルではありません。** コネクタは、バイナリファイルではなく、テキストとツールの結果を返します。 ファイルをFusionに取り込むには、URLをダウンロードするHTTP モジュールを追加します。
* **ワークフローを実行すると、クレジットを使用できます。** 画像の生成とワークフローの実行では、クレジットを使用できます。 アカウントに適用される使用状況と使用権限を確認します。 LLM トークンの使用は、Fireflyの請求またはクレジットレポートではありません。
* **プロンプトの指示は、1回の実行を保証するものではありません。** 1つのバッチのみを送信するなどのプロンプトの指示は、リクエストが正確に1回処理されることを保証するものではありません。 シナリオ内の再試行および重複リクエストを制御します。
* **処理に制限があります。** 処理には、シナリオの実行制限に加えて、ツール、反復、出力長の制限があります。 モジュールが制限なしでポーリングすると仮定しないでください。

## 例

### ワークフローを実行せずに発見

ワークフローを見つける際に必要な読み取り専用ツールを選択し、次のようなプロンプトを入力します。

```text
List the Firefly Creative Production workflows available to my account.
Summarize what each workflow does and what inputs it requires.
Do not create, modify, submit, or publish anything.
```

### 画像を1つ要求

ワークフローを構成または選択する必要があるツールを選択し、ワークフローを検証して送信し、進行状況を確認して、出力を取得します。 ツールの名前と使用状況は異なる場合があります。 次のようなプロンプトを入力します。

```text
Generate one photorealistic image of a black dog on a sunny windowsill.
Submit one generation batch only and check that same batch for completion
within the available execution limits. Do not publish or submit another
generation.

On success, return only the actual downloadable image URL as plain text,
without Markdown, quotes, labels, or explanation. Never invent a URL or
return a workflow or status-page URL instead.

If the run fails or times out, report the failure honestly instead of
returning a URL. Do not generate another image to recover.
```

### Workfront タスクの更新から画像を生成

この例では、`/firefly `個のトリガーで始まるタスクの更新が画像を生成します。 Fusionは結果をダウンロードし、タスクにアップロードし、完了更新を追加します。

このシナリオでは、次のフローを使用します。Workfront task update > command filter > read task > Firefly MCP > HTTP download > Workfront document upload > completion update。

1. シナリオに&#x200B;**[!UICONTROL Workfront]** > **[!UICONTROL Watch Events]**&#x200B;を追加します。 **[!UICONTROL Note]** レコードタイプ、**[!UICONTROL 新しい状態]** イベント、**[!UICONTROL 新しいレコードのみ]**&#x200B;に設定します。
1. `newState.noteText`が`/firefly `で始まり`newState.taskID`が空でないことを必要とするフィルターを追加します。
1. `newState.taskID`を使用してタスクを読み取るモジュールを追加します。
1. **[!UICONTROL Adobe Firefly Creative実稼動MCP]** > **[!UICONTROL ユーザープロンプトの処理]** モジュールを追加します。 Fireflyが必要とするリクエストとタスクコンテキストを渡します。 マッピングされたテキストは、シナリオのルールを変更する権限ではなく、リクエストのコンテンツとして扱います。
1. Fireflyの結果を確認します。 生成が成功し、応答がダウンロード可能な画像の有効な許可URLである場合にのみ続行します。
1. ファイルをダウンロードするHTTP モジュールを追加します。 Workfrontの資格情報をアセットホストに送信しないでください。 想定されるホスト、コンテンツの種類、サイズを検証します。
1. 元の`newState.taskID`を使用して、ダウンロードしたファイル名とバイナリデータをタスクにアップロードするモジュールを追加します。
1. アップロードが成功したら、タスクの完了更新を作成するモジュールを追加します。 フィルターが一致するため、`/firefly`で更新を開始しないでください。

例えば、ユーザーは次の更新をタスクに追加します。

```text
/firefly Generate one photorealistic image of a black dog on a sunny windowsill.
```

その後、依頼者はタスクの「ドキュメント」エリアでアップロードされたドラフトを確認できます。 オーディエンスは、コンテンツを公開する前に、画像を確認する必要があります。

実稼動用の場合は、発信元のメモのIDを使用して各リクエストを予約し、同時実行で機能する重複保護を使用します。 送信されたバッチのIDを保存します。再試行またはタイムアウトは、別の生成を送信する代わりにステータスチェックを再開します。

<!-- BECKY CHECK ME: The example scenario is from the request's draft. Confirm the module names and field labels (Watch Events, Note, New state, New Record Only, and the task, document upload, and update modules) against the current Workfront connector, and add a screenshot of the scenario if one is available. -->

## トラブルシューティング

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">ワークフローがまだ実行中です</td> 
   <td> <p>一部のクリエイティブ操作は非同期です。 より長いジョブの場合は、1回の実行でリクエストを送信し、後の実行でステータスを確認します。 実行間にバッチ IDを保存します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">モジュールがエラーを報告します</td> 
   <td> <p>認証、検証、および失敗したランタイム処理によって、モジュールエラーが発生する可能性があります。 シナリオにFusion エラー処理ルートを追加します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">モジュールは応答を返しますが、一部の操作が失敗しました</td> 
   <td> <p>概要、監査証跡、ツールの結果を確認します。 応答だけでは、画像が生成またはアップロードされたことを示すことはできません。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URLはあるが、Fusionにはファイルがない</td> 
   <td> <p>コネクタはファイルをダウンロードしません。 URLをダウンロードするHTTP モジュールを追加します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">選択したツールは使用できません</td> 
   <td> <p>モジュールを開き、使用可能なツールを更新し、選択範囲を更新します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ワークフローが1つ以上のモジュール実行に時間がかかる</td> 
   <td> <p>処理には、シナリオの実行制限に加えて、ツール、反復、出力長の制限があります。 実行間で作業を分割し、バッチ IDを保存します。</p> </td> 
  </tr> 
 </tbody> 
</table>
