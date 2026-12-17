---
title: GitHub Copilot エージェントモジュール
description: Adobe Workfront Fusionのシナリオでは、テキストプロンプトをGitHub Copilotに送信し、その応答をシナリオで使用したり、複数のサードパーティのアプリケーションやサービスに接続したりできます。
author: Becky
feature: Workfront Fusion
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: f028260039043815e90f42a0ace4a3ba2b5a844f
workflow-type: tm+mt
source-wordcount: '2444'
ht-degree: 11%
---
# [!DNL GitHub Copilot Agent] モジュール

Adobe Workfront Fusionで[!DNL GitHub Copilot Agent]を使用してテキストプロンプトを[!DNL GitHub Copilot]に送信し、シナリオでその応答を使用します。 アプリは[!DNL GitHub] アカウントを介して接続し、使用可能なモデルとアクセスは、そのアカウントの[!DNL Copilot]の利用資格と[!DNL GitHub] ポリシーによって異なります。

シナリオの作成手順について詳しくは、[シナリオの作成：記事のインデックス](/help/workfront-fusion/create-scenarios/create-scenarios-toc.md)の記事を参照してください。

モジュールについて詳しくは、[モジュール：記事インデックス](/help/workfront-fusion/references/modules/modules-toc.md)の記事を参照してください。

>[!NOTE]
>
>[!DNL GitHub Copilot Agent] コネクタは現在ベータ版です。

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

* Workfront Fusionにアクセスし、使用するシナリオと接続を設定するための権限が必要です。
* 接続が使用する[!DNL GitHub] アカウントには、有効な[!DNL GitHub Copilot] アクセス権が必要です。
* GitHub **実行モードで**&#x200B;開始を使用するには、[!DNL GitHub] アカウントに、選択したリポジトリへのアクセス権と、GitHubでホストされたエージェント実行を使用するための権限も付与されている必要があります。
* [!DNL GitHub]組織またはエンタープライズのルール、アプリケーションの承認、シングルサインオン （SSO）、トークンの権限、および使用制限がアクセスに影響を与える可能性があります。
* [!DNL Copilot]の使用には、[!DNL GitHub] プランと使用ルールに基づいて料金が発生する場合があります。

>[!NOTE]
>
>接続テストが成功すると、[!DNL GitHub] IDが確認されます。 [!DNL Copilot]の使用権限、またはクラウドタスクを作成する権限を持っているかどうかが確認されません。 接続で使用可能なモデルのリストは、すべての実行モードがアカウントに対して許可されていることを証明するものではありません。

## [!DNL GitHub Copilot Agent] を Workfront Fusion に接続 {#connect-github-copilot-agent-to-workfront-fusion}

[!DNL GitHub Copilot Agent]を[!DNL GitHub]のOAuth接続または[!DNL GitHub]のきめ細かいトークンでWorkfront Fusionに接続できます。

* [GitHub OAuthを使用してGitHub Copilot AgentをWorkfront Fusionに接続します](#connect-github-copilot-agent-to-workfront-fusion-using-github-oauth)
* [きめ細かいトークンを使用してGitHub Copilot AgentをWorkfront Fusionに接続します](#connect-github-copilot-agent-to-workfront-fusion-using-a-fine-grained-token)

### GitHub OAuthを使用してGitHub Copilot AgentをWorkfront Fusionに接続します

1. シナリオに[!DNL GitHub Copilot Agent] モジュールを追加します。
1. **[!UICONTROL 認証]** フィールドで、**[!UICONTROL GitHub OAuth]**&#x200B;を選択します。
1. 「**[!UICONTROL 接続]**」フィールドの横にある「**[!UICONTROL 追加]**」をクリックします。
1. 必要に応じて、次のフィールドに入力します。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>接続に名前を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL プライベート リポジトリへのアクセスを許可]</td>
      <td>
       <p>オプション。 このオプションはデフォルトでオフになっています。 Fusion</b>実行モードで<b>Waitのみを使用する場合は、オフのままにします。</p>
       <p>[!DNL GitHub] OAuth アプリの場合、このオプションを有効にすると、広範な<code>repo</code>範囲が要求されます。 モジュールで名前を付けたリポジトリにのみアクセス権を付与するわけではありません。</p>
       <p>このオプションを変更した場合は、再接続して[!DNL GitHub]の変更を承認し、その変更を有効にします。 オプションをオフにしても、既存の付与は取り消されません。 付与を削除するには、[!DNL GitHub]でアプリケーションの認証を取り消します。</p>
      </td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>オプションの詳細フィールド。 カスタム [!DNL GitHub] OAuth クライアントを使用するには、ここにクライアント IDとクライアント秘密鍵を入力します。 Workfront Fusion OAuth クライアントを使用するには、このフィールドとクライアントシークレットを空白のままにします。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client secret]</td>
      <td>オプションの詳細フィールド。 クライアント IDを入力した場合は、カスタム [!DNL GitHub] OAuth クライアントのクライアント秘密鍵を入力します。 プロンプト、例、スクリーンショット、サポートメッセージにクライアントの秘密鍵を含めないでください。</td>
     </tr>
    </tbody>
   </table>

