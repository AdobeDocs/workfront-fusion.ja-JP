---
title: Power BI モジュール
description: Adobe Workfront Fusion を使用するには、Adobe Workfront ライセンスに加えて、Adobe Workfront Fusion ライセンスが必要です。
author: Becky
feature: Workfront Fusion
exl-id: 73eb70e1-3f3d-419d-9cde-3ec3cda224f8
TQID: 'https://experienceleague.adobe.com/JYHqJHWDLrc6DDe6L8UwgKUCU0nxXib0ESCGYdMz4nQ'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e1f947788b59c7bc668bb5f751b8726ed2fd3177
workflow-type: tm+mt
source-wordcount: '3277'
ht-degree: 77%
---
# [!DNL Power BI] モジュール

[!DNL Power BI] は、データを視覚化し、関係者に提示できるアプリケーションです。 様々なソースからデータを取得できます。

>[!NOTE]
>
>Workfront Fusionはデータソースではありません。 Workfront Fusionでは、データソースを作成および使用できますが、データは保存されません。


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

## Microsoft Power BI APIについて

Microsoft Power BI コネクタでは、次の機能が使用されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">ベース URL</td> 
   <td> https://api.powerbi.com/v1.0</td> 
  </tr> 
  <tr> 
   <td role="rowheader">API バージョン</td> 
   <td> v1.0 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">API タグ</td> 
   <td>v1.0.2</td> 
  </tr>
 </tbody> 
 </table>

## [!DNL Power BI] を Workfront Fusion に接続 {#connect-power-bi-to-workfront-fusion}

