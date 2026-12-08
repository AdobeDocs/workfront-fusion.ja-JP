---
title: モジュール間での情報のマッピング
description: マッピングとは、項目に構造化されたモジュールの出力を、別のモジュールの入力フィールドに割り当てるプロセスです。
author: Becky
feature: Workfront Fusion
exl-id: 1e3f7729-f48e-451e-a90b-d680c9e3bcbc
TQID: 'https://experienceleague.adobe.com/wKSHupk1Gx2g7ydAOilpbfRnqu-TMY5W8zKEyKd8Slk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: cc160f0e8c2465b4f102b6d1755088335b2a9fe5
workflow-type: tm+mt
source-wordcount: '777'
ht-degree: 50%
---
# モジュール間での情報のマッピング

マッピングとは、あるモジュールの出力を別のモジュールの入力フィールドに割り当てるプロセスです。

マッピングパネルは、前のモジュールから出力された値をシナリオに挿入できるフィールドをクリックすると表示されます。

また、マッピングパネルの関数とマッピングされたアイテムを、入力した静的テキストと組み合わせて数式を作成することもできます。 これらの要素は、互いに内部にネストできます。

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

## 項目のマッピング

2 つ以上のモジュールをリンクして一連のモジュールを作成した後、各モジュールは、それより前のモジュールが出力する項目の値を処理できます。

モジュールの入力フィールドに出力項目を割り当てるには：

1. 左側のパネルの「**[!UICONTROL シナリオ]**」タブをクリックします。
1. データをマッピングするシナリオをSelectします。
1. シナリオの任意の場所をクリックして、シナリオエディターに入ります。
1. 前のモジュールまたはモジュールの出力を処理するモジュールをクリックします。
1. 表示されるモジュール設定パネルで、前のモジュールから出力された項目の値を使用するフィールドをクリックします。

   マッピングパネルが開きます。

1. （オプション）マッピングパネルで特定のフィールドを検索するには、マッピングパネルの検索バーをクリックし、検索する語句を入力します。 リストに表示されるフィールドをクリックします。

   検索結果には検索語が含まれ、大文字と小文字を区別しません。
1. コレクションの要素である値を選択するには、そのコレクションの横にある矢印をクリックし、表示される要素を選択します。

   ![&#x200B; コレクション要素](/help/workfront-fusion/get-started-with-fusion/understand-fusion/assets/new-collection-dropdown.png)

1. マッピングパネルから項目をクリックして、フィールドに挿入します。

詳しくは、[&#x200B; モジュールの設定](/help/workfront-fusion/create-scenarios/add-modules/configure-a-modules-settings.md)を参照してください。


## トラブルシューティング

### 問題：マッピングパネルにアイテムが表示されない

マッピングパネルには、以前のモジュールの出力項目が表示されます。 このパネルに一部の項目が表示されない場合があります。 シナリオエディターで出力が欠落しているモジュールを実行し、マッピングパネルでそれらの項目を後のモジュールに含めることができます。 正確な手順は、モジュールのタイプによって異なります。

* [インスタントトリガー](#instant-trigger)
* [ポーリングトリガー](#polling-trigger)
* [その他のモジュール](#other-modules)

#### インスタントトリガー

1. モジュールを右クリックし、表示されるメニューで「**[!UICONTROL このモジュールのみを実行]**」をクリックします。

   これはインスタントトリガーなので、イベントを監視し始めます。

1. モジュールが監視しているイベントを作成します。

   例えば、モジュールがWorkfront/Watch Events モジュールで、タスクの割り当てを監視している場合は、Workfrontにログインし（Fusion接続が使用していないユーザーとして）、タスクを割り当てます。

1. モジュールの実行が終了したら、モジュールの上のバブルをクリックして、その出力全体を確認します。

   以降のモジュールのマッピングパネルに、モジュールの出力のすべての項目が含まれるようになりました。

#### ポーリングトリガー

1. モジュールを右クリックし、表示されるメニューで「**[!UICONTROL このモジュールのみを実行]**」をクリックします。
1. 出力がない場合は、「**[!UICONTROL 開始場所を選択]**」をクリックして設定を調整します。
1. （条件付き）処理するイベントがない場合は、モジュールが監視するイベントを作成し、手順2を繰り返します。

   例えば、モジュールがWorkfront/Watch レコードモジュールで、タスクの割り当てを監視している場合は、Workfrontにログインし（Fusion接続が使用していないユーザーとして）、タスクを割り当てて、モジュールを再度実行します。

1. モジュールの実行が終了したら、モジュールの上のバブルをクリックして、その出力全体を確認します。

   以降のモジュールのマッピングパネルに、モジュールの出力のすべての項目が含まれるようになりました。

#### その他のモジュール

以下を実行することもできます。

* シナリオ全体（またはモジュールを含む部分のみ）
* 単一モジュール

単一モジュールを実行するには：

1. モジュールを右クリックし、表示されるメニューで「**[!UICONTROL このモジュールのみを実行]**」をクリックします。
1. 入力項目にサンプル値を指定し、**[!UICONTROL OK]**&#x200B;をクリックします。
1. モジュールの実行が終了したら、モジュールの上のバブルをクリックして、その出力全体を確認します。

   以降のモジュールのマッピングパネルに、モジュールの出力のすべての項目が含まれるようになりました。
