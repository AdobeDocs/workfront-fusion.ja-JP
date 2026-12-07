---
title: シナリオのスピードアップ
description: ワーカープール、シナリオ設定、およびシナリオ設計がシナリオの実行速度に与える影響、および速度を上げる方法、速度を下げる方法、または制御する方法について説明します。
author: Becky
feature: Workfront Fusion
exl-id: d0639d59-091d-42c1-8c9b-3bbc2ce9b7a1
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2235'
ht-degree: 4%
---
# シナリオのスピードアップ

シナリオはワーカープールを共有します。 この記事の各設定またはパターンは、シナリオを最速から最も制御されるラインに沿って移動します。 スピードは、シナリオで一度に使用できるワーカーの数と、各ランニングが1人を保持する時間から得られます。

![並列ワーカーからスケジュールされたバッチまで、20件のメッセージを処理する5つの方法](assets/speed-options-overview.gif)

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto">
 <col/>
 <col/>
 <tbody>
  <tr>
   <td role="rowheader">Adobe Workfront パッケージ</td>
   <td>
   <p>任意の Adobe Workfront Workflow パッケージと任意の Adobe Workfront Automation および Integration パッケージ</p>
   <p>Workfront Ultimate</p>
   <p>Workfront Fusion を追加購入した Workfront Prime および Select パッケージ。</p>
   </td>
  </tr>
  <tr>
   <td role="rowheader">Adobe Workfront ライセンス</td>
   <td>
   <p>標準</p>
   <p>Work またはそれ以上</p>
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

+++

## シナリオが従業員を共有する方法

シナリオはワーカープールに割り当てられ、そのwebhookはメッセージをプールの1つのキューに入れます。 プールには何十人もの労働者がおり、すべてのフリーワーカーが次のメッセージをすぐに受け取ります。 メッセージは並行して実行されるため、キューを最も高速にドレインできます。

![3つのシナリオにより、1つの共有キューにメッセージが配置される一方、フリーワーカーはそれぞれ次のメッセージを受け取ります](assets/speed-shared-queue-and-workers.gif)