* [個人アカウントを使用してPower BIをWorkfront Fusionに接続する](#connect-power-bi-to-workfront-fusion-using-a-personal-account)
* [サービスプリンシパルを使用してPower BIをWorkfront Fusionに接続する](#connect-power-bi-to-workfront-fusion-using-a-service-principal)

### 個人アカウントを使用してPower BIをWorkfront Fusionに接続する

[!DNL Power BI] アカウントを個人アカウントでWorkfront Fusionに接続する方法については、[Adobe Workfront Fusionへの接続の作成 – 基本的な手順](/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md)を参照してください。

### サービスプリンシパルを使用してPower BIをWorkfront Fusionに接続する

個人アカウントの代わりにサービスプリンシパル（アプリケーション API接続）を使用する接続を作成できます。 これは、接続を特定のユーザーではなく、アプリケーションまたはサービス IDとして実行する場合に便利です。 これは、例えば、その人が会社を辞めたり、パスワードを変更したりしても、統合が壊れないことで役立つ可能性があります。

+++ サービスプリンシパルを使用してPower BIをAdobe Workfront Fusionに接続する手順を表示するには、を展開します。

>[!IMPORTANT]
>
>この接続タイプは、[&#x200B; アプリ &#x200B;](#apps) カテゴリのモジュールを除くすべての[!DNL Power BI] モジュールで使用できます。 Apps モジュールは、サービスプリンシパル認証をサポートしていません。 それらを使用するには、個人アカウントとの接続を作成します。

* [サービスプリンシパルを使用してPower BIをWorkfront Fusionに接続するための前提条件](#prerequisites-to-connecting-power-bi-to-workfront-fusion-using-a-service-principal)
* [Microsoft Entra IDでアプリ登録を作成する](#create-the-app-registration-in-microsoft-entra-id-service-principal)
* [クライアントシークレットの作成](#create-a-client-secret-service-principal)
* [接続の詳細を収集](#collect-your-connection-details-service-principal)
* [サービスプリンシパルにPower BIへのアクセス権を付与する](#give-the-service-principal-access-to-power-bi)
* [接続の作成](#create-the-connection-service-principal)

#### サービスプリンシパルを使用してPower BIをWorkfront Fusionに接続するための前提条件

この接続を作成するには、次のものが必要です。

* **グローバル管理者**&#x200B;または&#x200B;**アプリケーション管理者**&#x200B;がMicrosoft Entra IDでアクセスし、アプリを登録します。 このアクセス権をお持ちでない場合は、IT チームまたはID チームの誰かにその手順を完了するように依頼してください。
* Power BIへの管理者アクセス権を付与し、サービスプリンシパルにPower BI コンテンツへのアクセス権を付与します。 これは、多くの場合、Microsoft Entra IDを管理する人とは異なる人物です。

#### Microsoft Entra ID （サービスプリンシパル）でのアプリ登録の作成 {#create-the-app-registration-in-microsoft-entra-id-service-principal}

1. [!DNL Microsoft Entra]管理センターにログインします。
1. **[!UICONTROL アプリ登録]** > **[!UICONTROL 新規登録]**&#x200B;に移動します。
1. アプリに明確で認識可能な名前を付けます。 例：`Workfront Fusion Power BI Integration`
1. **[!UICONTROL リダイレクト URI]**&#x200B;を空白のままにします。 この接続には、ブラウザーを介してログインするユーザーは含まれません。
1. Select **[!UICONTROL 登録]**。
1. 引き続き[&#x200B; クライアントシークレットの作成](#create-a-client-secret-service-principal)を続行します。

#### クライアントシークレットの作成 {#create-a-client-secret-service-principal}

1. 新しいアプリの登録で、**[!UICONTROL 証明書とシークレット]**&#x200B;に移動します。
1. Select **[!UICONTROL 新しいクライアントシークレット]**&#x200B;を作成し、説明を追加して、有効期限を選択します。
1. Select **[!UICONTROL 追加]**。
1. 秘密鍵の&#x200B;**[!UICONTROL 値]**&#x200B;をすぐにコピーします。 1回だけ表示されます。 コピーする前に移動する場合は、新しいコピーを作成する必要があります。
1. 引き続き[接続の詳細を収集](#collect-your-connection-details-service-principal)してください。

#### 接続の詳細を収集する（サービスプリンシパル） {#collect-your-connection-details-service-principal}

1. アプリ登録の&#x200B;**[!UICONTROL 概要]** ページから、次の値に注意してください。 モジュールで接続を作成する際に、これらの項目を入力します。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL テナント ID]</td>
      <td>概要ページで、<b> ディレクトリ （テナント） ID</b>というラベルが付いています。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>概要ページに「<b> アプリケーション （クライアント） ID</b>」というラベルが付いています。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td><a href="#create-a-client-secret-service-principal" class="MCXref xref">でコピーした値は、クライアントシークレットを作成</a>します。</td>
     </tr>
    </tbody>
   </table>

1. 引き続き[&#x200B; サービスプリンシパルにPower BI](#give-the-service-principal-access-to-power-bi)へのアクセス権を付与します。

#### サービスプリンシパルにPower BIへのアクセス権を付与する

Microsoft Entra IDにアプリを登録すると、そのIDのみが作成されます。 アプリに[!DNL Power BI] データへのアクセス権はまだ付与されていません。 そのアクセス権を[!DNL Power BI]で付与します。

手順については、Power BIのドキュメントを参照してください。

#### 接続の作成 {#create-the-connection-service-principal}

1. [!DNL Power BI] モジュールで、[!UICONTROL 接続] フィールドの横にある&#x200B;**[!UICONTROL 追加]**&#x200B;をクリックして、**[!UICONTROL 接続を作成]** ボックスを開きます。
1. [!UICONTROL Connection type] フィールドで、**[!UICONTROL Microsoft Power BI （Application API）]**&#x200B;を選択します。
1. 次のフィールドに入力します。

   <table style="table-layout:auto">
    <col>
    <col>
    <tbody>
     <tr>
      <td role="rowheader">[!UICONTROL Connection name]</td>
      <td>作成する接続の名前を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL テナント ID]</td>
      <td>アプリ登録の概要ページから<b> ディレクトリ（テナント） ID</b>を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client ID]</td>
      <td>アプリ登録の概要ページから<b> アプリケーション （クライアント） ID</b>を入力します。</td>
     </tr>
     <tr>
      <td role="rowheader">[!UICONTROL Client Secret]</td>
      <td><a href="#create-a-client-secret-service-principal" class="MCXref xref"> クライアントシークレットの作成</a>でコピーしたクライアントシークレット値を入力します。</td>
     </tr>
    </tbody>
   </table>

1. 「**[!UICONTROL 続行]**」をクリックして接続を保存し、モジュールに戻ります。

   すべてが正しく設定されていれば、接続は正常に検証されます。

+++

## [!DNL Power BI] モジュールとそのフィールド

[!DNL Power BI] を設定すると、Workfront Fusion には以下のフィールドが表示されます。 これらと共に、アプリやサービスのアクセスレベルなどの要因に応じて、追加のフィールドが表示される場合があります。 モジュール内の太字のタイトルは、必須フィールドを示します。

フィールドまたは関数の上にマップボタンが表示されている場合は、このボタンを使用すると、そのフィールドの変数や関数を設定できます。 詳しくは、[Adobe Workfront Fusion でのモジュール間の情報のマッピング](/help/workfront-fusion/create-scenarios/map-data/map-data-from-one-to-another.md)を参照してください。

![マップ切り替え](/help/workfront-fusion/references/apps-and-modules/assets/map-toggle-350x74.png)

* [ダッシュボード](#dashboards)
* [レポート](#reports)
* [データセット](#dataset)
* [アプリ](#apps)
* [その他](#other)

### ダッシュボード

* [ダッシュボードの作成](#create-a-dashboard)
* [ダッシュボードを入手](#get-a-dashboard)
* [ダッシュボードタイルを入手](#get-a-dashboard-tile)
* [リストダッシュボードタイル](#list-dashboard-tiles)
* [リストダッシュボード](#list-dashboards)

#### [!UICONTROL ダッシュボードを作成]

このアクションモジュールは、新しいダッシュボードを作成します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>ダッシュボードの名前を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>新しいダッシュボードを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL ダッシュボードを取得]

このアクションモジュールは、指定されたダッシュボードのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
      <td>
        <p>メタデータを取得するダッシュボードを選択するオプションを選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>メタデータを取得するダッシュボードの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>メタデータを取得するダッシュボードを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL ダッシュボードタイルを取得]

このアクションモジュールは、指定されたダッシュボードタイルのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
      <td>
        <p>オプションを選択またはマッピングしてて、取得するダッシュボードの詳細を選択します。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dashboard ID]</td>
      <td>
        <p>詳細を取得するダッシュボードの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tile ID]</td>
      <td>詳細を取得する [!DNL Power BI] タイルの ID を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>取得するタイルを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL ダッシュボードタイルのリスト]

この検索モジュールは、ダッシュボードタイルのリストを取得します。

<table>
<col/>
<col/>
<tbody>
  <tr>
    <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Enter a Dashboard ID]</td>
    <td>
      <p>オプションを選択またはマッピングして、タイルをリストするダッシュボードを選択します。</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Dashboard ID]</td>
    <td>
      <p>リストするタイルが含まれるダッシュボードの ID を入力またはマッピングします。</p>
    </td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Group ID]  </td>
    <td>リストするタイルを含むダッシュボードを所有するグループの ID を選択またはマッピングします。</td>
  </tr>
  <tr>
    <td role="rowheader">[!UICONTROL Limit]  </td>
    <td>
      <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
    </td>
  </tr>
</tbody>
</table>

#### [!UICONTROL ダッシュボードのリスト]

この検索モジュールは、ダッシュボードのリストを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>
        <p>リストするダッシュボードを所有するグループの ID を選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

### レポート

* [レポートのコピー](#copy-a-report)
* [レポートの削除](#delete-a-report)
* [レポートを読む](#get-a-report)
* [レポートの一覧表示](#list-reports)

#### [!UICONTROL レポートをコピー]

このアクションモジュールは、既存のレポートをコピーします。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>コピーするレポートを選択するオプションを選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>コピーするレポートの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>コピーするレポートを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL New Copied Report Name]</td>
      <td>新しいレポートの名前を入力またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL レポートを削除]

このアクションモジュールは、レポートを削除します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>削除するレポートを選択するオプションを選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>削除するレポートの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>削除するレポートを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL レポートを取得]

このアクションモジュールは、指定されたレポートのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>メタデータを取得するレポートを選択するオプションを選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>メタデータを取得するレポートの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>メタデータを取得するレポートを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL レポートをリスト]

この検索モジュールは、レポートのリストを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>
        <p>リストするレポートを所有するグループの ID を選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>


### データセット

* [データセットテーブルの行の追加/削除](#add-or-delete-rows-in-a-dataset-table)
* [データセットの作成](#create-a-dataset)
* [データセットの削除](#delete-a-dataset)
* [データセットを取得](#get-a-dataset)
* [データセットのリスト](#list-datasets)
* [データセットの更新](#refresh-a-dataset)

#### [!UICONTROL データセットテーブルの行の追加または削除]

このアクションモジュールは、指定したプッシュデータセットテーブルの行を追加または削除します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a table]</td>
      <td>Selectまたはマッピングを使用して、調整するテーブルを含むデータセットを選択します。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dataset ID]</td>
      <td>追加または削除する行が含まれるデータセットの ID を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Table Name]  </td>
      <td>
        <p>追加または削除する行を含むテーブルの名前を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>データセットを所有するグループの ID を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Select the Action]</td>
      <td>
        <p>実行するアクションを選択またはマッピングします。</p>
        <ul>
          <li>
            <p>[!UICONTROL Add rows]</p>
          </li>
          <li>
            <p>[!UICONTROL Delete All Rows]</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>
        <p>行フィールドを追加します。</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Key]</b>
            </p>
            <p>キー名を入力またはマッピングします。</p>
          </li>
          <li>
            <p><b>[!UICONTROL Field Type]</b>
            </p>
            <p>フィールドタイプを選択またはマッピングします。</p>
            <ul>
              <li>
                <p>ブール値</p>
              </li>
              <li>
                <p>日付</p>
              </li>
              <li>
                <p>テキスト</p>
              </li>
              <li>
                <p>数値</p>
              </li>
            </ul>
          </li>
          <li>
            <p>[!UICONTROL Value]</p>
            <p>キー値を入力またはマッピングします。</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL データセットを作成]

このアクションモジュールは、新しいデータセットを作成します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>データセットの名前を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>新しいデータセットを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Default Mode]</td>
      <td>
        <p>データセットのデフォルトモードを選択またはマッピングします。</p>
        <ul>
          <li>
            <p><b>[!UICONTROL As Azure]</b>：次とのライブ接続を持つデータセット [!DNL Azure Analysis Service]</p>
          </li>
          <li>
            <p><b>[!UICONTROL As on Prem]</b>：[!DNL On-premise Analysis] サービスとのライブ接続を持つデータセット</p>
          </li>
          <li>
            <p><b>[!DNL Push]</b>：次にデータをプッシュするためのプログラムでアクセスできるデータセット [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Push Streaming]</b>：データストリーミングをサポートし、データを次にプログラムでプッシュするためのアクセスを可能にするデータセット [!DNL Power BI]</p>
          </li>
          <li>
            <p><b>[!DNL Streaming]</b>：データストリーミングをサポートするデータセット</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Tables]</td>
      <td>データセットにテーブルを追加します。 フィールドについては、<a href="#Table" class="MCXref_0">テーブルのフィールド</a>を参照してください。</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Data sources]</td>
      <td>データソースを追加します。 フィールドについては、<a href="#Data" class="MCXref_0">データソースのフィールド</a>を参照してください。</td>
    </tr>
    <tr>
      <td role="rowheader">[!DNL Default Retention Policy]  </td>
      <td>
        <p>データセットの意図的なポリシーを選択またはマッピングします。</p>
        <ul>
          <li>
            <p>[!UICONTROL None]</p>
          </li>
          <li>
            <p>[!UICONTROL Basic FIFO]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

##### テーブルのフィールド

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Name]</td>
      <td>
        <p>  テーブルの名前を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Columns]</td>
      <td>
        <p>列を追加します。</p>
        <ul>
          <li>
            <p><b>[!UICONTROL Name]</b>
            </p>
            <p>列名を入力（マッピング）します。</p>
          </li>
          <li>
            <p><b>[!UICONTROL Data Type]</b>
            </p>
            <p>データタイプを選択またはマッピングします。</p>
            <ul>
              <li>
                <p>[!UICONTROL String]</p>
              </li>
              <li>
                <p>[!UICONTROL Integer]</p>
              </li>
              <li>
                <p>[!UICONTROL Boolean]</p>
              </li>
              <li>
                <p>[!UICONTROL Date Time]</p>
              </li>
            </ul>
          </li>
          <li>
            <p><b>[!UICONTROL Format String]</b>
            </p>
            <p>フォーマット文字列を入力（マッピング）します。</p>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Rows]</td>
      <td>行の詳細を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Measures]</td>
      <td>テーブルの測定を追加します。</td>
    </tr>
  </tbody>
</table>

##### データソースフィールド

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Database]  </td>
      <td>
        <p>使用するデータベースを入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Server]  </td>
      <td>
        <p>使用するサーバーの名前を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL URL]  </td>
      <td>
        <p>使用する URL を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Data source ID]</td>
      <td>
        <p>  データソースの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Data source Type]  </td>
      <td>
        <p>データソースタイプを選択またはマッピングします。 （例： SQL）。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Gateway ID]  </td>
      <td>使用するゲートウェイの ID を入力またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL データセットの削除]

