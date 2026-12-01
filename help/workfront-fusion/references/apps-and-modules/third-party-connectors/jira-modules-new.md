---
title: Jira モジュール
description: Adobe Workfront Fusionでは、Jira Softwareを使用するワークフローを自動化したり、複数のサードパーティ製アプリケーションやサービスに接続したりできます。
author: Becky
feature: Workfront Fusion
exl-id: b74a3618-c4a1-4965-a88d-1643bfab12db
TQID: 'https://experienceleague.adobe.com/fSi-9BIxl4qI-Vz7Yw9WJoqIX-GlmYDc5u-PGSh5mfc'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: d0ff8957e8fa6f1871debc7da17255f206918251
workflow-type: tm+mt
source-wordcount: '2703'
ht-degree: 33%
---
# Jira モジュール

>[!NOTE]
>
>これらの手順は、Jiraという単なるラベルが付いたJira コネクタの新しいバージョンに適用されます。 従来のJira CloudおよびJira Server コネクタの手順については、[Jira ソフトウェア モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/jira-software-modules.md)を参照してください。

Adobe Workfront Fusionでは、Jiraを使用するワークフローを自動化したり、複数のサードパーティのアプリケーションやサービスに接続したりできます。

Jira コネクタは、Jira CloudとJira Data Serverの両方に使用できます。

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
   <p>組織が Workfront Automation および Integration を含まない Select またはPrime Workfront パッケージを持っている場合は、Adobe Workfront Fusion を購入する必要があります。</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

この表の情報について詳しくは、[ドキュメントのアクセス要件](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)を参照してください。

Adobe Workfront Fusion ライセンスについて詳しくは、[Adobe Workfront Fusion ライセンス](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/license-automation-vs-integration.md)を参照してください。

+++

## 前提条件

* Jira モジュールを使用するには、Jira アカウントが必要です。
* JiraでOAuth2 アプリケーションを作成するには、Jira Developer Consoleにアクセスする必要があります。

## JiraとWorkfront Fusionの連携

Jiraへの接続を作成する手順は、使用しているアカウントの種類と認証方法によって異なります。 接続が個々のJira ユーザーに関連付けられている場合は、個人アカウント接続を使用します。 専用の自動処理または非ユーザーIDを使用して実行する接続の場合は、サービスアカウント接続を使用します。

「**接続タイプ**」フィールドで、Jira アカウントに適した認証方法を選択します。

