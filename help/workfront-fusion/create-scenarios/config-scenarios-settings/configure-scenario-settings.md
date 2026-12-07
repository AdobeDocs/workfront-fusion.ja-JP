---
content-type: reference
title: シナリオ設定の指定
description: シナリオ設定パネルで、シナリオの特定の設定を行うことができます。
author: Becky
feature: Workfront Fusion
exl-id: 105e3d39-b0ef-4c22-901d-fb4f29e685a9
TQID: 'https://experienceleague.adobe.com/3EtKXHUMeJ7FL9pEJpYVpT59fvnlyeC1BMpMK2KGD6M'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c3a155b4-a54b-4a82-a3d2-c8f0f971673e
    internal-label: Workfront Fusion
source-git-commit: e6c44343cd4939fde7be15aad396391a8667a426
workflow-type: tm+mt
source-wordcount: '2005'
ht-degree: 29%
---
# シナリオ設定の指定

シナリオ設定パネルで、シナリオの特定の設定を行うことができます。

>[!NOTE]
>
>Workfront Fusionは、シナリオエディターを新しいエクスペリエンスに移行中です。 この移行中は、従来のエクスペリエンスと新しいエクスペリエンスの両方を利用でき、いつでも切り替えることができます。 新しいエクスペリエンスを使用することをお勧めします。 詳しくは、シナリオエディターの記事「[新しいエクスペリエンスと従来のエクスペリエンス &#x200B;](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-editor.md#new-and-classic-experiences)」を参照してください。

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

## シナリオ設定を開く

* [新しいエクスペリエンスでシナリオ設定を開く（推奨）](#open-the-scenario-settings-in-the-new-experience-recommended)
* [クラシックなエクスペリエンスでシナリオ設定を開く](#open-the-scenario-settings-in-the-classic-experience)

### 新しいエクスペリエンスでシナリオ設定を開く（推奨）

1. 左側のパネルで「**シナリオ**」をクリックします。
1. 必要なシナリオを見つけて、名前をクリックします。
1. シナリオの任意の場所をクリックして、シナリオエディターに入ります。
1. コントロール領域の&#x200B;**シナリオ設定** アイコン ![&#x200B; シナリオ設定アイコン &#x200B;](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/assets/scenario-settings-icon-new.png)をクリックします。

   最初にコントロール領域の3点アイコンをクリックして表示する必要がある場合があります。

   表示される[!UICONTROL シナリオ設定]パネルで、シナリオの様々な詳細設定ができます。
1. 必要に応じて、シナリオ設定を有効または無効にします。 以下の[&#x200B; シナリオ設定オプション &#x200B;](#scenario-settings-options)を参照してください。

### クラシックなエクスペリエンスでシナリオ設定を開く

1. 左側のパネルで「**シナリオ**」をクリックします。
1. 必要なシナリオを見つけて、名前をクリックします。
1. シナリオの任意の場所をクリックして、シナリオエディターに入ります。
1. ページの左下隅付近にある歯車アイコンをクリックします。

   ![&#x200B; シナリオ設定](assets/scenario-settings-350x221.png)

   表示される[!UICONTROL シナリオ設定]パネルで、シナリオの様々な詳細設定ができます。
1. 必要に応じて、シナリオ設定を有効または無効にします。 以下の[&#x200B; シナリオ設定オプション &#x200B;](#scenario-settings-options)を参照してください。

## シナリオ設定オプション

### 説明

ここでは、シナリオの説明を入力できます。この説明は、シナリオ リストに表示されます。 説明は240文字に制限されています。

「**[!UICONTROL AIで説明する]**」をクリックすると、AIによって、シナリオのモジュールと設定に基づいて、シナリオの説明が自動的に生成されます。

### [!UICONTROL 順番に処理]

このオプションは、すべての実行を順番に実行することを強制し、主にWebhookと不完全な実行に関連しています。

シーケンシャル処理が有効になっている場合、シナリオの並列実行は無効になります。

**インスタント Webhook**: Webhook トリガーが`instant`として設定され、「シーケンシャル処理」が有効になっている場合、すべてのインスタント Webhook ペイロードは、到着した順序でキューに入れられ、処理されます。 これは、外部システムからのイベントを正確な順序で処理する場合に便利です。

>[!NOTE]
>
>各ペイロードが処理されるたびに、次のペイロードが開始される前に自動処理の遅延が発生します。

シーケンシャル処理では、シナリオは一度に1人のワーカーに制限され、遅くなる可能性があります。 詳しくは、「シナリオの高速化」の記事の「[&#x200B; シーケンシャル処理](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-processing)」を参照してください。

**不完全な実行**:「不完全な実行」も有効になっている場合、シナリオの実行中にエラーが発生した場合、シナリオは一時停止されます。 その後、次のいずれかが発生します。

* シーケンシャル処理オプションが&#x200B;**enabled**&#x200B;の場合、Workfront Fusionは、すべての不完全な実行が解決されるまで、既存のシーケンスの処理を停止します。
* シーケンシャル処理オプションが&#x200B;**disabled**&#x200B;の場合、シナリオはスケジュールに従って実行され続け、不完全な実行を再実行する試みが繰り返されます。

  不完全な実行について詳しくは、[不完全な実行の表示と解決](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md)を参照してください。

  >[!NOTE]
  >
  >順番に処理を行うと、シナリオの実行に遅延が生じる場合があります。 インスタントシナリオがトリガーされた時、またはスケジュールされたシナリオが実行される時に、キューにまだ未完了の実行がある場合、そのシナリオは、キュー内の前の実行が全て完了してから実行されます。
  >
  >シナリオのユースケースで順番に処理することが必要ない場合は、順番処理のオプションを無効にすることをお勧めします。

  スケジュール設定について詳しくは、[&#x200B; シナリオのスケジュール &#x200B;](/help/workfront-fusion/create-scenarios/config-scenarios-settings/schedule-a-scenario.md)を参照してください。

### データは機密情報

シナリオを実行すると、シナリオ内のモジュールでどのデータが処理されたかに関する情報をデフォルトで表示できます。 この情報を保存しない場合は、「[!UICONTROL データは機密情報]」オプションを有効にします。

>[!IMPORTANT]
>
>このオプションを有効にすると、シナリオの実行中に発生する可能性のあるエラーを解決するのが困難になる場合があります。

### [!UICONTROL 不完全な実行の保存を許可]

このオプションは、シナリオの実行中にエラーが発生した場合にAdobe Workfront Fusionがどのように処理されるかを指定します。 このオプションを有効にすると、シナリオは一時停止され、不完全な実行フォルダーに移動します。 これにより、問題を修正し、シナリオが停止した場所から続行できます。 このオプションを無効にした場合、シナリオの実行が停止し、ロールバックフェーズが開始します。

不完全な実行について詳しくは、[不完全な実行の表示と解決](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md)を参照してください。

### データ損失を有効にする

このオプションは、Workfront Fusionが不完全な実行のキューにバンドルを保存できない場合（空き容量が不足しているなど）に、データ損失を有効にする場合に関係します。 このオプションを有効にすると、シナリオの実行全体で中断が発生しないように、データが失われます。 これは、最も優先度が高いものが継続して実行され、入力時の誤りのあるデータがそれほど重要でないシナリオで役立ちます。

その他、シナリオを実行する際に、モジュールで許容される最大サイズを超えるファイルが見つかることがあります。 この場合、Workfront Fusionは、[!UICONTROL &#x200B; データ損失を有効にする] オプションの設定に従って進行し、警告メッセージが表示されます。

不完全な実行について詳しくは、[不完全な実行の表示と解決](/help/workfront-fusion/manage-scenarios/view-and-resolve-incomplete-executions.md)を参照してください。

最大ファイルサイズについて詳しくは、[Fusionのパフォーマンスガードレール &#x200B;](/help/workfront-fusion/references/scenarios/fusion-performance-guardrails.md#files)を参照してください。

警告について詳しくは、[&#x200B; エラーの種類](/help/workfront-fusion/references/errors/error-processing.md)を参照してください。

### [!UICONTROL 自動コミット]

[!UICONTROL 自動コミット &#x200B;]設定は、トランザクションに適用され、シナリオの処理方法を定義します。 この設定は、新しいシナリオではデフォルトでオンになっています。

* **オン：**&#x200B;各モジュールのコミット フェーズは、そのモジュールの操作フェーズが完了した直後に開始されます。 データはすぐにコミットされ、エラーが発生した場合は復元できません。
* **オフ：** シナリオ内のすべてのモジュールの操作フェーズが完了するまで、コミットは発生しません。

すべてのモジュールがトランザクション性をサポートしているわけではありません。 トランザクションは、「ACID」タグが付いたモジュールでのみサポートされます。

すべてのモジュールを成功させる必要がある場合は、変更をコミットする前に[!UICONTROL 自動コミット &#x200B;]をオフにします。 例えば、後のモジュールで失敗した場合、前のモジュールで行った変更をロールバックする必要がある場合は、これをオフにします。

コミット設定が失敗した実行に与える影響について詳しくは、[[!UICONTROL トリガーのコミット &#x200B;]](#commit-trigger-last)および[[!UICONTROL 不完全な実行の保存を許可]](#allow-storing-of-incomplete-executions)を参照してください。

### [!UICONTROL 前回]のトリガーをコミット

[!UICONTROL &#x200B; コミットトリガーの最後の]設定は、トリガーモジュールがコミットするタイミングを制御します。 この設定は、新しいシナリオではデフォルトでオンになっています。

* **オン：** トリガーは、残りのシナリオの実行が成功した後にのみコミットします。 モジュールが失敗した場合、トリガーはコミットしないので、失敗した項目は次の実行時に再度取得されます。
* **オフ：** トリガーは実行前にコミットします。 実行後に失敗した項目は、予告なくスキップされる可能性があります。

オフにする特定の理由がない限り、[!UICONTROL トリガーを最後に]確定しておきます。 例えば、失敗した項目を再処理すると副作用が重複する場合は、これをオフにします。

### サイクルの最大数

>[!NOTE]
>
>このオプションを表示するには、**詳細設定を表示** チェックボックスを有効にする必要があります。


サードパーティのサービスへの接続が中断されるのを防ぎ、1 回のシナリオ実行内にすべてのレコードが確実に処理されるようにする場合は、より多くのサイクルを設定すると便利です。

* ポーリングトリガーで始まるシナリオの場合、この設定で、シナリオの実行中に許可されるサイクルの最大数を定義します。

  ポーリングトリガーについて詳しくは、「モジュールの概要」の「[&#x200B; ポーリングトリガー](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#polling-triggers)」を参照してください。

* シナリオがインスタントトリガーで開始する場合、設定は無視され、1 回のシナリオの実行中にすべての保留中のイベントが処理されます（1 サイクルにつき 1 つのイベント）。

  インスタントトリガーについて詳しくは、「モジュールの概要」の「[&#x200B; インスタントトリガー](/help/workfront-fusion/get-started-with-fusion/understand-fusion/module-overview.md#instant-triggers)」を参照してください。

* シナリオが（インスタントまたはポーリング）トリガーで始まらない場合は、指定された最大サイクル数が常に実行されます。

>[!BEGINSHADEBOX]

**例：** Workfront > [!UICONTROL &#x200B; レコード &#x200B;]が新しい問題を監視し、Workfront >[!UICONTROL Convert object]が新しいリクエストをプロジェクトに変換し、適切なテンプレートを割り当てます。

![&#x200B; シナリオ設定](assets/new-scenario-settings-ex-1.png)

[!UICONTROL より多くのサイクル]設定は、シナリオの実行をスケジュールする場合にのみ適用されます。 「[!UICONTROL 1 回実行]」ボタンを使用する場合、サイクル設定を考慮します。

#### サイクルの最大数は 1 に設定されています（デフォルト）

![最大サイクル数](assets/new-max-number-cycles.png)

Workfront/監視レコードモジュールの最大サイクル数は`10`に設定されています。
100件のリクエストがWorkfrontに送信され、「最大サイクル数」フィールドが10に設定されている場合、1回のシナリオ実行後に90個のファイルが未処理のままになります。 次の 10 個のファイルは、スケジュールされた次のシナリオの実行で処理されます。

#### サイクルの最大数を 10 に設定

Workfront/監視レコードモジュールの最大サイクル数は`10`に設定されています。

100個のファイルがDropbox フォルダーに追加され、最大サイクル数オプションが10に設定されている場合、すべてのファイルが処理されるまで、最初のサイクルで10個のファイル、2番目のサイクルで次の10個のファイル、3番目のサイクルで次の10個のファイルなどが処理されます。

すべてのファイルは、1 回のシナリオ実行の間に処理されます。

シナリオの詳細ページの「履歴」領域に、既に実行されているサイクルが表示されます。

このページについて詳しくは、[&#x200B; シナリオの詳細](/help/workfront-fusion/get-started-with-fusion/navigate-fusion/scenario-details.md)を参照してください。

>[!ENDSHADEBOX]

シナリオの実行速度を制御するシーケンシャル処理で最大サイクル数を使用する方法については、「シナリオの高速化」の記事「[&#x200B; シーケンシャルバッチ &#x200B;](/help/workfront-fusion/create-scenarios/plan-a-scenario/speed-up-scenarios.md#sequential-batching)」を参照してください。

### 連続エラー数

シナリオの実行が非アクティブ化されるまでの連続した実行試行の最大数を定義します（`DataError`、`DuplicateDataError`、`ModuleTimeoutError`、および`ConnectionError`を除く）。

エラーについて詳しくは、[&#x200B; エラーの種類](/help/workfront-fusion/references/errors/error-processing.md)を参照してください。

>[!NOTE]
>
>シナリオがインスタントトリガーで始まる場合、設定が無視され、最初のエラーが発生するとシナリオは直ちに非アクティブ化されます。

### 警告時に通知/ エラー時に通知/ シナリオが無効な場合に通知

通知タイプのシナリオレベルの上書きを設定するには、通知タイプの横にあるチェックボックスをオンまたはオフにします。

シナリオレベルの上書きなどの通知設定について詳しくは、[通知オプションの設定](/help/workfront-fusion/set-up-and-manage-workfront-fusion/set-up-and-manage-orgs-and-teams/set-up-orgs-teams-and-users/set-team-notification-options.md)を参照してください。

### 一時的なデバッグログ

>[!NOTE]
>
>* 一時的なデバッグログは、新しいシナリオデザイナーでのみ使用でき、組織で機能が有効になっている場合にのみ使用できます。
>* 設定を変更するには、シナリオを編集するための権限が必要です。

リクエストとレスポンスの詳細は、スケジュールまたはトリガーされた実行ごとに保持されるわけではありません。これは、大量のストレージを必要とするためです。 1回実行すると、常に維持されます。

シナリオの通常の実行のリクエストと応答の詳細を収集するには、収集する期間を選択します。

* 次の1時間
* 次の1日間
* 次の実行のために
* 次の10 ラン

変更はすぐに適用されます。 シナリオを保存する必要はありません。

一時的なデバッグログがオンになっている間、設定は、いつまでオンのままか、または残っている実行数を示します。 その前にリクエストと応答の詳細の収集を停止するには、**オフ**&#x200B;をクリックします。

デバッグログは、実行時間または実行数が使い切られると、自動的にオフになります。 新しいデータが見つからないスケジュールされた実行を含め、すべての実行がカウントされます。

>[!NOTE]
>
>一時的なデバッグログは、新しいエクスペリエンスでのみ使用でき、組織で機能が有効になっている場合にのみ使用できます。 この設定を変更するには、シナリオを編集する権限が必要です。

<!-- BECKY CHECK ME: section added from the 10/23/26 release notes. Confirm the exact option labels, where the setting sits in the panel (I placed it before Worker pool), and the access requirement wording. Add a screenshot. -->

### ワーカープール

>[!NOTE]
>
>この設定は、次の2つの条件が満たされている場合にのみ表示されます。
>
>* 組織の管理者または所有者です
>* 組織に関連付けられているワーカープールが複数あります

この設定では、組織に関連付けられている特定のワーカープールにシナリオを割り当て、優先度の高いシナリオにリソースを割り当てることができます。

<!--

>[!NOTE]
>
>Organizations can request provisioning of one additional worker pool (for a total of 2).

-->