このアクションモジュールでは、データセットを削除します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>削除するデータセットを選択するオプションを選択するか、マッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>削除するデータセットの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>削除するデータセットを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL データセットを取得]

このアクションモジュールは、指定したデータセットのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a Report ID]</td>
      <td>
        <p>メタデータを取得するレポートを選択するオプションを選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>メタデータを取得するデータセットの ID を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>メタデータを取得するデータセットを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL データセットをリスト]

この検索モジュールは、データセットのリストを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>メタデータを取得するレポートを所有するグループの ID を選択またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]</td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL データセットの更新]

このアクションモジュールは、指定したデータセットを更新します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Enter a dataset]</td>
      <td>更新するデータセットを選択するオプションを選択するか、マッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Dataset ID]</td>
      <td>更新するデータセットの ID を入力するか、マッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Table Name]  </td>
      <td>
        <p>追加または削除する行を含むテーブルの名前を入力またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Group ID]  </td>
      <td>データセットを所有するグループの ID を入力またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Notify Option]  </td>
      <td>
        <p>通知するオプションを選択またはマッピングします。</p>
        <ul>
          <li>
            <p>[!UICONTROL Mail on Completion]</p>
          </li>
          <li>
            <p>[!UICONTROL Mail on Failure]</p>
          </li>
          <li>
            <p>[!UICONTROL No Notification]</p>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### アプリ

