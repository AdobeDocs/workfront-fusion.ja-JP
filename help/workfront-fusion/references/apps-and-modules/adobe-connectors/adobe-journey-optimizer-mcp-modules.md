---
title: Adobe Journey Optimizer MCP モジュール
description: Adobe Journey Optimizer MCP モジュールは、AI モデルと選択したツールを使用して、Adobe Journey Optimizerに自然言語プロンプトを送信します。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 17e9a8162746f231b1751b34a50e705846812b36
workflow-type: tm+mt
source-wordcount: '3131'
ht-degree: 7%
---
# Adobe Journey Optimizer MCP モジュール

<!-- BECKY CHECK ME: The request says customer production availability, approved beta labeling, and a successful customer-facing example still need owner confirmation. The manifest marks the app as beta (version 1.2.0). Do not publish this article, announce availability, or add a release date until the owner confirms. Also confirm whether this article must identify the connector as beta, and add a beta note like the one in the GitHub Copilot Agent modules article if so. -->

Adobe Workfront Fusion シナリオでは、Adobe Journey Optimizer MCP モジュールを使用して、Adobe Journey Optimizerに自然言語プロンプトを送信できます。 AI モデルは、明示的に選択したAdobe Journey Optimizer ツールのみを使用して、リクエストを実行します。 そして、応答と実行の詳細をシナリオの後のステップにマッピングできます。

コネクタは1つのモジュールを提供します。**ユーザープロンプトを処理**。 Adobe Journey Optimizerの各オペレーションに個別のモジュールは提供されません。 使用可能な操作は、接続されたサービスが提供するツール、選択するツール、接続のテクニカルアカウントの権限によって異なります。

他のアプリケーションのMCP サーバーへの接続について詳しくは、[AI プロンプトをシナリオに追加する](/help/workfront-fusion/create-scenarios/add-modules/add-an-ai-prompt-to-your-scenario.md)を参照してください。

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

Adobe Journey Optimizer MCP モジュールを使用するには、次が必要です。

* Adobe Developer ConsoleからのAdobe Journey Optimizer OAuth サーバー間の資格情報。 資格情報のクライアント ID、クライアント秘密鍵、およびスコープを安全に提供できる管理者は、資格情報を承認する必要があります。
* 使用するツールに必要なAdobe Journey Optimizer製品のプロファイル、ロール、サンドボックス、操作アクセス権を持つ、その資格情報のテクニカルアカウント。<!-- BECKY CHECK ME: The handoff says the exact credential, product-profile, role, and sandbox grants need confirmation from the AJO owner. There is no universal scope list or role recipe. Add the confirmed requirements and any support links. -->
* 選択したツールが必要なサンドボックスの正確な名前です。
* 別のAI プロバイダーの設定。 Fusion管理者がAdobe Managed AIを設定するか、AI プロバイダーのLLM キーを選択します。 詳しくは、[AI プロバイダー](#ai-provider)を参照してください。
* 組織の承認により、使用するAI プロバイダーにプロンプト、ツール情報、結果を送信し、選択したツールが実行する操作を実行します。

資格情報の作成について詳しくは、次を参照してください。

* [Adobe Journey Optimizerの最初のAPI呼び出し](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/connect-systems/apis/first-api-call)
* [Adobe Journey Optimizer認証リファレンス](https://developer.adobe.com/journey-optimizer-apis/references/authentication)

## Adobe Journey Optimizer MCPとWorkfront Fusionの連携 {#connect-adobe-journey-optimizer-mcp-to-workfront-fusion}

Adobe Journey Optimizerへの接続は、Adobe Journey Optimizer MCP モジュール内から直接作成できます。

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
      <td>実稼動環境と非実稼動環境のどちらに接続しているかを問わず、Selectを使用します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Type]</td>
      <td>サービスアカウントと個人アカウントのどちらに接続するかを選択します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>Adobe Developer ConsoleにAdobe Journey Optimizer OAuth Server-to-Server資格情報のクライアント IDを入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td>Adobe Developer ConsoleのAdobe Journey Optimizer OAuth サーバー間資格情報のクライアント秘密鍵を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Scopes]</td>
      <td>Adobe Journey Optimizer OAuth サーバー間の資格情報に対してAdobe Developer Consoleが一覧表示する正確な範囲を入力します。 それらを区切るコンマまたはスペースを保持します。 構成したスコープ、Customer Journey Analyticsなどの別の製品のスコープ、または<code>openid</code>や<code>AdobeID</code>などのユーザーOAuth スコープは入力しないでください。</td>
     </tr>
    </tbody>
   </table>