* [JiraへのOAuth2接続の作成](#create-an-oauth2-connection-to-jira)
* [Jiraへの基本的な接続の作成](#create-a-basic-connection-to-jira)
* [Jiraへのサービスアカウント API トークン接続の作成](#create-a-service-account-api-token-connection-to-jira)
* [Jiraへのサービスアカウント OAuth2接続の作成](#create-a-service-account-oauth2-connection-to-jira)

### JiraへのOAuth2接続の作成

JiraへのOAuth2接続を作成するには、Fusionで接続を設定する前に、Jiraでアプリケーションを作成する必要があります。

* [JiraでのOAuth2 アプリケーションの作成](#create-an-oauth2-application-in-jira)
* [FusionでのOAuth2接続の設定](#configure-the-oauth2-connection-in-fusion)

#### JiraでのOAuth2 アプリケーションの作成

>[!IMPORTANT]
>
>Jira接続用のOAuth2 アプリケーションを作成および設定するには、Jira Developer Consoleへのアクセス権が必要です。

1. [Jira Developer Console](https://developer.atlassian.com/console.myapps/)に移動します。
1. マイアプリ領域で、**Create**&#x200B;をクリックし、**OAuth 2.0統合**&#x200B;を選択します。
1. 統合の名前を入力し、開発者条件に同意して、**作成**&#x200B;をクリックします。

   アプリケーションが作成され、アプリケーション設定領域に移動します。
1. 左側のナビゲーションパネルで「**権限**」をクリックします。
1. 「権限」領域で、**Jira API**&#x200B;行を探します。
1. Jira API行の&#x200B;**Add**&#x200B;をクリックし、同じ行の&#x200B;**Continue**&#x200B;をクリックします。
1. 次のスコープを有効にします。

   * Jiraの問題データの表示（`read:jira-work`）
   * ユーザープロファイルの表示（`read:jira-user`）
   * 問題の作成と管理（`write:jira-work`）

1. 左側のナビゲーションで、**認証**&#x200B;をクリックします。
1. OAuth 2.0認証の行の&#x200B;**Add**&#x200B;をクリックします。
1. 「**コールバック URL**」フィールドに、Workfront Fusion データセンターに基づいて、次のいずれかのURLを入力します。

   | Fusion データセンター | コールバック URL |
   |---|---|
   | 米国 | `https://app.workfrontfusion.com/oauth/cb/workfront-jira2` |
   | EU | `https://app-eu.workfrontfusion.com/oauth/cb/workfront-jira2` |
   | Azure | `https://app-az.workfrontfusion.com/oauth/cb/workfront-jira2` |

1. 左側のナビゲーションで、**設定**&#x200B;をクリックします。
1. （オプション）説明フィールドに説明を入力し、そのフィールドの下の&#x200B;**変更を保存**&#x200B;をクリックします。
1. 設定エリアから安全な場所にクライアント IDとクライアント秘密鍵をコピーするか、Fusionで接続を設定する際にこのページを開いたままにします。
1. 引き続き[FusionでOAutt2接続を設定](#configure-the-oauth2-connection-in-fusion)します

#### FusionでのOAuth2接続の設定

1. 任意のJira モジュールで、接続フィールドの横にある&#x200B;**追加**&#x200B;をクリックします。
1. 次のフィールドを設定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"> <p>接続タイプ</p> </td> 
      <td> <p><b>OAuth 2</b>を選択します。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"> <p>接続名</p> </td> 
      <td> <p>新しい接続の名前を入力します。</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">サービス URL</td>
      <td>Jira インスタンス URLを入力します。 Jiraへのアクセスに使用するURLです。</td>
     </tr>
     <tr>
      <td role="rowheader">Jira アカウント タイプ</td>
       <td>Jira CloudとJira Data Centerのどちらに接続しているかを選択します。</td>
     </tr>
     <tr> 
      <td role="rowheader">クライアント ID</td> 
      <td> <p><a href="#create-an-oauth2-application-in-jira" class="MCXref xref" data-mc-variable-override="">で作成したJira アプリケーションのクライアント IDを入力し、Jira</a>でOAuth2 アプリケーションを作成します。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">クライアントシークレット</td> 
      <td> <p><a href="#create-an-oauth2-application-in-jira" class="MCXref xref" data-mc-variable-override="">で作成したJira アプリケーションのClient Secretを入力し、Jira</a>でOAuth2 アプリケーションを作成します。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">その他の範囲</td> 
      <td>この接続に追加する追加のスコープを入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">API バージョン</td> 
      <td>この接続を接続するJira API バージョンを選択します。</td> 
     </tr> 
    </tbody> 
   </table>

1. 「**[!UICONTROL 続行]**」をクリックし、接続を作成して、モジュールに戻ります。

### Jiraへの基本的な接続の作成

Jiraへの基本的な接続の作成は、Jira CloudまたはJira Data Centerへの接続を作成するかどうかによって異なります。

* [Jira Cloudへの基本的な接続の作成](#create-a-basic-connection-to-jira-cloud)
* [Jira Data Centerへの基本的な接続の作成](#create-a-basic-connection-to-jira-data-center)

#### Jira Cloudへの基本的な接続の作成

>[!IMPORTANT]
>
> Jira Cloudへの基本的な接続を作成するには、Jira API トークンが必要です。
>Jira トークン **には、接続を作成するための少なくとも`read:jira-user`のスコープが必要です。**
>Jira API トークンの取得手順については、Atlassian ドキュメントの「[Atlassian アカウントのAPI トークンを管理](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account)」を参照してください。


1. 任意のJira モジュールで、接続フィールドの横にある&#x200B;**追加**&#x200B;をクリックします。
1. 次のフィールドを設定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"> <p>接続タイプ</p> </td> 
      <td> <p>この接続に<b>Basic</b>を選択します。</p></td>
     </tr> 
     <tr> 
      <td role="rowheader"> <p>接続名</p> </td> 
      <td> <p>新しい接続の名前を入力します。</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">サービス URL</td>
      <td>Jira インスタンス URLを入力します。 Jiraへのアクセスに使用するURLです。</td>
     </tr>
     <tr>
      <td role="rowheader">Jira アカウント タイプ</td>
       <td>Jira CloudとJira Data Centerのどちらに接続しているかを選択します。</td>
     </tr>
     <tr> 
      <td role="rowheader">メール</td> 
      <td>メールアドレスを入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">API トークン</td> 
      <td>API トークンを入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">API バージョン</td> 
      <td>この接続を接続するJira API バージョンを選択します。</td> 
     </tr> 
    </tbody> 
   </table>

1. 「**[!UICONTROL 続行]**」をクリックし、接続を作成して、モジュールに戻ります。

#### Jira Data Centerへの基本的な接続の作成

>[!IMPORTANT]
>
> Jira Data Centerへの基本的な接続を作成するには、Jira個人アクセストークン（PAT）が必要です。
>Jira個人アクセストークンの取得方法については、Atlassian ドキュメントの「[Atlassian アカウントのAPI トークンを管理](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html)」を参照してください。
>PATを作成する際の考慮事項については、この記事の「[PATを設定する](#configure-your-pat)」を参照してください。

1. 任意のJira モジュールで、接続フィールドの横にある&#x200B;**追加**&#x200B;をクリックします。
1. 次のフィールドを設定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"> <p>接続タイプ</p> </td> 
      <td> <p>この接続に<b>Basic</b>を選択します。</p></td>
     </tr> 
     <tr> 
      <td role="rowheader"> <p>接続名</p> </td> 
      <td> <p>新しい接続の名前を入力します。</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">サービス URL</td>
      <td>Jira インスタンス URLを入力します。 Jiraへのアクセスに使用するURLです。</td>
     </tr>
     <tr>
      <td role="rowheader">Jira アカウント タイプ</td>
       <td>Jira CloudとJira Data Centerのどちらに接続しているかを選択します。</td>
     </tr>
     <tr> 
      <td role="rowheader">PAT （個人アクセストークン）</td> 
      <td>Jira個人アクセストークンを入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">API バージョン</td> 
      <td>この接続を接続するJira API バージョンを選択します。</td> 
     </tr> 
    </tbody> 
   </table>

1. 「**[!UICONTROL 続行]**」をクリックし、接続を作成して、モジュールに戻ります。

##### PATの設定

Jira Data Centerへの基本的な接続を作成するには、Jira個人アクセストークン（PAT）が必要です。

Jira個人アクセストークンの取得方法については、Atlassian ドキュメントの「[Atlassian アカウントのAPI トークンを管理](https://confluence.atlassian.com/enterprise/using-personal-access-tokens-1026032365.html)」を参照してください。

PATを設定する際には、次の情報が必要になる場合があります

* リダイレクト URL

  | Fusion データセンター | リダイレクト URL |
  |---|---|
  | 米国 | `https://app.workfrontfusion.com/oauth/cb/workfront-jira` |
  | EU | `https://app-eu.workfrontfusion.com/oauth/cb/workfront-jira` |
  | Azure | `https://app-az.workfrontfusion.com/oauth/cb/workfront-jira` |

* ファイル設定

PATを使用するには、ファイル `jira-config.properties`のファイル `jira/bin/WEB-INF/classes`で次の機能を有効にする必要があります。

* `jira.rest.auth.allow.basic = true`
* `jira.rest.csrf.disabled = true`

このファイルが存在しない場合は、作成する必要があります。

### Jiraへのサービスアカウント API トークン接続の作成

このオプションは、API トークンで認証するJira サービス アカウントに対して使用します。 **接続タイプ** フィールドで、**サービスアカウント API トークン**&#x200B;を選択します。

>[!IMPORTANT]
>
>Jira トークン **には、接続を作成するための少なくとも`read:jira-user`のスコープが必要です。**


1. 任意のJira モジュールで、**接続** フィールドの横にある&#x200B;**追加**&#x200B;をクリックします。
1. **接続タイプ** フィールドで、**サービスアカウント API トークン**&#x200B;を選択します。
1. **接続名**&#x200B;を入力します。
1. Jira インスタンスの&#x200B;**サービス URL**&#x200B;を入力します。
1. 適切な&#x200B;**Jira アカウントの種類**&#x200B;を選択します。
1. Jira サービス アカウントのAPI トークンを入力します。
1. この接続で使用する&#x200B;**API バージョン**&#x200B;を選択します。
1. 「**続行**」をクリックして接続を作成し、モジュールに戻ります。

### Jiraへのサービスアカウント OAuth2接続の作成

OAuth 2で認証するJira サービス アカウントに対して、このオプションを使用します。 **接続タイプ** フィールドで、**サービスアカウント OAuth 2**&#x200B;を選択します。

1. 任意のJira モジュールで、**接続** フィールドの横にある&#x200B;**追加**&#x200B;をクリックします。
1. **接続タイプ** フィールドで、**サービスアカウント OAuth 2**&#x200B;を選択します。
1. **接続名**&#x200B;を入力します。
1. Jira インスタンスの&#x200B;**サービス URL**&#x200B;を入力します。
1. 適切な&#x200B;**Jira アカウントの種類**&#x200B;を選択します。
1. サービスアカウントに関連付けられたJira OAuth 2 アプリケーションの&#x200B;**クライアント ID**&#x200B;と&#x200B;**クライアントシークレット**&#x200B;を入力します。
1. オプションで、接続に必要な&#x200B;**追加スコープ**&#x200B;を入力します。
1. この接続で使用する&#x200B;**API バージョン**&#x200B;を選択します。
1. 「**続行**」をクリックして接続を作成し、モジュールに戻ります。

## Jira モジュールとそのフィールド

Jira モジュールを設定すると、Workfront Fusionに次のフィールドが表示されます。 これらとともに、アプリやサービスのアクセスレベルなどの要因に応じて、追加のJira フィールドが表示される場合があります。 モジュール内の太字のタイトルは、必須フィールドを示します。

フィールドまたは関数の上にマップボタンが表示されている場合は、このボタンを使用すると、そのフィールドの変数や関数を設定できます。 詳しくは、[モジュール間での情報のマッピング](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)を参照してください。

![マップ切り替え](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [トリガー](#triggers)
* [アクション](#actions)
* [検索](#searches)

### トリガー

#### レコードを監視する

このトリガーモジュールは、レコードが追加、更新または削除された時点でシナリオを開始します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Webhook</td> 
   <td> <p>レコードの監視に使用するWebhookを選択するか、新しいWebhookを作成します。 </p> <p>新しい Webhook を作成するには：</p> 
    <ol> 
     <li>「<strong>追加</strong>」をクリック</li> 
     <li>Web フックの名前を入力します。</li> 
     <li> Web フックに使用する接続を選択します。 <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </li> 
     <li> <p>ソフトウェアで監視するレコードの種類を選択します。</p> 
      <ul> 
       <li>イシュー</li> 
       <li>コメント </li> 
       <li>Worklog </li> 
       <li>プロジェクト </li> 
       <li>スプリント</li> 
       <li>添付ファイル </li> 
      </ul> </li> 
     <li>このシナリオをトリガーする1つ以上のイベントタイプを選択します。</li> 
     <li>このモジュールのJira クエリ言語フィルターを入力します。<p>JQL について詳しくは、Atlassian のヘルプサイトで <a href="https://www.atlassian.com/blog/jira-software/jql-the-most-flexible-way-to-search-jira-14#:~:text=JQLstandsforJiraQuery,projectmanagers%2Candbusinessusers.">JQL</a> を参照してください。 </p></li>
     <li><b>保存</b>をクリックしてWebhookを保存します。 
    </ol> </td> 
  </tr> 
 </tbody> 
</table>

### アクション

* [スプリントにイシューを追加](#add-issue-to-sprint)
* [レコードを作成](#create-a-record)
* [カスタム API 呼び出し](#custom-api-call)
* [レコードの削除](#delete-a-record)
* [添付ファイルのダウンロード](#download-an-attachment)
* [レコードの読み取り](#read-a-record)
* [レコードの更新](#update-a-record)

#### スプリントにイシューを追加

このアクションモジュールは、スプリントに 1 つ以上のイシューを追加します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">スプリント ID</td> 
   <td>イシューを追加するスプリントのスプリント ID を入力またはマッピングします。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">イシューIDまたはキー</td> 
   <td>スプリントに追加する各イシューまたはキーについて、<b> アイテムを追加</b>をクリックし、イシューIDまたはキーを入力します。 1つのモジュールに最大50個まで入力できます。</td> 
  </tr> 
 </tbody> 
</table>

#### レコードを作成

このアクションモジュールは、Jira に新しいレコードを作成します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">レコードタイプ</td> 
   <td> <p>モジュールで作成するレコードタイプを選択します。</p> 
    <ul> 
     <li>添付ファイル</li> 
     <li>コメント</li> 
     <li>イシュー</li> 
     <li>プロジェクト</li> 
     <li>スプリント </li> 
     <li>Worklog</li> 
     <li>ユーザー</li> 
     <li>ボード</li> 
     <li>カテゴリ</li> 
     <li>フィルター</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">その他のフィールド</td> 
   <td> その他のフィールドに入力します。 選択したレコードタイプに応じてフィールドを使用できます。 </td> 
  </tr> 
 </tbody> 
</table>

#### カスタム API 呼び出し

このアクションモジュールでは、Jira APIに対してカスタム認証済み呼び出しを行うことができます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">URL</td> 
   <td>相対パスを入力します<code>&lt;Instance URL>/rest/api/2/ </code></td> 
  </tr> 
  <tr> 
   <td role="rowheader">メソッド</td> 
   td&gt; <p>API 呼び出しの設定に必要な HTTP リクエストメソッドを選択します。 詳しくは、<a href="/help/workfront-fusion/references/modules/http-request-methods.md" class="MCXref xref" data-mc-variable-override="">HTTP リクエスト方法</a>を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ヘッダー</td> 
   <td> <p>リクエストのヘッダーを標準 JSON オブジェクトの形式で追加します。</p> <p>例： <code>{"Content-type":"application/json"}</code></p> <p> Workfront Fusion は認証ヘッダーを追加します。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">クエリ文字列</td> 
   <td> <p>API 呼び出しのクエリを標準 JSON オブジェクトの形式で追加します。</p> <p>例： <code>{"name":"something-urgent"}</code></p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">本文</td> 
   <td> <p>標準の JSON オブジェクトの形式で、API 呼び出しの本文の内容を追加します。</p> <p>メモ：  <p><code>if</code> などの条件文を JSON で使用する場合は、条件文を引用符で囲みます。</p> 
     <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png">  </td> 
  </tr> 
 </tbody> 
</table>

#### レコードの削除

このアクションモジュールは、指定されたレコードを削除します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">レコードタイプ</td> 
   <td> <p>モジュールで削除するレコードのタイプを選択します。 </p> 
    <ul> 
     <li>コメント</li> 
     <li>イシュー</li> 
     <li>プロジェクト</li> 
     <li>スプリント </li> 
     <li>Worklog</li> 
     <li>添付ファイル</li> 
     <li>ボード</li> 
     <li>カテゴリ</li> 
     <li>フィルター</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">（レコードタイプ） ID</td> 
   <td>削除するレコードのIDまたはキーを入力またはマッピングします。</td> 
  </tr> 
 </tbody> 
</table>

#### 添付ファイルのダウンロード

このアクションモジュールは、指定された添付ファイルをダウンロードします。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">ID</td> 
   <td>ダウンロードする添付ファイルの ID を入力またはマッピングします。</td> 
  </tr> 
 </tbody> 
</table>

#### レコードの読み取り

このアクションモジュールは、Jiraで指定されたレコードからデータを読み取ります。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">レコードタイプ</td> 
   <td> <p>モジュールで読み取るJira レコードのタイプを選択します。</p> 
    <ul> 
     <li>添付ファイル</li> 
     <li>コメント</li> 
     <li>イシュー</li> 
     <li>プロジェクト</li> 
     <li>スプリント </li> 
     <li>Worklog</li> 
     <li>ユーザー</li> 
     <li>ボード</li> 
     <li>カテゴリ</li> 
     <li>フィルター</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">出力</td> 
   <td>受け取る出力を選択します。 出力オプションは、「レコードタイプ」フィールドで選択したレコードタイプに基づいて使用できます。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">（レコードタイプ） ID</td> 
   <td> <p>モジュールで読み取るレコードの一意のJira IDを入力またはマッピングします。</p> </td> 
  </tr> 
 </tbody> 
</table>

#### レコードの更新

このアクションモジュールは、イシューやプロジェクトなどの既存のレコードを更新します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">レコードタイプ</td> 
   <td> <p>モジュールで更新するレコードのタイプを選択します。 レコードタイプを選択すると、そのレコードタイプに固有の他のフィールドがモジュールに表示されます。</p> 
    <ul> 
     <li>コメント</li> 
     <li>イシュー</li> 
     <li>プロジェクト</li> 
     <li>スプリント </li> 
     <li>移行の問題</li> 
     <li>カテゴリ </li> 
     <li>フィルター </li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">IDまたはキー</td> 
   <td>更新するレコードのIDまたはキーを入力またはマッピングします。</td> 
  <tr> 
   <td role="rowheader">その他のフィールド</td> 
   <td> その他のフィールドに入力します。 選択したレコードタイプに応じてフィールドを使用できます。 </td> 
  </tr> 
 </tbody> 
</table>

### 検索

>[!IMPORTANT]
>
>従来の Jira コネクターで使用されていた検索モジュールでは、次のエラーが発生する場合があります。
>
>`[410] The requested API has been removed. Please migrate to the /rest/api/3/search/jql API. A full migration guideline is available at https://developer.atlassian.com/changelog/#CHANGE-2046`
>
>これは、Jira 側の廃止によるものです。
>
>このエラーが発生した場合は、従来の Jira コネクターの検索モジュールを新しいコネクターの検索モジュールに置き換えることができます。 新しいコネクターでは、使用する API バージョンを選択できます。 接続を作成する際は、必ずV3を選択してください。
>
> 新しいJira コネクタの![API バージョン オプション &#x200B;](/help/workfront-fusion/references/apps-and-modules/assets/jira-version-option.png)
>
>メモ：
>
>* 影響を受けるのは検索モジュールのみです。 現時点では、Fusion コネクターで使用される他の Jira API エンドポイントは、この廃止の影響を受けません。
>
>* 地理的なロールアウトによって不整合が発生する場合があります。 Atlassian はこの変更を地域的に展開しています。つまり、一部の Jira クラウドインスタンスでは、引き続き一時的に古いエンドポイントをサポートしている可能性があります。 これにより、環境間で動作に一貫性がなくなる可能性があります。

#### レコードの検索

この検索モジュールは、指定した検索クエリに一致するJira内のオブジェクト内のレコードを検索します。

この情報は、シナリオ内の後続のモジュールにマッピングできます。

このモジュールを設定する際には、次のフィールドが表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">接続</td> 
   <td> <p>Jira アカウントをWorkfront Fusionに接続する手順については、この記事の「<a href="#connect-jira-software-to-workfront-fusion" class="MCXref xref" data-mc-variable-override="">JiraをWorkfront Fusionに接続する</a>」を参照してください。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">レコードタイプ</td> 
   <td> <p>モジュールで検索するレコードのタイプを選択します。 レコードタイプを選択すると、そのレコードタイプに固有の他のフィールドがモジュールに表示されます。</p> 
    <ul> 
     <li>イシュー</li> 
     <li>プロジェクト</li> 
     <li>ユーザー</li> 
     <li>スプリント</li> 
     <li>ボード</li> 
     <li>Worklog</li> 
     <li>コメント</li> 
     <li>移行の問題</li> 
     <li>カテゴリ</li> 
    </ul> </td> 
  <tr> 
   <td role="rowheader"> <p>最大結果数</p> </td> 
   <td> <p>シナリオの実行サイクルごとにモジュールが取得するレコードの最大数を入力またはマッピングします。</p> </td> 
  </tr> 
   <tr> 
    <td role="rowheader">オフセット</td> 
    <td> 詳細を取得する最初の項目のIDを入力またはマッピングします。 これは、レコードをページ分割する方法です。 オフセットとして5000番目の項目を入力すると、モジュールは5000 ～ 9999の項目を返します。</td> 
   </tr>
  <tr> 
   <td role="rowheader">その他のフィールド</td> 
   <td> その他のフィールドに入力します。 選択したレコードタイプに応じてフィールドを使用できます。 </td> 
  </tr> 
 </tbody> 
</table>