>[!NOTE]
>
>Apps モジュールは、サービスプリンシパル接続タイプをサポートしていません。 詳しくは、[&#x200B; サービスプリンシパルを使用してPower BIをWorkfront Fusionに接続する](#connect-power-bi-to-workfront-fusion-using-a-service-principal)を参照してください。

* [アプリを入手](#get-an-app)
* [アプリのダッシュボードを取得](#get-an-apps-dashboard)
* [アプリのレポートを取得](#get-an-apps-report)
* [アプリのダッシュボードを一覧表示](#list-apps-dashboards)
* [アプリのレポートを一覧表示](#list-apps-reports)
* [アプリの一覧表示](#list-apps)
* [アプリを見る](#watch-apps)

#### [!UICONTROL アプリの入手]

このアクションモジュールでは、指定されたアプリのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>取得するアプリの ID を選択またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL アプリのダッシュボードの取得]

このアクションモジュールでは、指定したアプリのダッシュボードのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>取得するダッシュボードを含むアプリの ID を選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>  取得するダッシュボードの ID を選択またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL アプリのレポートの取得]

このアクションモジュールでは、指定したアプリのレポートのメタデータを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]  </td>
      <td>
        <p>取得するレポートを含むアプリの ID を選択またはマッピングします。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Report ID]</td>
      <td>
        <p>  取得するレポートの ID を選択またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL アプリのリスト]

この検索モジュールでは、インストールされているすべてのアプリのリストが取得されます。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL アプリのダッシュボードのリスト]

この検索モジュールでは、指定されたアプリからダッシュボードのリストを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]</td>
      <td>ダッシュボードのリスト元となるアプリの ID を選択またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL アプリのレポートのリスト]