1. 「**[!UICONTROL 続行]**」をクリックして接続を作成し、モジュールに戻ります。

<!-- BECKY CHECK ME: The handoff lists the S2S connection fields as Connection name (platform), Client ID, Client Secret, and Scopes. It does not mention Environment and Type, which Fusion adds to other connections. I included them using the standard wording. Confirm against the connection dialog, and confirm whether the connection selector also needs a connection type step. -->

この接続では、ブラウザーのログインは使用されません。 接続にアクセストークンまたは更新トークン、リダイレクト URI、組織ID、カスタムサーバーアドレス、サンドボックスを入力しないでください。 Workfront Fusionは資格情報を使用してAdobe IMSからアクセストークンを取得し、必要に応じて更新します。

接続を作成すると、Workfront Fusionはトークンを取得できること、およびAdobe Journey Optimizer MCP サービスを使用してセッションを開始できることを確認します。 Adobe Journey Optimizer ツールを実行したり、AI プロバイダーを呼び出したりすることはありません。 接続が成功しても、テクニカルアカウントが特定のツールまたはサンドボックスを使用する権限を持っていることを証明できません。

>[!IMPORTANT]
>
>プロンプト、サンドボックス名フィールド、シナリオ入力テキスト、スクリーンショットに、クライアントのシークレット、アクセストークン、AI プロバイダーキーを絶対に配置しない。

モジュールの&#x200B;**[!UICONTROL 接続]** フィールドでは、サーバー間の接続のみが提供されます。 ユーザーOAuthは提供されません。

<!-- BECKY CHECK ME: The handoff says saved OAuth connections are not converted or deleted, but it has not been established that every existing scenario that uses an OAuth connection still opens and saves in the deployed editor. Get approved wording from the product owner about existing OAuth scenarios before publishing. Do not promise migration. -->

## Adobe Journey Optimizer MCP モジュールとそのフィールド

Adobe Journey Optimizer MCP モジュールを設定すると、Workfront Fusionに以下のフィールドが表示されます。 これらと共に、アプリやサービスのアクセスレベルなどの要因に応じて、追加のフィールドが表示される場合があります。 モジュール内の太字のタイトルは、必須フィールドを示します。

フィールドまたは関数の上にマップボタンが表示されている場合は、このボタンを使用すると、そのフィールドの変数や関数を設定できます。 詳しくは、[モジュール間での情報のマッピング](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)を参照してください。

