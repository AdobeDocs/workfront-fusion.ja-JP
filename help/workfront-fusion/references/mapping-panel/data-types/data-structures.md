---
title: データ構造
description: データ構造は、Adobe Workfront Fusion に転送されるデータの形式について詳しく説明したドキュメントです。 このドキュメントに基づいて、シナリオエディターはどのモジュールがどの種類のデータを返すか、または受け取るかを判断できます。 データ構造ドキュメントは、JSON、XML、CSV などのデータ形式をシリアル化したり、解析したりするために一般的によく使用されます。
author: Becky
feature: Workfront Fusion
exl-id: 93abf8a5-a3a1-448e-834b-1cc81b88036b
TQID: 'https://experienceleague.adobe.com/e8cGFEEP3-wxExVZNNRG8bf-6CbpN56xGTGbHSV6MVg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: 0af92f493d112c77e38ceab1cf131405def57c68
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 29%
---
# データ構造

データ構造とは、Adobe Workfront Fusionで処理されるデータのフォーマットを詳細に記述する文書またはパターンです。 このドキュメントに基づいて、シナリオエディターはどのモジュールがどの種類のデータを返すか、または受け取るかを判断できます。 データ構造ドキュメントは、JSON、XML、CSV などのデータ形式をシリアル化したり、解析したりするために一般的によく使用されます。

データ構造は、データ構造ページまたはデータ構造仕様を必要とするモジュールの設定から作成できます。

サポートされているデータ型については、[&#x200B; データ型](/help/workfront-fusion/references/mapping-panel/data-types/item-data-types.md)記事を参照してください。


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

## データ構造の表示と管理

データ構造ページには、チームが所有するデータ構造が一覧表示されます。 各構造について、リストには構造の名前、ID、および厳格モードが有効であるかどうかが表示されます。

データ構造を表示および管理するには：

1. 左側のパネルで「**[!UICONTROL データ構造]**」をクリックします。
1. （オプション）データ構造を作成するには、**データ構造を作成**&#x200B;をクリックします。

   データ構造の作成方法については、「データストアの作成と管理」の「[&#x200B; データ構造の設定](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)」を参照してください。
1. （オプション）リスト内のデータ構造を見つけるには、**[!UICONTROL 検索]** フィールドにその名前またはIDを入力します。
1. （オプション）厳格モードが有効または無効になっている構造のみを表示するには、**厳格**&#x200B;列のヘッダーにあるドロップダウンをクリックしてリストをフィルタリングし、フィルタリングする厳格なステータスを選択します。
1. （オプション）構造のフィールドとネストされたコンテンツを表示するには、その構造の「**[!UICONTROL 構造を表示]**」をクリックします。
1. （オプション）構造が使用されている場所を表示するには、その構造の&#x200B;**[!UICONTROL 依存関係を表示]**&#x200B;をクリックします。

   構造を参照するデータストアとシナリオが一覧表示されます。 データストアまたはシナリオをクリックして開きます。

1. （オプション）構造のフィールドまたは厳格な設定を変更するには、そのデータ構造の横にあるチェックマークをクリックし、画面の下部にあるバーの&#x200B;**編集**&#x200B;をクリックします。

   既存のデータストアまたはシナリオが変更の影響を受ける可能性がある場合は、保存する前に警告が表示されます。

1. （オプション）構造を削除するには、そのデータ構造の横にあるチェックマークをクリックし、画面下部のバーにある&#x200B;**削除**&#x200B;をクリックします。

   * データストアが使用する構造は削除できません。
   * シナリオがこの構造を使用する場合は、警告が表示されます。 続行するには、**[!UICONTROL 削除]**&#x200B;を選択します。
   * Fusionが構造が使用中かどうかを確認できない場合、構造は削除されません。

1. （オプション）複数の構造を一度に削除するには、削除するデータ構造の横にあるチェックマークをクリックし、画面下部のバーにある&#x200B;**Delete**&#x200B;をクリックします。

   Fusionは削除できない構造をスキップします。 終了すると、概要には、削除された内容、スキップされた内容、失敗した内容が一覧表示されます。

## データ構造ジェネレーター

必ずしもデータ構造を構築する必要はありません。 Workfront Fusionは、既存のデータからデータ構造を生成できます。 データサンプルを指定すると、ジェネレーターはそのデータサンプルに基づいてデータ構造を自動的に作成します。 必要に応じて、作成したデータ構造を手動で変更できます。

データ構造を生成するには、「[&#x200B; データ ストアでデータ構造を設定する](/help/workfront-fusion/create-scenarios/map-data/data-stores.md#set-up-the-data-structure)」を参照してください。

![&#x200B; データ構造ジェネレーター](assets/data-structure-generator-350x341.jpg)
