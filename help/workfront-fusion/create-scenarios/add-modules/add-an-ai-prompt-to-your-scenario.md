---
title: シナリオにAI プロンプトを追加する
description: シナリオに、接続するAI プロンプトを含めることができます
author: Becky
feature: Workfront Fusion
exl-id: d0ac0d0b-e3a0-46de-801d-e53c1c4d63ff
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 759bfd6f1cf59e597053db18c69f4aa724f60049
workflow-type: tm+mt
source-wordcount: '420'
ht-degree: 0%
---
# シナリオにAI プロンプトを追加する

モデルコンテキストプロトコル（MCP）と大規模言語モデル（LLM）を組み合わせて使用して、AI プロンプトをシナリオに含めることができます。 MCP Agent モジュールでこれらを設定することで、AIを利用して、効率的、安全、柔軟なワークフローを設定することができます。

## モデルコンテキストプロトコルの概要

モデルコンテキストプロトコル（MCP）とは、AI言語モデルを他のアプリケーションと安全に接続する方法です。 AI モデルがアプリケーションにアクセスできるようにするMCP サーバーを設定します。 その後、AI モデルにプロンプトを送信し、アプリケーションから情報を返すことができます。

例えば、AI モデルをGmailに接続するようにMCP サーバーを設定できます。 大規模言語モデルに「Gmailから最後の5通のメールを受け取る」というプロンプトを送信すると、そのプロンプトを解析してGmail MPC サーバーに送信し、Gmailにアクセスしてメールを返すことができます。

MCP Agent モジュールを使用すると、言語モデルとMCP サーバーを使用してユーザープロンプトを処理できます。

## Fusion シナリオでMCPを使用するメリット

シナリオでMCPを使用すると、次のような利点があります。

* シナリオでMCPを使用することで、あらゆる状況やアクションのバリエーションについて考える必要性を減らすことができます。 プロンプトを使用することで、これらのバリエーションを考慮するために正規表現や解析データを使用する必要がなくなります。
* 以前のモジュールからマッピングされた要素や、マッピングパネル内の他の機能を使用して、プロンプトにコンテキストを提供できます。
* 特定のモジュールを使用してシナリオを構築するよりも、プロンプトを使用する方が効率的かつ柔軟です。プロンプトに対して推論を実行し、利用可能なコンテキストから最適なアクションのコースを選択できるからです。
* モジュールが接続できるMCP サーバーを設定することで、そのサーバーのセキュリティを管理し、セキュリティが組織のニーズに適合することを確認できます。

>[!NOTE]
>
>利用できる機能は、MCP サーバーで利用できるツールによって異なり、Fusionでは制御されません。

## シナリオにAI プロンプトを追加する

MCP Agent モジュールを使用して、シナリオにAI プロンプトを追加できます。

手順については、特定のサーバーに関する次の記事を参照してください。

* [Adobe CX Enterprise Coworker モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/adobe-cx-coworker-modules.md)。
* [Adobe Experience Manager MCP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/aem-mcp-modules.md)。
* [Adobe Firefly Creative実稼動MCP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/adobe-firefly-creative-production-mcp-modules.md)。
* [Adobe Fusion MCP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/adobe-fusion-mcp-modules.md)。
* [Adobe Marketo Engage MCP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/adobe-marketo-engage-mcp-module.md)。
* [Adobe Workfront MCP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-mcp-modules.md)。
* [MCP エージェント モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/model-context-protocol-mcp-connector.md)。