1. **[!UICONTROL 続行]**&#x200B;をクリックし、[!DNL GitHub]にログインして、アプリケーションを承認します。
1. 作成した接続をSelectします。 モジュールは、残りのフィールドを読み込みます。

デフォルトでは、接続は<code>read:userを要求します</code> スコープ：それ自体ではプライベートリポジトリへのアクセスは許可されません。 [!DNL GitHub] アプリ ユーザートークンを使用する場合は、[!DNL GitHub]でリポジトリ権限とインストール アクセスを設定します。 OAuth スコープを選択しても、これらの権限は付与されません。

Workfront Fusionは、[!DNL GitHub]が使用可能な更新トークンを発行したときに、期限切れのOAuth資格情報を更新しようとします。 更新された資格情報が見つからないか、期限切れであるか、失効している場合は、再接続する必要があります。

### きめ細かいトークンを使用してGitHub Copilot AgentをWorkfront Fusionに接続します

1. [!DNL GitHub]で、実行する操作に適した、組織が許可するリポジトリへのアクセスと権限を持つ、きめ細かい個人アクセストークンを作成します。
1. シナリオに[!DNL GitHub Copilot Agent] モジュールを追加します。
1. **[!UICONTROL 認証]** フィールドで、**[!UICONTROL GitHubきめ細かいトークン]**&#x200B;を選択します。
1. 「**[!UICONTROL 接続]**」フィールドの横にある「**[!UICONTROL 追加]**」をクリックします。
1. 接続名を入力し、**[!UICONTROL GitHubきめ細かいトークン]** フィールドにトークンを入力します。
1. 「**[!UICONTROL 続行]**」をクリックし、作成した接続を選択します。

接続は、きめ細かいトークン（<code>github_pat_で始まる）を受け入れます</code>). 従来の個人アクセストークン（<code>ghp_で始まる）は拒否されます</code>).

きめ細かなトークンは、有効期限が切れたときに置き換えます。 Workfront Fusionは、指定したトークンを更新しません。

接続で受け入れられたきめ細かいトークンには、すべての[!DNL Copilot]操作を実行する権限がまだない可能性があります。 認証エラーを抑制するためにのみ、より広範な権限を付与しないでください。

## [!DNL GitHub Copilot Agent] モジュールとそのフィールド

[!DNL GitHub Copilot Agent] モジュールを設定すると、Workfront Fusion には以下のフィールドが表示されます。 これらと共に、アプリやサービスのアクセスレベルなどの要因に応じて、追加のフィールドが表示される場合があります。 モジュール内の太字のタイトルは、必須フィールドを示します。

フィールドまたは関数の上にマップボタンが表示されている場合は、このボタンを使用すると、そのフィールドの変数や関数を設定できます。 詳しくは、[モジュール間での情報のマッピング](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)を参照してください。

