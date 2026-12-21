---
product-previous: workfront-fusion
product-area: workfront-integrations
navigation-topic: connections-annd-webhooks
title: 接続の管理
description: ほとんどのアプリでは、接続を作成する必要があります。それによって、Adobe Workfront Fusion は特定のシナリオの設定に従って、特定のサードパーティサービスと通信できます。
author: Becky
feature: Workfront Fusion
exl-id: 26d7caad-8e12-4f04-ac7c-f71686c90ee6
TQID: 'https://experienceleague.adobe.com/P-zEd2tJCk9-uzE1xW6COpTCdFJiIq4NwGRLDdpCSVU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7252a103ae60c7f21453caa069fd3fdb6013f8c1
workflow-type: tm+mt
source-wordcount: '1351'
ht-degree: 13%
---
# 接続の管理

接続は、Fusion がアプリケーションへのアクセスに使用する認証と権限を表します。 アプリケーションごとに1つ以上の接続を作成でき、複数のモジュールまたはシナリオで同じ接続を使用できます。

これらの接続は、「接続」エリアで管理できます。

接続について詳しくは、[接続の概要](/help/workfront-fusion/get-started-with-fusion/understand-fusion/connection-overview.md)を参照してください。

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
   <p>コネクターベース（レガシー）: Workfront以外のアプリケーションに接続するには、作業の自動化と統合用のWorkfront Fusionが必要です </p>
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

## 接続の表示と管理

「接続」エリアからすべての接続を管理できます。

>[!NOTE]
>
>接続はチームが所有します。 探している接続が見つからない場合は、正しいチームを表示していることを確認してください。
>
>新しいチームを選択するには、左側のナビゲーションでチーム名をクリックし、新しいチームを選択します。

