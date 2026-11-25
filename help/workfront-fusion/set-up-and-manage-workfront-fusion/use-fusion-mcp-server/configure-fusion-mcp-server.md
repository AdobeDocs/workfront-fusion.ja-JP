---
title: Adobe Workfront Fusion MCP サーバーの設定
description: Adobe Workfront Fusionを、MCP対応のAI エージェンティックプラットフォームまたはCoworker （スタンドアロンまたはFusionの右側パネル）に接続します。
source-git-commit: 6c1e5e8848003797c100a93086b615863ceb7244
workflow-type: tm+mt
source-wordcount: '1623'
ht-degree: 7%
---

# Adobe Workfront Fusion MCP サーバーの設定

Adobe Workfront Fusion MCP サーバーでは、サポート対象のAI エージェント基盤での自然言語の会話を通じて、Fusion組織のシナリオ、実行、接続、webhook、データストアなどと連携できます。

Adobe Workfront Fusion MCP サーバーで使用できるツールの一覧については、[Adobe Workfront Fusion MCP サーバーツール &#x200B;](/help/workfront-fusion/set-up-and-manage-workfront-fusion/use-fusion-mcp-server/fusion-mcp-server-tools.md)を参照してください。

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
   </td> 
  </tr>
 </tbody> 
</table>

この表の情報について詳しくは、[ドキュメントのアクセス要件](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

Adobe Workfront FusionをAI エージェント型プラットフォームに接続する前に、次のことをおこなう必要があります。

* アクティブなAdobe Workfront Fusion ライセンスを持ち、少なくとも1つのFusion組織にアクセスする。
* Fusion ユーザーの役割と、操作するデータへのアクセス権を付与するチームの役割があります。
* Adobe ID（Adobe Identity Management System、IMS）でログインします。
* MCP対応のAI エージェント型プラットフォームやCoworkerにアクセスする。

## サポートされているMCP アプリケーション

Fusion MCP サーバーは、次のアプリケーションで動作します。

**チャットアプリケーション**

* 人道クロード
* OpenAI ChatGPT
* Microsoft 365 コパイロット

**開発者用ツール**

* 人文学的クロード符号
* カーソル
* GitHub Copilot
* VS Code
* OpenAI Codex
* MCP Inspector、mcp-remote、およびローカルコールバックを使用するその他のツール

**自動化とAI プラットフォーム**

* Adobe Workfront Fusion
* Google頂点AI 検索
* Glean
* ライターAI Studio
* Postman

### 制限事項

* このセクションに記載されているアプリケーションのみがFusion MCP サーバーに接続できます。
* デスクトップアプリとコマンドラインインターフェイス （CLI）は、自分のコンピューター（`localhost`）でサインインコールバックを受け取った場合に機能します。
* 独自のアプリケーションを追加することはできません。 新しいアプリケーションのサポートをリクエストするには、[fusiondev@adobe.com](mailto:fusiondev@adobe.com)のFusion チームにお問い合わせください。

<!-- BECKY CHECK ME: Other parts of this article might conflict with these limitations. See the comments in the important note below, in the section Connect Fusion to a custom MCP solution, and in the troubleshooting table. -->

>[!NOTE]
>
> Adobeは現在、Cloud Connectors ディレクトリまたはChatGPT アプリ/プラグインディレクトリにWorkfront Fusion コネクタを公開していません。 FusionをClaude、ChatGPT、またはMicrosoft Copilotと共に使用するには、この記事に記載されているように、URLで&#x200B;**カスタム MCP サーバー**&#x200B;として追加します。

この記事では、次の接続手順について説明します。

* [Adobe Coworker](#use-fusion-with-coworker): Fusionの右側のパネルのスタンドアロンおよびCoworkerとしてのCoworker
* [Claude](#connect-fusion-to-claude): カスタムコネクタ
* [ChatGPT](#connect-fusion-to-chatgpt): カスタム MCP サーバー
* [カスタム MCP ソリューション](#connect-fusion-to-a-custom-mcp-solution)

>[!IMPORTANT]
>
>別のMCP互換プラットフォームを使用している場合は、そのプラットフォームのドキュメントに従って、カスタム MCP サーバーを追加します。 MCP サーバーのURLの入力を求められたら、次のように入力します。
>
>```
>https://mcp.fusion.adobe.com/mcp
>```

## Adobe Workfront Fusionと同僚の連携

CoworkerはAdobeのAI エージェントです。 FusionはCoworkerに組み込まれているため、MCP URLを入力したり、OAuth アプリを登録したりする必要はありません。 Coworker with Fusionは、次の2つの場所で使用できます。

* 共同作業者（スタンドアロン）: Fusionを他のAdobe アプリケーションと一緒に使用します。
* Fusionの右パネルの同僚：Fusion UI内のパネルでCoworkerを開きます。

どちらも、同じFusion MCP ツール、Adobe ID、Fusion権限を使用します。 読み取り専用ツールと書き込みツールに対する組織のMCPの環境設定は、両方に適用されます。 詳しくは、[組織のMCP環境設定の管理](#manage-mcp-preferences-for-your-organization)を参照してください。 削除、キューのクリア、上書きなどの破壊的なアクションは、常に確認を求めます。

### Adobe Workfront Fusionの共同作業の活用

1. 共同作業者を開きます。 https://experience.adobe.com/#/coworkerで見つけることができます。
1. **カスタマイズ** > **統合**&#x200B;を開く
1. **fusion-mcp**&#x200B;を検索または見つけてクリックします。
1. 開いたウィンドウで、**テスト**&#x200B;をクリックします。
1. 複数のFusion組織にアクセスできる場合は、自動的に選択されます。 必要に応じて、後で組織を切り替えるように同僚に依頼できます。

### Fusionの右側のパネルで同僚を使用する

Fusionで、右側のパネルに同僚が開きます

1. Workfront Fusionにログインします。
1. 右側のパネルで「**同僚**」アイコンをクリックします。
1. パネルで質問します。

### サンプルプロンプト

* *過去24時間に実行できなかったシナリオをすべて表示します。*
* *今週作成または削除されたすべてのシナリオを、最新の順に並べ替えて一覧表示します。*
* *このシナリオは何を実行していますか？*
* *なぜこの実行が失敗しましたか？*

## FusionをClaudeに接続する

Fusionをカスタムコネクタとして追加します。

>[!NOTE]
>
> Claude Team/Enterpriseでは、カスタムコネクタを追加するには所有者である必要があります。 詳しくは、Claude ドキュメントの「[&#x200B; リモート MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)を使用したカスタムコネクタの基本を学ぶ」を参照してください。

1. [Claude](https://claude.ai)にログインします。
1. 左側のメニューで、**カスタマイズ**&#x200B;を選択します。
1. **コネクタ**&#x200B;を選択します。
1. **+**&#x200B;を選択してから、**カスタムコネクタを追加**&#x200B;します。
1. 名前（「Workfront Fusion」など）とMCP サーバーのURLを入力します。

   ```
   https://mcp.fusion.adobe.com/mcp
   ```

1. 「**接続**」をクリックします。
1. サインインする。 プロファイルとFusion組織を選択します。

Claude Codeの場合、コマンドラインからサーバーを追加できます。

```
claude mcp add --transport http fusion-mcp https://mcp.fusion.adobe.com/mcp
```

## FusionをChatGPTに接続

Fusionをカスタム MCP サーバーとして追加します。

### ChatGPT デスクトップまたはCodex

1. ChatGPTで、**設定**&#x200B;を開きます。
1. 「**プラグイン**」をクリックします。
1. 「**サーバーを追加**」をクリックします。
1. サーバーの名前を入力します。
1. タイプに「**ストリーマブル HTTP**」を選択します。
1. MCP サーバーのURLを入力します。

   ```
   https://mcp.fusion.adobe.com/mcp
   ```

1. 「**保存**」をクリックします。
1. 新しいサーバーの&#x200B;**認証**&#x200B;をクリックしてログインします。
1. サーバーの横にあるトグルがオンになっていることを確認します。

### ChatGPT web版

1. [ChatGPT](https://chatgpt.com)にログインします。
1. [https://chatgpt.com/plugins](https://chatgpt.com/plugins)に移動します。 （開発者モードは&#x200B;**設定**&#x200B;で有効にする必要がある場合があります。Business/Enterprise プランでは、管理者がカスタムコネクタを許可する必要があります）。
1. **+**&#x200B;をクリックします。
1. 「**名前**」を入力します。
1. **接続**&#x200B;で、**サーバーURL**&#x200B;を選択し、MCP サーバーURLを入力します。
1. **認証**&#x200B;を&#x200B;**OAuth**&#x200B;に設定したままにします。
1. リスクメッセージを読み、チェックボックスを選択します。
1. 「**作成**」をクリックし、次に自分のアカウントでログインします。

## 組織のMCP設定の管理

組織の所有者と管理者は、組織で使用できるFusion MCP ツールを選択できます。 他のユーザーはこの設定を変更できません。

次の種類のツールを許可または無効化できます。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL 読み取り専用MCP ツール &#x200B;]</td>
   <td>シナリオ、実行、接続、データストアのリスト化と取得など、データのみを読み取るツール。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Write MCP tools]</td>
   <td><p>シナリオの作成や更新、シナリオの実行、接続の削除など、作業を作成、更新、削除、実行するツール。</p><p><b>[!UICONTROL 読み取り専用MCP ツール &#x200B;]</b>が有効になっていない限り、<b>[!UICONTROL Write MCP ツール &#x200B;]</b>を有効にすることはできません。</p></td>
  </tr>
 </tbody>
</table>

設定は組織全体に適用されます。 保存すると、その組織のFusion MCP サーバーに接続するすべてのユーザーは、許可されたツールのみを取得します。 無効にしたツールはツールリストに表示されず、エージェントが呼び出した場合はFusionが拒否します。

>[!IMPORTANT]
>
>この設定では、この記事のMCP サーバーURLを使用して、公式のFusion MCP サーバーを介して行われたツール呼び出しのみを制限します。 ユーザーがFusion ユーザーインターフェイス、API、またはその他の統合を通じて実行するアクションは、Fusionの各ユーザーの独自の権限によって引き続き制御されます。

MCPの環境設定を管理するには：

1. Fusionで、左側のナビゲーションで「**[!UICONTROL 組織]**」をクリックします。

1. 「**[!UICONTROL 詳細を変更]**」をクリックします。

   **[!UICONTROL 詳細を変更]** ウィンドウが開きます。

1. **[!UICONTROL MCPの環境設定]**&#x200B;で、**[!UICONTROL 読み取り専用MCP ツール]**&#x200B;と&#x200B;**[!UICONTROL MCP ツールの書き込み]**&#x200B;を選択またはクリアします。
1. 「**[!UICONTROL 保存]**」をクリックします。

>[!NOTE]
>
>組織でAI機能が無効になっている場合、MCPの環境設定を編集することはできません。

## 別のFusion組織への切り替え

組織を変えるために断絶する必要はありません。 Fusion MCP サーバーは、セッション内でアクティブな組織を切り替えることができます。

* _どのFusion組織がありますか？_
* _1234組織に切り替えます。_

エージェントは`fusion_orgs_list`と`fusion_orgs_set`を使用しています。 切り替えは、現在の会話/セッションにのみ適用されます。 異なるデータセンターゾーン（米国やEUなど）にある組織はすべて、同じMCP URLを通じて利用できます。

## セットアップと認証のトラブルシューティング

| 問題 | 考えられる原因 | 修正 |
| --- | --- | --- |
| CloudまたはChatGPT ディレクトリにFusion コネクタが見つかりません。 | Adobeは、Fusion用のディレクトリコネクタを公開しません。 | この記事のURLを使用して、Fusionをカスタム MCP サーバーとして追加します。 |
| ClaudeまたはChatGPTにカスタムコネクタを追加することはできません。 | プランでは、カスタムコネクタを所有者または管理者に制限します。 | ClaudeまたはChatGPT管理者に、コネクタを追加するか、カスタム MCP サーバーを許可するように依頼します。 |
| データが接続されていないか、間違ったデータが表示されます。 | 間違ったFusion組織がアクティブです。 | 担当者に組織のリストを表示して、適切な組織に切り替えるように依頼します。 |
| 認証に失敗したか、接続が機能しなくなりました。 | セッションの有効期限が切れているか、接続エラーが発生しました。 | サーバーを切断して再接続します。 |
| MCP アクセスが無効になっていることを示すメッセージが表示されます。 | Fusion組織のMCP アクセスはオフになっています。 | Fusion管理者に有効にするように依頼します。 詳しくは、[組織のMCP環境設定の管理](#manage-mcp-preferences-for-your-organization)を参照してください。 |
| エージェントはシナリオを読み取ることはできますが、シナリオを作成、実行、更新、または削除することはできません。 | MCPの書き込みツールが無効であるか、チームの役割で許可されていません。 | Fusion管理者に、組織のMCP環境設定で書き込みツールを有効にするか、必要なチームの役割を付与するように依頼します。 詳しくは、[組織のMCP環境設定の管理](#manage-mcp-preferences-for-your-organization)を参照してください。 |
| カスタムアプリ認証は拒否されました。 | コールバック URLが承認済みリストにありません。 | 正確なコールバック URLを追加するように管理者に依頼します。 |
| FusionがCoworkerにリストされていないか、CoworkerがFusionの右側のパネルにありません。 | お使いの組織では機能が有効になっていません。 | Fusion管理者にお問い合わせください。 |

## よくある質問

### ClaudeまたはChatGPT用の正式なFusion コネクタはありますか？

今は必要ない。 カスタム MCP サーバーのURLを使用します。 Workfront （スタンドアロンおよびFusionの右側のパネル）にはFusionが組み込まれています。

### 複数のFusion組織を使用できますか？

はい。 再接続せずに、会話中にアクティブな組織を切り替えることができます。

### 担当者は私の代わりに何ができますか？

エージェントは、Fusionの役割とチームの権限を使用して、ユーザーと同じように機能します。 Fusionでアクセスできないものにはアクセスできません。 破壊的な行動には明示的な確認が必要です。

### エージェントは私の接続シークレットを見ますか？

いいえ。 接続ツールとキーツールは、資格情報や秘密鍵の値ではなく、メタデータ（名前、タイプ、スコープ、有効期限）を返します。