ワーカープールについて詳しくは、[&#x200B; ワーカープール &#x200B;](/help/workfront-fusion/set-up-and-manage-workfront-fusion/licensing-operations-overview/worker-pools.md)を参照してください。

## コンテンツベロシティの向上

シナリオをスピードアップするには、次の方法があります。

* **並列ワーカーを使用：**&#x200B;これは通常のフローで、[&#x200B; シナリオがワーカーを共有する方法](#how-scenarios-share-workers)で説明されています。 すべてのフリーワーカーは次のメッセージを受け取ります。
* **連続処理をオフにします：** シナリオでは、空いているワーカーの数だけ使用できます。 詳しくは、[連続処理](#sequential-processing)を参照してください。
* **より大きなバッチを処理：**&#x200B;呼び出しまたは実行ごとに、より多くのメッセージを処理します。 詳細については、「[&#x200B; スケジュールに対するバッチ &#x200B;](#batch-on-a-schedule)」を参照してください。
* **スリープを削除または短縮：**&#x200B;すべてのスリープには、何もしないワーカーが含まれています。 詳しくは、[Sleeps](#sleeps)を参照してください。

シナリオ設定の変更方法について詳しくは、[&#x200B; シナリオ設定の設定](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md)を参照してください。

### スケジュールに沿ったバッチ

APIが5のバルクでファイルを受け入れると、1分ごとにスケジュールされたシナリオは、1回の実行ごとに5つのファイルを読み込みます。 スループットは、間隔ごとのバッチサイズですが、パイルの大きさにもとづいています。

![&#x200B; シナリオは1分ごとに実行され、1回の実行ごとに5つのファイルをインポートします](assets/speed-scheduled-batching.gif)

スケジュール設定について詳しくは、[&#x200B; シナリオのスケジュール &#x200B;](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)を参照してください。

## シナリオの速度を下げる方法または制御する方法

### 順次処理

通常、フリーワーカーはメッセージを並行して受け取ります。 Webhook ベースのシナリオは、代わりに順次実行できます。 [!UICONTROL &#x200B; シーケンシャル処理]を有効にすると、シナリオは最大1人のワーカーを予約するので、多くのワーカーが空いている場合でも、一度に1つのメッセージで順番に動作します。 1,000件のメッセージがキューに入れられ、最後の1件は999件のメッセージが待ちます。

![1,000 ドットのグリッドは、順次処理を表示するために1つずつ塗りつぶされます](assets/speed-sequential-processing.gif)

設定について詳しくは、「シナリオ設定の設定」の「[&#x200B; シーケンシャル処理](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#sequential-processing)」を参照してください。

### 順次バッチ処理

並行Webhook シナリオは、ターゲットシステムには高速すぎる可能性があり、シーケンシャルのシナリオは遅すぎる可能性があります。 [!UICONTROL &#x200B; シーケンシャル処理]を有効にしますが、[!UICONTROL &#x200B; サイクルの最大数]を設定することで、各実行でキューからバッチを取り出します。 このシナリオでは、引き続き1人のワーカーが予約され、1回に1回の呼び出しが行われ、バッチサイズによって速度が設定されます。 ターゲットシステムは、一度に複数のコールを見ることはありません。

次の例では、一度に4回の呼び出しで並行して処理する場合、20件のメッセージに10秒、5秒の順次バッチ処理で16秒、および順次処理する場合は40秒かかります。

![20件のメッセージが同時並行処理され、1件ずつ処理され、5件のバッチで順次処理されます](assets/speed-sequential-batching.gif)

設定について詳しくは、「シナリオ設定の構成」の「[最大サイクル数](/help/workfront-fusion/create-scenarios/config-scenarios-settings/configure-scenario-settings.md#maximum-number-of-cycles)」を参照してください。

### スケジュールされた実行

スケジュールされた実行が重複することはありません。 次のティックが到着しても実行が実行されている場合、そのティックはスキップされます。 現在の実行が完了するまで新しい実行は開始されず、次の実行は次のチェックマークで開始されます。 1回の長期旅行には一定の期間が必要です。

![長期実行がまだ実行中の間、スケジュールのチェックマークが保留される](assets/speed-scheduled-runs.gif)

スケジュール設定について詳しくは、[&#x200B; シナリオのスケジュール &#x200B;](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)を参照してください。

### データストアでの公正なキュー

DAMなどのターゲットシステムが一度に1回の書き込みを受け付ける場合、書き込み順序が速度を制御する唯一の方法です。 最初に入って、最初に入って来た大規模プロジェクトのすべてのアセットの後ろに小さなプロジェクトを待たせます。 公正な順序で、2つのプロジェクトは交代します。

次の例では、プロジェクト Aには1,000個のアセットがあり、プロジェクト Bには10個のアセットがあり、書き込みごとに10秒です。 プロジェクト Bは、最初の入力から最初の出力まで約2.8時間待ちます。 プロジェクト Bは3分20秒待ち、プロジェクト Aは100秒遅れます。

![2つのバーにDAMの書き込み順序が表示され、最初から最初に書き込まれた順序とフェアオーダーが比較されます](assets/speed-fair-order.gif)

公正な注文を行うには、作業をデータストアに保存し、毎回最もランクの低い項目を1つのシーケンシャルシナリオで記述します。

![取り込みシナリオはソートされたデータストアを満たし、Dispatcherは最下位ランクをDAMに書き込みます](assets/speed-fair-queue-pattern.gif)

このパターンでは、次の2つのシナリオを使用します。

* **取り込みシナリオ：** Webhookで始まる高速なシーケンシャルシナリオ。 アセットごとに1つのレコードをデータストアに書き込みます。 DAM経由で接続することはなく、スリープすることもありません。
* **Dispatcher シナリオ：** スケジュール済みのシーケンシャルシナリオと、DAMに書き込む唯一のシナリオ。 各サイクルで、ランク順に並べ替えられた保留中のレコードを検索し、到着数を1に制限します。 進行中のレコードにマークを付け、それを書き込み、完了をマークします。

ラウンドは、Dispatcherが最後に取ったレコードのランクです。 新しいプロジェクトは現在のラウンドから始まるため、ライン全体をジャンプしたり、その後ろに後続したりする代わりにローテーションに参加します。 各レコードのランクを計算するには、次の式を使用します。

`rank = max(round, project's last rank) + 1`

データストアの作成方法について詳しくは、[&#x200B; データストアの作成と管理](/help/workfront-fusion/create-scenarios/map-data/data-stores.md)を参照してください。 データストアでレコードを追加、検索、更新する方法について詳しくは、[&#x200B; データストアモジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/data-store-modules.md)を参照してください。 Dispatcher シナリオのスケジュール方法について詳しくは、[&#x200B; シナリオのスケジュール &#x200B;](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)を参照してください。

### スリープ

最後の手段としてのみ睡眠を使用してください。 全てのメッセージに対して睡眠が支払われ、何もしない労働者を抱いている。

シーケンシャルシナリオでは、ワーカーは1人しかいないので、スリープごとにキュー全体が遅れます。 次の例では、各メッセージは2秒の作業を行い、スリープは3秒加算されます。 1人のワーカーでは、1,000通のメッセージがスリープせずに33分、スリープせずに83分かかります。

![&#x200B; スリープモジュールを使用するシナリオと使用しないシナリオ &#x200B;](assets/speed-sleeps-sequential.gif)

順次処理がなければ、他のワーカーは作業を続けます。 同じ4人のワーカーでは、キューのクリア速度は2.5倍遅くなり、8分20秒ではなく20分50秒かかります。 各スリーピングワーカーは、プール内の他のすべてのシナリオでも使用できません。

![&#x200B; スリープモジュールを持つ複数のワーカーと持たないワーカーを使用するシナリオ &#x200B;](assets/speed-sleeps-not-sequential.gif)

Sleep モジュールについて詳しくは、「ツール モジュール」の「[Sleep](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/tools-modules.md#sleep)」を参照してください。

## 作業を分割したり、他のシナリオに電話したりする方法

### HTTPで子シナリオを呼び出す

親シナリオは、[!UICONTROL HTTP] モジュールを持つ子シナリオを呼び出すことができます。 子シナリオは、カスタム Webhookから始まります。 親が待機するかどうかは、子が[!UICONTROL Webhook応答] モジュールで終了するかどうかによって異なります。

* **子にWebhook応答モジュールがありません：** Webhookは一度に`200 Accepted`に回答します。 親シナリオは結果なしで続行され、子シナリオは単独で実行されます。
* **子はWebhook応答モジュールで終了します：**&#x200B;親の[!UICONTROL HTTP] モジュールは待機し、子の結果を取得します。 親は5分まで待ちます。 その後、通常はワーカーが空いていなかったため、`200 Accepted`が取得され、結果は返されません。

待機は、子のキュー待機と子の実行時間（最大5分）です。

![親シナリオは、Webhook応答モジュールを持つ子シナリオと持たない子シナリオを呼び出します](assets/speed-http-to-child-webhook.gif)

カスタム Webhookの作成方法とWebhook応答モジュールの追加方法について詳しくは、[Webhook](/help/workfront-fusion/references/apps-and-modules/universal-connectors/webhooks-updated.md)を参照してください。 HTTP モジュールの設定方法について詳しくは、[HTTP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)を参照してください。 5分間のWebhook応答タイムアウトについて詳しくは、[Fusion パフォーマンスガードレール &#x200B;](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#webhooks)を参照してください。

### チェーン：wait or fire and forget

[!UICONTROL Chain] コネクタは、子シナリオを呼び出します。 デフォルトでは、親シナリオは子シナリオの出力を待機して取得し、待機は親シナリオの40分のタイムアウトにカウントされません。 [!UICONTROL 火と忘れ]では、親は一度に続行しますが、子が実行したか、成功したか、失敗したかは学習しません。 [!UICONTROL 火と忘れ]はデフォルトでオフになっています。

子シナリオは、すべてのルートで[!UICONTROL 親] モジュールへの応答を返す必要があります。 そうでなければ、親は永遠に待ちます。

次の例では、親の実行は子を待って出力を返すときに30秒かかり、[!UICONTROL 火と忘れ]と出力なしの場合は10秒かかります。

![子シナリオを待っている親シナリオと火災および忘れ去り](assets/speed-chain-connector.gif)の比較

連鎖シナリオの仕組みについて詳しくは、[複数のシナリオを連鎖させる](/help/workfront-fusion/create-scenarios/plan-a-scenario/chain-scenarios.md)を参照してください。 チェーンモジュールの設定方法について詳しくは、[&#x200B; チェーンモジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)を参照してください。 シナリオタイムアウトについて詳しくは、[Fusionのパフォーマンスガードレール &#x200B;](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#scenarios)を参照してください。

### イテレーターとアグリゲーター

イテレータは、配列を個別のバンドルに変換します。 その後のモジュールは、同じワーカー上で同じ実行内に、バンドルごとに1回実行されます。 アグリゲーターはバンドルを1つに集めるので、8回の呼び出しは1回のバルク呼び出しまたは1つのファイルになります。

次の例では、1件あたりの呼び出しでは8件の項目に16秒、一括呼び出しでは5秒かかります。

![1件あたりの呼び出し、アグリゲーターと1件の一括呼び出しで処理された8件の項目](assets/speed-iterator-and-aggregator.gif)

詳しくは、[&#x200B; イテレーターモジュール &#x200B;](/help/workfront-fusion/references/modules/iterator-module.md)および[&#x200B; アグリゲーターモジュール &#x200B;](/help/workfront-fusion/references/modules/aggregator-module.md)を参照してください。

### 子シナリオへのファン・アウト

イテレーターだけで、項目を一度に1つ処理します。 代わりに、[!UICONTROL Chain]を[!UICONTROL Fire and Forget]に設定するか、WebhookへのHTTP呼び出しを使用して、各項目を子シナリオに送信します。 その後、フリーワーカーが子どもたちを並行して運営します。 それぞれの子を待つと、プロセスが再び連続します。

次の例では、20項目ごとに10秒かかります。 1回の実行でイテレータは3分20秒かかります。 4人のフリーワーカーで火と忘れて51秒かかります。 子供を待つには3分25秒かかります。

1回の実行でイテレーターが処理した![20個のアイテム。子シナリオに展開し、各子を待ちます](assets/speed-fan-out.gif)

チェーンモジュールとHTTP モジュールの設定方法について詳しくは、[&#x200B; チェーンモジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/tools-and-transformers/chain-modules.md)および[HTTP モジュール &#x200B;](/help/workfront-fusion/references/apps-and-modules/universal-connectors/http-modules.md)を参照してください。

### Webhook priority

プール内のすべてのシナリオは、1つのキューを共有します。 多くの自動化機能が競合に利用されていれば、重要なメッセージが他社に後れを取ることもあります。 Webhookの優先順位を高め、無料のワーカーが最初にメッセージを受け取るようにします。 実行中の実行は中断されません。 [!UICONTROL Webhook] ページの[!UICONTROL 優先度]列で優先度を設定しました。 チーム管理者、組織の管理者、組織の所有者は、変更できます。

次の例では、1人のワーカーが無料で、Webhook Bからの重要なメッセージが届いたときにWebhook Aからの6つのメッセージがキューに入れられます。 各メッセージは4秒です。 同じ優先度で、Bは23秒待ちます。 優先度が高い場合、Bは3秒待ちます。

![1人のワーカーが、同じ優先度を持ち、優先度が高いWebhook Bを持つ2つのWebhookからメッセージを取得します](assets/speed-webhook-priority.gif)

Webhookの優先度を設定する方法について詳しくは、「Webhookの編集」の「[Webhookの優先度を設定する](/help/workfront-fusion/manage-scenarios/edit-webhooks.md#set-a-webhooks-priority)」を参照してください。

## スピードの概要

| アプローチ | 機能 | 速度 |
| --- | --- | --- |
| 並列作業者 | シナリオはワーカープールと1つのキューを共有し、すべてのフリーワーカーが次のメッセージを受け取ります。 スリープはワーカーをビジー状態に保つため、メッセージごとに時間としてカウントされます。 | 1秒あたりのメッセージ数≈メッセージあたりの時間÷無料ワーカー数 |
| 順次処理 | 最大1人のワーカーを予約するので、メッセージは順番に1つずつ実行されます。 | 1秒あたりのメッセージ数= 1÷（作業中+スリープ中） |
| 順次バッチ処理 | 一度に1人のワーカーと1回の呼び出しを保持しますが、実行ごとにバッチを取ります。 | 1秒あたりのメッセージ数= 1回の実行÷のバッチサイズ |
| バッチスケジュール | 杭は任意のサイズにすることができます。 1回の実行で何回の項目が必要で、どれくらいの頻度で開始されるかによってスピードが設定されます。 | 1分あたりのアイテム = バッチサイズ÷間隔 |
| スケジュールされた実行 | 実行が重なることはありません。 実行中に届いたティックはスキップされます。 | 一度に1回の実行のみ |
| シングルスレッドターゲット | 秩序が唯一の手段である。 データストアと1つのシーケンシャルディスパッチャーが最下位ランクになります。 | rank = max （round, project&#39;s last rank） + 1 |
| 子WebhookへのHTTP | 親は、子がWebhook応答モジュールを持っている場合にのみ、子の回答を最大5分待ちます。 | 親待ち=子キュー待ち+子実行時間、最大5分 |
| 連鎖 | 待機中は子の出力を返します。 Fire and Forgetは、親を一気に解放し、子の結果を非表示にします。 | 親の実行=自分の作業+子の実行（待機）または自分の作業（火と忘れる） |
| イテレーターとアグリゲーター | イテレータは、項目ごとに1回ずつ次のモジュールを実行します。 アグリゲーターは、多くのバンドルを1つの呼び出しまたはファイルに変換します。 | 呼び出し=項目（イテレータ）または1 （アグリゲータ付き） |
| ファンアウト | 各項目を待たずに子シナリオに渡します。 | 時間≈項目×項目ごとの時間÷無料作業者 |
| Webhook priority | 優先度の高いWebhookを最初に処理します。 | 優先度の高い順 |
| スリープ | すべてのメッセージに支払われ、労働者は何もしません。 | メッセージあたりの時間=仕事+睡眠 |
