---
title: Webhookの編集
description: WorkfrontおよびWorkfront Planning コネクタの既存のWebhookを編集できます。
author: Becky
feature: Workfront Fusion
exl-id: 86849d21-5a74-43f7-9ccf-dff4421cc981
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '379'
ht-degree: 4%
---
# Web フックを編集

既存のWebhookを編集できます。 これらのWebhookを使用するシナリオでは、新しい設定が使用されるため、新しいWebhookを作成して、影響を受けるすべてのシナリオに手動で割り当てる必要はありません。

Webhookは、次のコネクタに対してのみ編集できます。

* Workfront
* Workfront Planning

>[!IMPORTANT]
>
>Webhookを更新する際には、次の点を考慮してください。
>
>* 編集されたWebhookは、Workfront イベントサブスクリプションによって新しいサブスクリプションとして扱われます。 イベントのサブスクリプション履歴は、別のイベントのサブスクリプションと見なされるため、以前のWebhook設定では保持されません。
>* 古いイベント サブスクリプションから新しいイベント サブスクリプションへの切り替えは、完全に同期されていない可能性があります。 したがって、イベントを2回受信したり（新しいサブスクリプションが古いサブスクリプションの実行開始前に開始された場合）、イベントを見逃したり（古いサブスクリプションが新しいサブスクリプションの実行開始前に停止した場合）することができます。

## Webhookの編集

シナリオまたはWebhook リストからWebhookを編集できます。

### シナリオでのWebhookの編集

>[!NOTE]
>
>この機能は、WorkfrontまたはWorkfront Planningのインスタントトリガーモジュールを持つシナリオでのみ使用できます。

1. 編集するWebhookを含むシナリオに移動します。
1. シナリオのトリガーモジュールで、「Webhook」フィールドの横にあるドロップダウンをクリックし、「**アイテムを編集**」を選択します。

   Webhookの設定ウィンドウが開き、既存の設定が入力されます。

1. Webhookに必要な編集を加えます。
1. 「**保存**」をクリックして Webhook を保存し、モジュールに戻ります。

### Webhook リストからのWebhookの編集

1. 左側のナビゲーションで、**Webhook** ![Webhook アイコン &#x200B;](assets/webhooks-icon.png)を選択します。
1. 編集するWebhookの横にあるチェックボックスをクリックします。
1. 画面下部の青いバナーで、**編集**&#x200B;をクリックします。
1. Webhookに必要な編集を加えます。
1. **保存**&#x200B;をクリックしてWebhookを保存し、Webhook リストに戻ります。

## Webhookの優先順位を設定する

ワーカープール内のすべてのシナリオは、1つのキューを共有します。 多くのシナリオでワーカーが競合する場合、優先度の高いWebhookからのメッセージが最初に処理されます。 既に進行中の実行は中断されません。

Webhookの優先度は、**Webhook** ページの&#x200B;**優先度**&#x200B;列で設定します。 チーム管理者、組織の管理者、組織の所有者は、webhookの優先順位を変更できます。

詳しくは、「シナリオの高速化」の記事の[Webhook priority](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#webhook-priority)を参照してください。