![マップ切り替え](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

現在、Adobe Journey Optimizer MCP コネクタには1つのモジュールしかありません。 Adobe Journey Optimizerが提供する操作は、このモジュールが使用するツールです。 これらは個別のモジュールではありません。

### ユーザープロンプトの処理

このモジュールは、Adobe Journey Optimizerに自然言語プロンプトを送信し、回答を返します。 AI モデルは、ユーザーが選択したツールを使用してリクエストを実行します。

このモジュールはインタラクティブではありません。 アクションを実行する前に承認を求めるチャットのように機能しません。 ビジネスプロセスに承認が必要な場合は、ユーザープロンプトモジュールを処理する前に、シナリオに承認を組み込みます。

<table style="table-layout:auto"> 
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td><p>Adobe Journey Optimizer アカウントをWorkfront Fusionに接続する方法については、この記事の「<a href="#connect-adobe-journey-optimizer-mcp-to-workfront-fusion" class="MCXref xref">Adobe Journey Optimizer MCPをWorkfront Fusionに接続する</a>」を参照してください。</p><p>接続を選択すると、モジュールはツールフィールドを読み込みます。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL サンドボックス名]</td>
   <td><p>オプション。 プロンプトを使用するAdobe Journey Optimizer サンドボックスの正確な名前を入力するか、マッピングします。 これはテキストフィールドであり、リストではありません。 詳しくは、この記事の「<a href="#sandbox-name" class="MCXref xref"> サンドボックス名</a>」を参照してください。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 読み取り専用ツール （サーバーヒント） &#x200B;]</td>
   <td><p>Selectは、Adobe Journey Optimizer MCP サービスが読み取り専用としてラベル付けし、プロンプトが使用できるツールです。 使用可能なツールの数がフィールドラベルに表示されます。 それらをすべて選択するには、<b>[!UICONTROL Select all]</b>を選択します。 Selectは、プロンプトに必要なツールのみを表示します。 サービスの読み取り専用ラベルは、ツールがデータを変更できないという保証ではなく、ヒントです。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 書き込みツール （サーバーヒント） &#x200B;]</td>
   <td><p>Selectのツールを使用すると、プロンプトで項目の作成や更新などの変更を行うことができます。 使用可能なツールの数がフィールドラベルに表示されます。 Selectが書き込みツールとして使用できるのは、必要なアクションが書き込みツールであり、ビジネスプロセスで書き込みツールが許可されている場合のみです。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Tools with unknown permissions]</td>
   <td><p>このフィールドは、Adobe Journey Optimizer MCP サービスが、読み取り専用または書き込みツールとしてラベル付けされていないツールを提供する場合にのみ表示されます。 ツールを選択する前に、各ツールを個別に確認します。 これらのツールが読み取り専用であると仮定しないでください。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL プロンプトを入力してください]</td>
   <td><p>AIに実行させたいタスクを入力するかマッピングします。 プロンプトを空白にすることはできません。 最大10,000個のJavaScript文字列単位を使用できます。先頭と末尾のスペースが削除される前にカウントされます。 絵文字を含む一部の文字は、2つの単位としてカウントされます。 タスクの正確な内容、タスクに必要なコンテキスト、意図するアクションを記述します。</p></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL LLM キー] <i> （オプション、高度） </i></td>
   <td>
    <p>SelectがAI プロバイダーの鍵となる。 このフィールドを空白のままにすると、モジュールはAdobe Managed AIを使用します。このAIは、Fusion管理者が設定している必要があります。 詳しくは、この記事の「<a href="#ai-provider" class="MCXref xref">AI プロバイダー</a>」を参照してください。</p>
   </td>
  </tr>
 </tbody>
</table>

<!-- BECKY CHECK ME: Field order and labels come from the writer handoff, not from a screenshot. Confirm the exact labels (including Sandbox name and the (server hint) suffixes), the order of the fields, and whether LLM key appears first in the dialog as it does in the Customer Journey Analytics MCP module. Screenshots of the deployed module are still needed. -->

### ツール選択 {#tool-selection}

* AI モデルは、選択したツールのみを使用できます。 ツールを選択しない場合、モデルにはツールがありません。 すべてのツールが許可されているわけではありません。
* プロンプトでツールについて言及しても、ツールは有効になりません。
* 接続を選択すると、モジュールは接続されたサービスからツールのリストを読み取ります。 表示されるツールは変更できます。 選択したツールが使用できなくなったり、別のグループに移動したりする場合は、モジュールを再度開いて、ツールを再度選択します。
* 読み取り専用、書き込み、および不明なグループは、サービスのラベルを反映します。 これは認可の決定ではない。 読み取り専用グループのツールは無害であることが証明されていません。
* プロンプトは、実行できるツールを選択した場合にのみ、何かを作成、更新、公開、アクティベート、実行、削除などのアクションを要求できます。 モジュールは、アクションの前に確認を求めません。 許可されたツールは、別の承認ステップなしでシナリオ中に実行できます。
* すべてのツールを選択しないでください。 Selectは、プロンプトに必要な最小セットを提供します。
* ツールを選択しなくても、モジュールは接続を検証し、AI プロバイダーを呼び出します。 接続の無料テストではなく、AI プロバイダーが料金を請求できます。