この検索モジュールでは、指定したアプリからすべてのレポートのリストを取得します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL App ID]</td>
      <td>レポートのリスト元となるアプリの ID を選択またはマッピングします。</td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

#### [!UICONTROL アプリの監視]

このトリガーモジュールでは、アプリが更新された時点でシナリオを開始します。

<table>
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Limit]  </td>
      <td>
        <p>各シナリオの実行サイクル中に、モジュールが返すレコードの最大数を入力またはマッピングします。</p>
      </td>
    </tr>
  </tbody>
</table>

### その他

#### [!UICONTROL API 呼び出しの実行]

このアクションモジュールは、[!DNL Power BI] API に対して API 呼び出しを実行します。

<table style="table-layout:auto"> 
  <col/>
  <col/>
  <tbody>
    <tr>
      <td role="rowheader">[!UICONTROL Connection]</td>
   <td> <p>[!DNL Power BI] アカウントを Workfront Fusion に接続する手順について詳しくは、<a href="/help/workfront-fusion/create-scenarios/connect-to-apps/connect-to-fusion-general.md" class="MCXref xref" data-mc-variable-override="">Adobe Workfront Fusion への接続の作成 - 基本手順</a>を参照してください</p> </td> 
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Path]</p>
      </td>
      <td>
        <p><code>https://api.powerbi.com</code> からの相対パスを入力します。 例：<code>/v1.0/myorg/datasets</code>。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">
        <p>[!UICONTROL Method]</p>
      </td>
      <td>
        <p>API 呼び出しを設定する必要がある [!UICONTROL HTTP] リクエストメソッドを選択します。 詳しくは、[!UICONTROL HTTP] リクエストメソッドを参照してください。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Headers]</td>
      <td>
        <p>リクエストのヘッダーを標準 JSON オブジェクトの形式で追加します。</p>
        <p>例： <code>{"Content-type":"application/json"}</code></p>
        <p>Workfront Fusion は、認証ヘッダーと x-api-key ヘッダーを自動的に追加します。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Query String]  </td>
      <td>
        <p>リクエストクエリ文字列を入力します。</p>
      </td>
    </tr>
    <tr>
      <td role="rowheader">[!UICONTROL Body]</td>
   <td> <p>標準の JSON オブジェクトの形式で、API 呼び出しの本文の内容を追加します。</p> <p>メモ：  <p><code>if</code> などの条件文を JSON で使用する場合は、条件文を引用符で囲みます。</p> 
     <div class="example" data-mc-autonum="<b>Example: </b>"> 
      <p> <img src="/help/workfront-fusion/references/apps-and-modules/assets/quotes-in-json-350x120.png" style="width: 350;height: 120;"> </p> 
     </div> </p> </td>     </tr>
  </tbody>
</table>