![マップ切り替え](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [プロンプトを処理](#process-a-prompt)
* [実行ステータスを取得](#get-execution-status)

### プロンプトを処理

このモジュールは[!DNL GitHub Copilot]にプロンプトを送信します。 選択した実行モードに応じて、モジュールはテキスト応答を待つか、タスクを[!DNL GitHub]に送信します。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>使用する接続の種類はSelectです：<b>[!UICONTROL GitHub OAuth]</b> （デフォルト）または<b>[!UICONTROL GitHubきめ細かいトークン &#x200B;]</b>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Selectは、選択した種類の[!DNL GitHub]接続です。 [!DNL GitHub Copilot Agent]をWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-github-copilot-agent-to-workfront-fusion" class="MCXref xref">GitHub Copilot AgentをWorkfront Fusionに接続する</a>」を参照してください。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL プロンプト &#x200B;]</td>
   <td>
    <p>送信するテキストを入力またはマッピングします。 プロンプトは空白にできず、UTF-8 データの32 KiBを超えることはできません。 制限は、文字ではなくバイトに基づいています。</p>
    <p>プロンプトが[!DNL GitHub]および[!DNL Copilot]に送信されます。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Model]</td>
   <td>Selectモデル。 モデルのリストは、[!DNL GitHub] アカウントによって異なります。 デフォルトは<b>[!UICONTROL Automatic]</b>です。 <b>[!UICONTROL Automatic]</b>を選択した場合、どのモデルが使用されたかはモジュールから報告されません。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 実行モード &#x200B;]</td>
   <td>
    <p>モジュールの実行方法をSelectで指定します。</p>
    <ul>
     <li><p><b>[!UICONTROL Wait in Fusion]</b> （デフォルト）: モジュールはテキスト応答を待機し、後のモジュールで使用できるようにします。</p>
      <p>詳しくは、<a href="#wait-in-fusion" class="MCXref xref">Fusionで待機</a>を参照してください。</p></li>
     <li><p><b>[!UICONTROL Start on GitHub]</b>: モジュールは[!DNL GitHub] リポジトリのタスクを送信し、[!DNL GitHub]がプロンプトを確認した後に返します。 モジュールはタスクが完了するのを待ちません。</p>
      <p>詳しくは、<a href="#start-on-github" class="MCXref xref">GitHubでの開始</a>を参照してください。</p></li>
    </ul>
   </td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub リポジトリ &#x200B;]</td>
   <td><b>[!UICONTROL Start on GitHub]</b>を選択した場合は、フォーム <code>owner/repository</code>にリポジトリを入力します。 URLやGitLab リポジトリは入力しないでください。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL ブランチ &#x200B;]</td>
   <td><b>[!UICONTROL Start on GitHub]</b>を選択した場合は、タスクに関連付ける[!DNL GitHub] ブランチの名前を入力します。 このフィールドを空白のままにすると、デフォルトのブランチが使用されます。 このフィールドはブランチを作成しません。</td>
  </tr>
 </tbody>
</table>

#### Fusionで待つ

モジュールはテキスト応答を待ち、シナリオ内の後のモジュールで使用できるようにします。

* 応答はテキストのみです。 モジュールは、リポジトリファイルへのアクセス、ツールの実行、ブランチの作成、コミットを行うことはできません。
* 各呼び出しは独立しています。 待機セッションを再開したり、**[!UICONTROL 実行ステータスを取得]** モジュールで後で検索したりすることはできません。
* モジュールがこのモードに対して返す実行IDは、[!DNL GitHub] クラウドタスクが存在することを意味しません。

このモードの使用例については、[例：シナリオでテキスト応答を使用](#example-use-a-text-response-in-a-scenario)を参照してください。

#### GitHubで開始

モジュールは、選択したリポジトリに対してプロンプトを送信し、[!DNL GitHub]が送信を確認したときに返します。

* ステータスが<code>の結果が送信されました</code> タスクが完了したわけではありません。 また、ブランチ、コミットまたはプルリクエストが作成されたということではありません。
* [!DNL GitHub]のリモートエージェントは、[!DNL GitHub]の権限とポリシーの下で、ツールを使用してリポジトリを変更できます。 テキストのみの制限である&#x200B;**[!UICONTROL Fusionでの待機]**&#x200B;は、このモードには適用されません。
* [!DNL GitHub]は、送信後のタスクのランタイムと保持を管理します。 Workfront Fusion シナリオを停止しても、リモートタスクはキャンセルされません。
* リモートタスクをキャンセルするモジュールはありません。 Workfront Fusionは、「開始」送信を自動的に再試行しません。

>[!IMPORTANT]
>
>送信があいまいな形で失敗した場合、[!DNL GitHub] タスクが既に存在している可能性があります。 再試行する前に、[!DNL GitHub] タスクの履歴と、モジュールが返した実行IDまたはタスク URLを確認してください。 このモードの自動再試行を設定しないでください。 最初にチェックを入れずに開始操作を再送信するように、シナリオエラー処理を設定しないでください。

タスクの会話と結果を表示するには、[!DNL GitHub]を使用します。

#### 出力

モジュールは、**[!UICONTROL Data]** コレクションでその結果を返します。 返されるフィールドは、実行モードによって異なります。

<table style="table-layout:auto">
 <col>
 <col>
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader"><b>フィールド</b></td>
   <td><b>Fusionで待つ</b></td>
   <td><b>GitHubで開始</b></td>
   <td><b>説明</b></td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 実行ID]</td>
   <td>はい</td>
   <td>はい</td>
   <td>Wait in Fusionの場合は、ローカルセッションのIDです。 GitHubで開始するには、送信された[!DNL GitHub] タスクのID。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL コネクタのステータス &#x200B;]</td>
   <td><code>completed</code></td>
   <td><code>submitted</code></td>
   <td>モジュールの結果。 これは、[!DNL GitHub] タスクの最終状態ではありません。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 応答テキスト （待機） &#x200B;]</td>
   <td>はい</td>
   <td>いいえ</td>
   <td>[!DNL Copilot]が生成したテキスト。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL リクエスト済みモデル （待機） &#x200B;]</td>
   <td>はい</td>
   <td>いいえ</td>
   <td>リクエストされたモデルのID。 <code>auto</code>かもしれません。 [!DNL GitHub]が使用したモデルとは限りません。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub リポジトリ &#x200B;]</td>
   <td>いいえ</td>
   <td>はい</td>
   <td>入力したリポジトリ。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub タスク URL （指定された場合） &#x200B;]</td>
   <td>いいえ</td>
   <td>時々</td>
   <td>[!DNL GitHub]がタスクを提供する場合のタスクのURL。 実行IDからタスク URLを作成しないでください。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL は次の場所で開始しました]</td>
   <td>はい</td>
   <td>いいえ</td>
   <td>操作が開始されたとき。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Completed at （Wait） &#x200B;]</td>
   <td>はい</td>
   <td>いいえ</td>
   <td>回答が完了した時点です。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Submitted at （Start） &#x200B;]</td>
   <td>いいえ</td>
   <td>はい</td>
   <td>タスクが提出されたとき。 タスクが完了したのは時間ではありません。</td>
  </tr>
 </tbody>
</table>

メタデータを含むシリアル化結果は、1 MiBを超えることはできません。 結果が大きいほど、モジュールが失敗します。 切り捨てられていません。

### 実行ステータスを取得

このモジュールは、[!DNL GitHub]で開始したタスクのステータスを読み取ります。 読み取り専用です。 このオプションは、**[!UICONTROL Fusion]**&#x200B;のセッションではなく、**[!UICONTROL GitHub]**&#x200B;で開始する送信されたタスクに使用します。

モジュールは[!DNL GitHub]のリモート セッション カタログを読み取ります。 タスクを再開したり、プロンプトを送信したり、タスクをキャンセルしたり、クラウドタスクの応答テキストを返したりしません。 モジュールで表示できるタスクは、接続の[!DNL GitHub] IDによって異なります。 この接続によって作成されたタスクに限定されません。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL Authentication]</td>
   <td>使用する接続の種類はSelectです：<b>[!UICONTROL GitHub OAuth]</b>または<b>[!UICONTROL GitHubきめ細かいトークン &#x200B;]</b>。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Connection]</td>
   <td>Selectは[!DNL GitHub]接続です。 [!DNL GitHub] IDは、タスクとリポジトリを表示できる必要があります。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub リポジトリ &#x200B;]</td>
   <td>タスクが含まれているリポジトリをフォーム <code>owner/repository</code>に入力します。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL 実行ID]</td>
   <td>タスクの開始時に<b>[!UICONTROL Process a prompt]</b> モジュールが返した実行IDを入力またはマッピングします。</td>
  </tr>
 </tbody>
</table>

モジュールは、**[!UICONTROL Data]** コレクションで次を返します。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">[!UICONTROL 実行ID]</td>
   <td>リクエストした実行ID。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub リポジトリ &#x200B;]</td>
   <td>選択したリポジトリ。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Provider state available]</td>
   <td><code>true</code> [!DNL GitHub]がタスク状態を指定した場合。 それ以外は<code>false</code>です。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL GitHub タスクの状態]</td>
   <td>タスクの状態は、[!DNL GitHub]が報告するとまったく同じです。 このフィールドは、使用可能な状態がない場合は返されません。 欠落またはアイドル状態は、タスクが完了したことを意味しません。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL は次の場所で開始しました]</td>
   <td>タスクが開始されたことを[!DNL GitHub]が報告した時間。</td>
  </tr>
  <tr>
   <td role="rowheader">[!UICONTROL Updated at]</td>
   <td>タスクが最後に変更されたことが[!DNL GitHub]から報告された時刻。</td>
  </tr>
 </tbody>