### サンドボックス名 {#sandbox-name}

「**[!UICONTROL サンドボックス名]**」フィールドは、プロンプトに1つのサンドボックスを提供します。

| 状況 | モジュールの機能 |
| --- | --- |
| サンドボックス名を入力します | Workfront Fusionは、リクエストごとにサンドボックス名をAdobe Journey Optimizer MCP サービスに送信し、その名前を必要とするツールのサンドボックス引数に使用するようにAI モデルに指示します。 |
| フィールドを空白のままにします | Workfront Fusionはサンドボックス名を送信しません。 AI モデルは、ツールが必要な場合にプロンプトが提供するサンドボックス名と完全に一致する名前を使用します。 |
| ツールにはサンドボックスが必要です。指定がないか、名前が不明確です | AI モデルはそのツールを呼び出さず、応答は正確なサンドボックス名を求めます。 モジュールは返信を待ちません。 フィールドまたはプロンプトにサンドボックス名を追加し、シナリオを再度実行します。 |
| フィールドとプロンプト名は異なるサンドボックスです | AI モデルには、サンドボックス名をフィールドから保持するように指示されます。 このような対立を避ける。 |

次の点に留意してください。

* タイトルやIDではなく、正確なサンドボックス名を入力します。 名前は、先頭と末尾のスペースを削除する前に、最大256文字までです。 印刷可能なASCII文字のみを含めることができます。 タブ、改行、その他の制御文字は使用できません。
* フィールドに複数のサンドボックス名を入力しないでください。 複数のサンドボックスを操作するには、選択したツールがサンドボックスをサポートしている場合は、フィールドを空白のままにして、プロンプト内の各サンドボックスに名前を付けます。
* サンドボックス名を変更したら、ツールの選択を確認します。
* サンドボックス名を入力しても、そのサンドボックスを使用する権限がテクニカルアカウントに与えられることはなく、AI モデルがすべてのツール呼び出しで名前を正しく使用することが保証されるわけではありません。 ツールが応答の詳細で使用する引数を確認します。
* 古いバージョンの接続またはモジュールで入力したサンドボックス名は無視されます。

### AI プロバイダー {#ai-provider}

モジュールが使用するAI プロバイダーは、Adobe Journey Optimizerの資格情報とは別のものです。 クライアント ID、クライアント秘密鍵、およびスコープはAI プロバイダーで認証されず、LLM キーはテクニカルアカウントに権限を与えません。 AI プロバイダーが設定されていない場合、モジュールはエラーを返します。 プロンプトの処理には、AI プロバイダーから料金が発生する場合があります。

* **Adobe Managed AI:** **[!UICONTROL LLM キー]** フィールドを空白のままにすると、モジュールはこのプロバイダーを使用します。 Fusion管理者が設定します。 管理者がAdobe Managed AIを設定していない場合、空白のLLM キーは機能しません。
* **OpenAIまたはAnthropic:** Selectは、プロバイダーとそのAPI キーを含むLLM キーです。
* **Amazon Bedrock:** Selectは、リージョン、アクセスキーID、およびシークレットアクセスキーを含むLLM キーです。

<!-- BECKY CHECK ME: Confirm the LLM key dialog and the approved models and data handling with the owner, and confirm what to tell users about the administrator's Adobe Managed AI settings. The handoff says not to publish model names, regional availability, pricing, or entitlement claims without owner confirmation. -->

### モジュール出力

