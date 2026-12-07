---
content-type: reference
title: シナリオのスケジュール
description: デフォルトでは、シナリオは 15 分ごとに実行されます。 アクティブ化されたシナリオを実行するタイミングと頻度を定義することで、これを変更できます。 Fusion シナリオは、5 分ごとに実行するようにスケジュールできます。
author: Becky
feature: Workfront Fusion
recommendations: noDisplay, noCatalog
exl-id: 9b74af0d-e7ff-4bf5-974e-0651d0d51f71
TQID: 'https://experienceleague.adobe.com/jWWR3vbD-ShhjTws5p3Gx24C2YfL-qYKHXyssnR-dFM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 93%
---
# シナリオのスケジュール

デフォルトでは、シナリオは 15 分ごとに実行されます。 アクティブ化されたシナリオを実行するタイミングと頻度を定義することで、これを変更できます。 Fusion シナリオは、5 分ごとに実行するようにスケジュールできます。

シナリオのスケジュールされた実行が重複することはありません。 詳細については、「[&#x200B; スケジュール済み実行](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#scheduled-runs)」および「[&#x200B; スケジュールに対するバッチ &#x200B;](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#batch-on-a-schedule)」を参照してください。シナリオの高速化の記事を参照してください。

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
   <p>組織が Workfront Automation および Integration を含まない Select またはPrime Workfront パッケージを持っている場合は、Adobe Workfront Fusion を購入する必要があります。</li></ul>
   </td> 
  </tr>
 </tbody> 
</table>

この表の情報について詳しくは、[ドキュメントのアクセス要件](/help/workfront-fusion/references/licenses-and-roles/access-level-requirements-in-documentation.md)を参照してください。

+++

## シナリオのスケジュール

1. 左側のパネルで「**シナリオ**」タブをクリックします。
1. スケジュールするシナリオをSelectします。
1. シナリオの詳細ページの右上隅で、**[!UICONTROL オプション]**／**[!UICONTROL スケジュール]**&#x200B;をクリックします。

   または

   シナリオのトリガーモジュール上の&#x200B;**[!UICONTROL スケジュール]**&#x200B;アイコン（時計）をクリックします。

1. 次のフィールドに情報を入力します。

   <table style="table-layout:auto">   
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Run scenario]</td> 
      <td> <p>シナリオを実行する頻度を選択し、間隔を選択します。</p> 
       <ul> 
        <li> <p><strong>[!UICONTROL At regular intervals]</strong> </p> <p>実行間隔（分）を入力します。 デフォルト値は 15 分です。</p> </li> 
        <li> <p><strong>[!UICONTROL Once]</strong> </p> <p>シナリオを実行する日時を入力します。 <code>MM/DD/YYYY h:mm A</code> の形式を使用します。 例：<code>06/25/2019 11:00 PM</code>。</p> </li> 
        <li> <p><strong>[!UICONTROL Every day]</strong> </p> <p>シナリオを実行する時間を入力します。 <code>h:mm A</code> の形式を使用します。 例：<code>11:00 PM</code>。</p> </li> 
        <li> <p><strong>[!UICONTROL Days of the week]</strong> </p> <p>日：シナリオを実行する曜日を選択します。 1 つ以上の日を選択できます。</p> <p>時間：選択した日にシナリオを実行する時間を入力します。 <code>h:mm A</code> の形式を使用します。 例： <code>11:00 PM</code></p> </li> 
        <li> <p><strong>[!UICONTROL Days of the month]</strong> </p> <p>日：シナリオを実行する日付を選択します。 1 つ以上の日を選択できます。</p> <p>時間：選択した日にシナリオを実行する時間を入力します。 <code>h:mm A</code> の形式を使用します。 例： <code>11:00 PM</code></p> </li> 
        <li> <p><strong>[!UICONTROL Specified dates]</strong> </p> <p>月：シナリオを実行する月を選択します。 1 つ以上の月を選択できます。</p> <p>日：シナリオを実行する日付を選択します。 1 つ以上の日を選択できます。</p> <p>時間：選択した日にシナリオを実行する時間を入力します。 <code>h:mm A</code> の形式を使用します。 例： <code>11:00 PM</code></p> </li> 
       </ul> <p>メモ：シナリオを実行するには、実行の日付が存在する必要があります。 例えば、31日にスケジュールされているシナリオは、2月、4月、6月、9月、11月には実行されません。これらの月には 31日がないからです。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Advanced scheduling]</td> 
      <td>シナリオを実行する特定の期間を定義できます。 時間間隔、平日、月を指定できます。 時間間隔ごとに、「<strong>[!UICONTROL Add]</strong>」をクリックして、「[!UICONTROL Run scenario]」フィールドの説明に従って、フィールドに入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Start]</td> 
      <td>シナリオの実行を開始する日時を入力します。 <code>MM/DD/YYYY h:mm A</code> 形式を使用します。 例：<code>06/25/2019 11:00 PM</code></td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL End]</td> 
      <td>シナリオの実行を終了する日時を入力します。 <code>MM/DD/YYYY h:mm A</code> 形式を使用します。 例：<code>06/25/2019 11:00 PM</code></td> 
     </tr> 
    </tbody> 
   </table>

1. 「**[!UICONTROL OK]**」をクリックしてスケジュール設定を保存し、シナリオに戻ります。