</table>

タスクが表示されていない場合、モジュールは<code>NOT_FOUNDを返します</code> エラー： タスクがまだインデックス化されていない、接続にアクセスできない、または保持されなくなった可能性があります。 このエラーは、タスクが存在しなかったことを証明するものではありません。 会話と結果を表示するには、**[!UICONTROL プロンプトの処理]**&#x200B;が返したタスク URL、または[!DNL GitHub]のタスク履歴を使用します。

## 例：シナリオでのテキスト応答の使用

1. **[!UICONTROL GitHub Copilot Agent]** > **[!UICONTROL プロンプト]** モジュールをシナリオに追加します。
1. Select認証タイプと接続。
1. **[!UICONTROL モデル]**&#x200B;を&#x200B;**[!UICONTROL 自動]**&#x200B;に設定したままにし、**[!UICONTROL 実行モード]** フィールドで「**[!UICONTROL Fusionで待機]**」を選択します。
1. 「**[!UICONTROL プロンプト]**」フィールドに、機密情報を含まないプロンプトを入力します。 例：`Rewrite this update as two concise sentences: The connector setup is complete. Documentation review is next.`
1. モジュールを実行します。
1. 次のモジュールで、**[!UICONTROL データ]** > **[!UICONTROL 応答テキスト（待機）]**&#x200B;をマッピングします。