モジュールは、**[!UICONTROL Data]** コレクションでその結果を返します。

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader"><code>data.response</code></td>
   <td>AI モデルの回答のテキスト。 テキスト回答は、記述した操作が成功したことを証明するものではありません。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail</code></td>
   <td>実行のレコード：セッション ID、元のプロンプト、開始時間、終了時間、合計期間、ステータス、最終応答、ツール呼び出し、合計、成功、失敗したツール呼び出しの数。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.auditTrail.toolCalls</code></td>
   <td>ツール呼び出しごとに1つのエントリ（ID、ツール名、クライアント名、引数、開始時間、終了時間、期間、成功したかどうか、シーケンス内の順序、出力）。 これらのエントリを使用して、実行したツールと使用した引数を確認します。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.summary</code></td>
   <td>実行は、ツール呼び出し、成功した呼び出し、失敗した呼び出し、処理時間、およびステータスの合計に凝縮されます。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>data.usage</code></td>
   <td>オプション。 Workfront Fusionが確認したAI モデルの使用状況：ステータス、モデルリクエスト数、使用情報を含むリクエスト、入力トークン、出力トークン、合計トークン、キャッシュ読み取りと書き込みの入力トークン。 これは請求書ではなく、Adobe Journey Optimizerによる使用は含まれていません。 値が欠落している場合は、使用状況は報告されませんでした。 値が0の場合は、レポート値になります。</td>
  </tr>
 </tbody>
</table>

実行が失敗した場合、モジュールは上記の出力の代わりにエラーを返すことができます。 応答を利用する前に、個々のツールの出力、エラーメッセージ、ステータスを確認します。

プロンプト、マッピングされた値、ツール引数、結果には、機密情報が含まれる場合があります。 プロンプトや例に、実際の顧客の記録や認証情報を含めないでください。

## 例

次のプロンプトは例のみです。 すべてのプレースホルダーは、使用が許可されている実際の値に置き換えます。 例を使用する前に、モジュールを開き、選択した各ツールの実名と引数を確認します。 ツールを選択する例に頼らないでください。

<!-- BECKY CHECK ME: The handoff says these examples are writing examples, not executed or certified tool recipes, and that no successful customer-facing example has been verified. Recorded business-read attempts returned HTTP 403. Replace or confirm these examples after the owner provides an approved, bounded, non-mutating run. Do not name specific tools or add argument JSON until the live schema is checked. -->

### 限られた数のアイテムを取得

1. **[!UICONTROL サンドボックス名]** フィールドのサンドボックス名をSelectします。 例えば、`<EXACT_SANDBOX_NAME>`と入力します。
1. Select ジャーニーを一覧表示する、レビュー済みのAdobe Journey Optimizer ツールは1つだけ。
1. 「**[!UICONTROL プロンプトを入力]**」フィールドに、次のように入力します。

   > 選択したリストツールのみを使用して、最大5つのジャーニーレコードを取得し、実際に返される識別子とフィールドを要約します。 何も作成、更新、公開、アクティベート、実行、または削除しないでください。 ツールがこれを行えない場合、または必要な入力が欠落している場合は、それを呼び出さず、制限を説明してください。 レコードを発明する代わりにアクセスエラーを報告します。

5つのレコードの制限と何も変更しないように指示することは、AI モデルに対する指示です。 Workfront Fusionでは適用されません。 ツールの機能は、ツールとテクニカルアカウントの権限によって異なります。

### プロンプトでサンドボックスを指定します

「**[!UICONTROL サンドボックス名]**」フィールドを空白のままにし、プロンプトにサンドボックス名を指定します。

> サンドボックス `<EXACT_SANDBOX_NAME>`では、選択したリスト ツールのみを使用して、最大5つのジャーニーレコードを取得し、実際に返される識別子とフィールドを要約します。 何も変更しないでください。

フィールドにサンドボックス名がない場合、Workfront Fusionはサンドボックス名を送信しません。 一部のツールでは、より多くのリクエストコンテキストが必要になる場合があるため、この方法はすべてのツールで機能するわけではありません。

### Adobe Journey Optimizer データを使用せずにテキストを説明する

Selectにツールがない場合は、次を入力します。

> このジャーニー計画メモを3つの箇条書きで説明します：`<NON-SENSITIVE_TEXT>`。 ここで提供されているテキストのみを使用してください。 Adobe Journey Optimizerのデータは、取得または変更しないでください。

モジュールは、引き続きAI プロバイダーを使用するため、料金が発生する可能性があります。 この例では、Adobe Journey Optimizerへのアクセスを示していません。