1. 「接続」領域を開くには、左側のナビゲーションで「**接続** ![接続」アイコン &#x200B;](assets/connections-icon.png)」をクリックします。
1. 管理する接続を見つけ、その接続の行で次の1つ以上の手順を実行します。
1. （オプション）環境と接続タイプを割り当てるには、**環境**&#x200B;および&#x200B;**タイプ** ドロップダウンをクリックし、オプションを選択します。
1. （オプション）接続に対してWorkfront Fusionに付与された権限を表示するには、表示アイコン ![接続の権限を表示](assets/view-connection-permissions.png)をクリックします。
1. （オプション）接続の名前を変更するには、接続名を強調表示し、新しい名前を入力します。
1. （オプション）パスワード、クライアントシークレット、Vault DNSなどの接続の設定を変更するには、接続の横にあるチェックボックスをオンにし、画面下部にある「**編集**」をクリックします。 詳しくは、[接続の編集](#edit-a-connection)を参照してください。
1. （オプション）接続を再認証するには、接続の横にあるチェックボックスをオンにし、画面下部にある「**再認証**」をクリックします。
1. （オプション）接続を削除するには、接続の横にあるチェックボックスをオンにし、画面下部の&#x200B;**削除**&#x200B;をクリックしてから、**本当か**&#x200B;をクリックします。
1. （オプション）サービスへの接続が正常に確立されたことを確認するには、接続の横にあるチェックボックスをオンにし、画面下部の「**確認**」をクリックします。
1. （オプション）この接続を使用するアクティブなシナリオを表示するには、接続の横にあるチェックボックスをオンにし、**アクティブなシナリオを取得**&#x200B;をクリックします。 次に、「アクティブなシナリオ」リストのシナリオをクリックして、そのシナリオに移動できます。

## 接続の編集

* [接続の編集](#edit-a-connection-1)
* [編集、再認証、または検証](#edit-reauthorize-or-verify)
* [トラブルシューティング](#troubleshooting)

**Edit** アクションを使用すると、新しい接続を作成することなく、パスワード、クライアントシークレット、Vault DNS、Workfront インスタンスなどの既存のVeeva Vault、Adobe Workfront、Workfront Planning接続の設定を変更できます。 シナリオは同じ接続を使用し続けるので、何かを再マッピングする必要はありません。

変更は、Workfront Fusionが動作することを確認した後にのみ保存されます。 新しい値が拒否された場合、何も保存されず、接続は以前の設定で引き続き機能します。

編集は現在、次のアプリへの接続でのみ使用できます。 他のアプリの接続には編集アクションがありません。 接続タイプごとに編集できるフィールドについては、次を参照してください。

* [Veeva Vault接続の編集](/help/workfront-fusion/references/apps-and-modules/third-party-connectors/veeva-vault-modules.md#edit-a-veeva-vault-connection)
* [Workfront接続の編集](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-modules.md#edit-a-workfront-connection)
* [Workfront Planning接続の編集](/help/workfront-fusion/references/apps-and-modules/adobe-connectors/workfront-planning-modules.md#edit-a-workfront-planning-connection)

### 接続の編集

>[!IMPORTANT]
>
>* チーム内の接続を表示および編集するための権限が必要です。 この権限がない場合、「編集」オプションは表示されません。
>* このプロセスを開始する前に、新しいフィールド値を準備しておくことをお勧めします。 パスワードタイプのフィールドは表示されません。 フォーム内は常に空であり、他の変更を行っている場合でも、再度入力する必要があります。
>* ログインウィンドウを開く接続タイプの場合は、ブラウザーでFusionのポップアップを許可します。

1. チームの&#x200B;**接続** ページを開きます。
1. Select変更する接続のチェックボックス。

   アクション バーが画面の下部に表示され、オプション **編集**、**確認**、**再認証**、**アクティブなシナリオの取得**、および&#x200B;**削除**&#x200B;が表示されます。
1. 「**編集**」をクリックします。

   フォームが開き、接続の名前がタイトルとして表示され、変更できるフィールドが現在の値で入力されます。 パスワード フィールドと秘密鍵フィールドが空です。
1. （オプション）詳細フィールドを変更するには、**詳細設定を表示**&#x200B;を選択します。
1. 値を変更し、空の必須シークレットを再入力します。
1. 「**保存**」をクリックします。

   Fusionは、新しい値を使用して接続をテストします。 これには数秒かかります。
1. （条件付き）サインインウィンドウが表示された場合は、ログインしてアクセスを承認します。 ウィンドウが閉じ、Fusionが接続をテストします。

   チェックに成功すると、フォームが閉じ、**編集**&#x200B;の横に緑色のチェックマークが表示され、リストが更新されます。 新しい設定は保存され、次回の実行時にすべてのシナリオで使用されます。

   チェックが失敗した場合、フォームは開いたままになり、「Accounts verify failed」やVeevaまたはAdobeのエラーなどの理由が表示されます。 何も保存されていません。 値を修正して&#x200B;**保存**&#x200B;をもう一度クリックするか、**閉じる**&#x200B;をクリックして以前の設定を維持します。

>[!TIP]
>
>接続を編集する前に、「**アクティブなシナリオを取得**」をクリックして、どのシナリオがそれを使用しているかを確認します。 編集では、これらのシナリオは変更されませんが、次の実行から新しい設定を使用します。

### 編集、再認証、または検証

| アクション | 次の場合に使用 | 機能 |
| --- | --- | --- |
| 編集 | 設定が変更されました：新しいパスワードまたはクライアントシークレット、別のVault DNSまたはプロファイル、別のWorkfront インスタンスまたはレーン、または別のスコープ。 | 設定を変更し、新しい値をチェックし、チェックが成功した場合にのみ保存できます。 |
| 再認証 | 設定は引き続き正しいですが、認証の有効期限が切れているか、取り消されました。 | 現在の設定で再度ログインします。 何も変えることはできない。 |
| 検証 | 接続が機能するかどうかを確認するだけです。 | 現在の設定で接続をテストします。 何も変わりません。 |

### 接続編集のトラブルシューティング

| 症状 | 原因と解決策 |
| --- | --- |
| 「編集」オプションは表示されません | Veeva Vault、Adobe Workfront、またはWorkfront Planning用の接続がないか、このチームで接続を編集する権限がありません。 |
| フォームに「この接続で設定するものはありません」と表示されます。 | 接続タイプに編集可能なフィールドがありません。 |
| フォームに「Accounts verify failed」またはVeevaまたはAdobeのエラーが表示される | 新しい値が拒否されました。例えば、間違ったパスワードや秘密鍵、Vault DNS、プロファイル、インスタンス名、レーンなどが拒否されました。 何も保存されませんでした。 値を修正して、もう一度保存します。 |
| ログイン接続の「保存」をクリックしても何も起こりません | ブラウザーがログインウィンドウをブロックしました。 Fusionのポップアップを許可して、もう一度保存します。 |
| ログイン ウィンドウを終了せずに閉じました | 何も保存されず、接続は以前の設定を保持します。 Fusionは変更されていない接続をテストするため、フォームは接続が検証されたことを報告する場合があります。 「編集」をもう一度開いて、変更を適用します。 |
| 保存には数秒かかります | 今期待されているものです。 Fusionは、保存する前に新しい値を使用して接続をテストします。 |

## 接続を更新する

Workfront Fusionは通常、特定のサービスに対するアクセス権を無制限に取得します。 一部のアプリケーションでは、一定期間が経過した後にアクセス権限を更新する必要があります。 このような場合、アクセス権が失効する直前に、Workfront Fusionからメールで通知が送信されます。

接続を更新するには：

1. 「接続」領域を開くには、左側のナビゲーションで「**接続** ![接続」アイコン &#x200B;](assets/connections-icon.png)」をクリックします。
1. 更新する接続を探します。
1. その接続の行で、接続の横にあるチェックボックスをオンにし、画面下部の「**再認証**」をクリックします。

## リソース

* 環境やタイプなどの接続メタデータについて詳しくは、[接続メタデータ &#x200B;](/help/workfront-fusion/references/connections/connection-metadata.md)を参照してください。