応答の文言は異なります。 リポジトリの検査やコミットの作成が必要なリクエストには、**[!UICONTROL Fusion]**&#x200B;で待機しないでください。

## タイムアウト

<!-- BECKY CHECK ME: The handoff says the 15-minute statement below is accurate only for a deployment whose administrator has set the module Common timeout to 900000 milliseconds. The QA value was confirmed, but the production value has not been verified. If the production timeout is absent, the code falls back to 20 seconds for Wait and Status, and 90 seconds for Start submission. Confirm the production value before publishing the statement. -->

モジュールのタイムアウトは15分です。 タイムアウトには、接続の検証と起動が含まれます。 [!DNL GitHub] タスクの実行時間は制限されません。

タイムアウトを増やしても権限エラーは修正されず、**[!UICONTROL Fusionで待機]**&#x200B;してリポジトリツールにアクセスすることはできません。

## トラブルシューティング

これらのモジュールのエラーの名前は<code>CopilotAgentErrorです</code>. エラーの中には、セッションの作成やプロンプトの送信など、発生したステージが含まれているものもあります。 タイムアウトからアクセス失敗を判断するには、ステージを使用します。

<table style="table-layout:auto">
 <col>
 <col>
 <tbody>
  <tr>
   <td role="rowheader">接続の有効期限が切れているか、認証エラーが発生しました</td>
   <td>[!DNL GitHub] OAuth接続を再接続するか、期限切れの詳細なトークンを置き換えます。 更新しても、取り消されたアクセス権を復元できません。</td>
  </tr>
  <tr>
   <td role="rowheader">禁止エラー、ポリシーまたは使用権限エラーが発生しました</td>
   <td>アカウントの[!DNL Copilot]の適格性、アプリケーションの承認、トークンとリポジトリの権限、および[!DNL GitHub] ポリシーを確認します。 403 エラーだけでは原因を特定できません。</td>
  </tr>
  <tr>
   <td role="rowheader">タイムアウトが発生する</td>
   <td>管理者にモジュールのタイムアウトを確認するように依頼します。 タイムアウトには、起動と検証が含まれます。 GitHubで開始の送信がタイムアウトした場合は、再送信する前に[!DNL GitHub] タスク履歴を確認してください。</td>
  </tr>
  <tr>
   <td role="rowheader">モデルリストが読み込まれない</td>
   <td>接続とサービスへのアクセスを確認します。</td>
  </tr>
  <tr>
   <td role="rowheader"><code>NOT_FOUND</code> 「実行ステータスを取得」から</td>
   <td>リポジトリ、実行ID、[!DNL GitHub]の表示を確認します。 タスクがまだインデックス化されていないか、保持されなくなっている可能性があります。</td>
  </tr>
  <tr>
   <td role="rowheader">レート制限エラーが発生します</td>
   <td>[!DNL GitHub]の使用状況と割り当てを確認してください。 GitHub タスクで不明瞭なStartを自動的に再送信しないでください。</td>
  </tr>
  <tr>
   <td role="rowheader">TLSまたはネットワークエラーが発生する</td>
   <td>管理者に、証明書、DNS、接続性、およびプロキシの要件を確認するように依頼します。 TLS検証を無効にしないでください。</td>
  </tr>
  <tr>
   <td role="rowheader">プロンプトまたは結果が大きすぎる</td>
   <td>プロンプトの内容やリクエストする応答のサイズを減らします。 制限は、文字ではなくバイトに基づいています。</td>
  </tr>
 </tbody>
</table>

## データ処理

* プロンプトは[!DNL GitHub]と[!DNL Copilot]に送信され、結果はシナリオ内の後のモジュールに流れ込むことができます。
* リモートタスクは、[!DNL GitHub]のポリシーに基づいて、リポジトリのコンテキストとタスク履歴を保持する場合があります。 ローカルセッションを削除しても、リモート履歴は削除されません。
* Workfront Fusion接続に資格情報を保存します。 プロンプト、ソースコード、出力例、スクリーンショットなどに絶対に配置しない。