## トラブルシューティング

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">モジュールまたはサーバー間接続は使用できません</td>
   <td>コネクタは、お使いの環境ではまだ使用できない可能性があります。 Fusion管理者にお問い合わせください。 モジュールを再度開き、接続をもう一度選択してフィールドを再読み込みします。</td>
  </tr>
  <tr>
   <td role="rowheader">トークン要求が失敗したため、接続を作成できません</td>
   <td>管理者に、クライアント ID、クライアントシークレット、およびAdobe Developer ConsoleがAdobe Journey Optimizer資格情報にリストしている正確なスコープを確認するように依頼します。</td>
  </tr>
  <tr>
   <td role="rowheader">トークンリクエストは機能しますが、接続チェックが失敗します</td>
   <td>トークンだけでは不十分です。 Adobe Journey Optimizer MCP サービスへのネットワークアクセスと、テクニカルアカウントのAdobe Journey Optimizer権限を管理者に確認してください。</td>
  </tr>
  <tr>
   <td role="rowheader">ツールフィールドが読み込まれない</td>
   <td>ツールフィールドは、接続が検証され、モジュールが使用可能なツールを見つけた後にのみ読み込まれます。 接続と表示されるエラーメッセージを確認します。</td>
  </tr>
  <tr>
   <td role="rowheader">サンドボックス名が無効であるというエラーが表示されます</td>
   <td>タイトルやIDではなく、正確なサンドボックス名を入力します。 印刷可能なASCII文字のみを使用します。タブや改行は使用せず、256文字以下とします。 名前を1つだけ入力し、テキストの値をマッピングします。</td>
  </tr>
  <tr>
   <td role="rowheader">応答は、サンドボックスまたはその他の欠落している入力を求めます</td>
   <td>フィールドまたはプロンプトにサンドボックス名やその他の入力が正しくない場合は、シナリオを再度実行します。 モジュールは、実行中に返信を待つことはできません。</td>
  </tr>
  <tr>
   <td role="rowheader">選択したツールが使用できなくなったことを示すエラー</td>
   <td>モジュールを再度開き、現在のツールのリストを確認し、もう一度ツールを選択します。 モジュールは別のツールを選択しません。</td>
  </tr>
  <tr>
   <td role="rowheader">サービスはHTTP 401または403を返します</td>
   <td>テクニカルアカウントの認証とリクエストのコンテキストをAdobe Journey Optimizer管理者に確認します。 これらのエラーだけでは、どの役割が欠落しているか、サンドボックスが存在するか、または別のスコープまたはサンドボックス名で問題が修正されるかは表示されません。</td>
  </tr>
  <tr>
   <td role="rowheader">AI設定が見つからないというエラーが表示されます</td>
   <td>AI プロバイダーのLLM キーを設定するか、Fusion管理者にAdobe Managed AIの設定を依頼します。 Adobe Journey Optimizerの資格情報は、AI プロバイダーの資格情報ではありません。</td>
  </tr>
  <tr>
   <td role="rowheader">出力にツール呼び出しがありません</td>
   <td>ツールを選択したことを確認します。 「なし」を選択した場合、モデルにはツールがありません。 また、必要なコンテキストが見つからないなど、モデルがツールを呼び出さないことにすることもできます。 ツール呼び出しのない応答には、ライブ Adobe Journey Optimizer データが含まれていません。</td>
  </tr>
  <tr>
   <td role="rowheader">実行で処理エラーが報告されます</td>
   <td>シナリオを再実行する前に、ステータスとツール出力を確認します。 モジュールは単独では再試行せず、操作が既にエラーの前に実行されている可能性があります。 選択したツールでデータを変更できる場合は、確認せずにシナリオを再度実行しないでください。</td>
  </tr>
 </tbody>
</table>

## 制限事項

* モジュールは、接続されたサービスからツールリストの1 ページのみを読み取ります。 サービスがツールリストをページ間で分割すると、一部のツールが表示されない場合があります。
* 結果はAI モデルによって生成されます。 モジュールは、モデルがツールまたは引数を正しく使用すること、またはプロンプトで記述した制限内に留まることを保証するものではありません。
* このモジュールは、読み取り専用の動作を保証せず、すべてのツール呼び出しのサンドボックス引数を強制せず、権限をバイパスしません。
