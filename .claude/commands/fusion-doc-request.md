---
name: fusion-doc-request
description: からのFusion ドキュメントリクエストの処理 #fusion-documentation Slack template - update the relevant Fusion docs article(s) in this repo, then create a matching task in the Product Documentation Workfront project with the feature description and a formatted release note filled in on the custom form. Use when the user shares a Slack documentation-request thread/message for a Fusion feature, or says something like "please update and create a task" for one.
source-git-commit: fbb9fcd2a18859005b6fa6740f28da95647e2dc8
workflow-type: tm+mt
source-wordcount: '1992'
ht-degree: 0%
---

# Fusion Documentation リクエスト

これはコマンド （`.claude/commands/fusion-doc-request.md`）です。スキルではありません。 ユーザーがそのファイルを指すときは、このファイルを読んで直接操作します。

`#fusion-documentation` Slack チャネルに投稿された定期的な「新しい{person} ドキュメント リクエスト」パターンを処理します。リクエストを読み、ドキュメントを更新し、この種類のすべての以前のリクエストに使用するのと同じWorkfront カスタムフォームでトラッキングタスクを作成します。

これは、`fusion-release-notes` スキルとは異なるワークフローです。 このスキルは、参照記事を更新し、Workfront タスクを作成します。リクエストに「お知らせが必要：はい」と記載されている場合でも、このリポジトリで週次Fusion リリースノートのページを作成または更新しません。 ユーザーが毎週のリリースノートを個別に求める場合にのみ`fusion-release-notes`を使用してください。

## 手順1：リクエストの詳細を取得する

Slack リンクが指定されている場合は、URLから`channel_id`と`message_ts`を解析し、接続されているSlack MCP ツールに応じてスレッド（`slack_get_thread_replies`または`slack_read_thread`）を取得します。どちらか一方が失敗した場合は、両方を試してください）。 スレッドのパーマリンク/URLを維持する – ステップ 4で必要です。

この環境のSlack接続は不安定です（期限切れのトークン、セッションの途中で切断）。 フェッチが失敗した場合：
- 1回再試行してください。
- それでも失敗する場合は、フェッチが失敗したことをユーザーに明確に伝え、リクエストコンテンツを直接貼り付けるように依頼します。 内容を推測しないでください、そして言わずに黙ってあきらめないでください。

リクエストテンプレートには、次のフィールドがあります。各フィールドを抽出します。

* **機能タイトル**
* **説明**
* **ドキュメントに追加するポイント** *（特定のセクションや詳細が必要な場合があります。これらは必須として扱い、任意ではない場合は任意として扱います）*
* **リリース予定日**
* **お知らせが必要です** *（はい/いいえ – 情報提供のみ。上記のメモを参照してください。 このフィールドではアクションを実行しないでください。）*

リクエストが完全な仕様を持つConfluence Wiki ページにリンクしている場合は、ドキュメントを書く前にリクエストを取得します（`get_wiki_content`）。 技術的な詳細（正確なフィールド名、手順、UI ラベル）については、Slackの概要だけを参照しないでください。リンクされている場合は、Wiki仕様から取得します。

リクエストで、その機能が他の既存の機能と同じように機能するか、同様に文書化する必要があると言われた場合（例えば、「Azure DevOpsとSharePointのApplication API接続と同じ」）、ブランチ上のそれらの関連記事を読み、それらの新しいドキュメントをモデル化します。 この場合はWikiに移動しないでください。Wiki コネクタが利用できない可能性があります（401）。

代わりに、リクエストが権限のある仕様ではなく、Confluence以外のセカンダリソース（Experience League コミュニティ投稿、サポート記事、AI生成の概要など）にリンクされている場合は、Slack テキストに欠けている技術的な詳細を入力するために使用できますが、Slack リクエスト自体よりも信頼性が低いと扱うことができます。 Slackのテキスト（同じボタンやフィールドに異なる名前、Slackにはまったく記載されていない詳細）と競合したり追加したりする場合は、静かに1つを選択しないでください。Slack リクエストの文言をプライマリソースとして使用してドキュメントを書き込み、手順3のガイダンスに従ってHTML コメント（例：`<!-- BECKY CHECK ME: Slack calls this "Activate," but the linked community post calls it "Reactivate" - confirm against the live UI. -->`）で不一致をフラグ付けします。

## 手順2：リクエスト用のブランチの作成

ファイルにアクセスする前に、このリクエスト用に新しいGit ブランチを作成してチェックアウトします。 現在のデフォルトブランチ （`main`）から分岐します。チェックアウトされるブランチは分岐しません。

ユーザーが既にブランチを作成して名前を付けている場合は、新しいブランチを作成する代わりにブランチを使用し、手順4のタスクの`Documentation Branch` フィールドにその名前を記録します。

**機能タイトル**&#x200B;から派生した分岐`becky-{short-kebab-case-description}`に名前を付けます。最初の単語は`becky`で、このリポジトリの既存の分岐規則（例：`becky-webhook-update`、`becky-storage-beta-sos`）と一致する必要があります。 タイトル全体の言葉ではなく、短い単語を使用します。

作業用ツリーがクリーンでない場合（関係のない作業からの未着手の変更）、停止して、分岐せずにユーザーに伝えます。 Windowsでは、行で終わる違いにより、ほぼすべてのファイルが`git status`で変更されたように見えます。 ツリーがクリーンでないと判断する前に、`git diff --ignore-cr-at-eol --stat`で実際の変更を確認し、行末のノイズを無関係な作業として扱わないでください。

このスキルは、プルリクエストをコミット、プッシュ、または開くことはありません。 ユーザーは変更を確認し、それらをすべて自分で行います。

## 手順3：ドキュメントの更新

このリポジトリ内の関連する既存の記事を検索します（関連するモジュール名、UI ラベル、または設定名のgrep - ファイルを推測しないでください）。 記事の既存の構造、見出しレベル、および家のスタイルに従って、変更を反映するように更新します。

* Slack リクエストまたはリンクされたWiki仕様にない技術的な詳細（正確なフィールド名、権限範囲、設定ステップ）を作成しないでください。 何かが未確認の場合は、インラインでHTML コメント （例：`<!-- BECKY CHECK ME: confirm the exact permission scope before publishing -->`）としてフラグを付けます。推測ではなく、見えるコールアウトとしてフラグを立てることはありません。 公開されたページでレンダリングしてはなりません。
* これが真新しい記事ファイル（既存の記事ファイルへの編集だけでなく）を必要とする場合は、このリポジトリの常識に従ってください。frontmatterで`exl-id`/`TQID`を作成せず、作成後にファイルをCRLF/no-BOMに変換します（`Write` ツールはデフォルトでLFに変換します）。
* 新しいページを「目次」に接続すると、1つだけでなく、両方のページがサブインデックスからリンクされ、読者には表示されなくなります。
  - 製品領域のマスターナビゲーションファイル （例：`help/workfront-fusion/TOC.md`） – これは、公開されたナビゲーションツリーを実際に駆動するものです。
  - この種類の記事にもリンクしているコンテンツ内のサブインデックス/ランディングページ（新しいコネクタモジュールページの場合は`apps-and-modules-toc.md`など）。
    両方を明示的にチェックし、新しいエントリが同じリストに配置されていることを確認します。各ファイル内の最も近い兄弟の記事と同じネストレベルで、一方に追加すると他のファイルをカバーすると仮定しないでください。
* ブランチでドキュメントの変更をコミットしないままにします。 タスクの途中で「完了」を求められた場合でも、`git commit`または`git add`を実行しないでください。ユーザーは変更を確認した後にコミットします。
* このリポジトリの既存の記事では、CRLF行の末尾を使用しています。 1つを編集する場合は、CRLFを保持します。 `Edit` ツールでCRLF ファイル内の複数行のテキストを一致させることができないため、スクリプトで変更を行い（例：Python、読み書きバイト、`\n`から`\r\n`への変換）、その後`git diff --ignore-cr-at-eol --stat`で意図した行のみが変更されたことを確認します。
* すべてのテーブル行とフィールドの説明を書き込み、独自に表示します。 読者は記事の残りの部分を読むことができないので、「その資格情報」、「上記」、「前述のように」などの参照を使用しないでください。 「Adobe Developer Console サーバー間の資格情報」のように同じことを繰り返すか、「セクション名[で説明されているように」などのリンクを付けて指します。] (link)
* ユーザーが接続ダイアログなどのUIのスクリーンショットを共有する場合は、それを使用して正確なラベルとフィールドを確認し、開いている`BECKY CHECK ME` フラグを解決します。 それは参考資料だけで、記事には入りません。

## 手順4:Workfront タスクの作成

プロジェクト：**製品ドキュメント タスク – メッセージを必要とする開発問題**&#x200B;について。 変更される場合に備えて、ハードコーディングではなく`insights_find_id_by_name` （エンティティ `project`）でIDを解決します。最後に解決されたIDについては、以下の「既知の値」を参照してください。

タスクフィールド：

| フィールド | 値 |
|---|---|
| `name` | `Becky - {Feature Title}` |
| `projectID` | 上のプロジェクトルックアップから |
| `parentID` | 親タスク ID （`parentID`、システム フィールド - `DE:` プレフィックスなし） – 以下の「既知の値」を参照してください。 これにより、プロジェクトのトップレベルのタスクではなく、新しいタスクがサブタスクになります。 |
| `assignedToID` | `insights_get_current_user`からの現在のユーザー |
| `categoryID` | 製品ドキュメントのカスタムフォーム ID – 以下の「既知の値」を参照してください。 不明な点がある場合は、このプロジェクトの最近の兄弟タスクに対して`task.task_categoryID`をクエリして確認します。 |
| `description` | **complete Slack message text** （リクエストテンプレートのすべてのフィールド、言い換えではありません）の後に、Slackの会話へのリンクが続きます |
| `DE:Release notes` | 書式設定されたリリースノート。以下の形式を参照してください。 |
| `DE:Preview Date Known` | `Yes` （デフォルト） |
| `DE:Preview Date` | 元のSlack メッセージに記載されている日付（リクエストの&#x200B;**リリース予定日**）（デフォルト） |
| `taskConstraint` + `constraintDate` | `taskConstraint`を`MFO`に設定し、`constraintDate`で終了する必要があります。=元のSlack メッセージに引用された日付（リクエストの&#x200B;**リリース予定日**）を指定します。これにより、タスクの予定完了日も一致します。 |
| `DE:Articles to update` | このリクエスト用に作成または更新した記事のリスト（以下を参照） |
| `DE:Documentation Branch` | ドキュメントの変更が行われるgit ブランチの名前（以下を参照） |
| 製品/地域 | `Fusion`を選択します（製品ドキュメント フォームの列挙フィールド。不明な場合は`insights_search_fields`で正確なフィールド名を確認してください） |

`DE:Articles to update` （製品ドキュメント フォームのテキストフィールド）には、手順3で作成または変更したすべての記事ファイル、1行につき1つのリポジトリ相対パス （例：`help/workfront-fusion/manage-scenarios/explain-errors-with-ai.md`）が一覧表示されます。 新しい記事（パスの後に`(new)`を追加）と、編集した目次または索引ファイルを含めます。 ドキュメントの編集は手順3で行われるので、タスクが作成されるまでにリストが把握されるため、同じcreate呼び出しで設定します。 ユーザーがドキュメントを編集せずにタスクの作成を求める場合は、フィールドを空のままにし、ドキュメントを編集した場合は後で更新します。

`DE:Documentation Branch` （製品ドキュメント フォームのテキストフィールド）には、ドキュメント編集が行われているGit ブランチの正確な名前（例：`becky-explain-errors-with-ai`）が格納されます。 編集したリポジトリでユーザー名または現在チェックアウトされているブランチを使用します。名前は作成しないでください。 他のフィールドと同じcreate呼び出しで設定します。 ユーザーがドキュメントを編集せずにタスクを作成するように求められ、ブランチがまだ存在しない場合は、フィールドを空のままにして、後で更新します。

プレビュー日フィールドと予定完了日を、この同じ作成呼び出しの一部として設定します。後で使用したり、質問されるのを待ったりしないでください。 ユーザーが後で別の日付を指定したり、日付がまだ知られていないと言った場合は、それに応じて更新しますが、毎回デフォルトで入力します。

新しいタスクは、デフォルトで、0時間の「可能な限り早く」制約に設定され、その下の`plannedStartDate`/`plannedCompletionDate`はスケジューラーによって派生され、どちらか一方への直接書き込みはサイレントドロップされます（エラーなし、日付は変更されません）。 `taskConstraint: "MFO"`を`constraintDate`に設定することは、Slack メッセージで引用された日付に予定完了日を固定する信頼性の高い方法です。 この書き込みの前に`workfront://knowledge/task/update`を読み取ります。これは、MCP サーバーのルールに従ったスケジュール/日付フィールドです。

`description` フィールドには、4000文字のハード制限があります。 Slackのメッセージテキスト全体が適合しない場合：

1. 代わりに、短い`description`を含むタスクを最初に作成します。機能タイトル、リリース予定日、必要な通知、リクエストの1行の要約、完全なリクエストテキストがタスクの最初のコメントとして投稿されることに注意、およびSlack スレッドリンク。
1. 次に、`comment-stream_create_comment` （`objectCode` `task`, `objectID`を介して、新しく作成されたタスクに関するコメントとして、完全な口語形式のSlack メッセージテキスト（すべてのテンプレートフィールド、言い換えではありません）を投稿します。このツールには、同等の長さの制限はありません。 `content` （プレーンテキスト）と`contentHTML` （単なる`<p>` タグではなく、見出し/リストで構造化）の両方を含めます。

`DE:Release notes` フィールドのリリースノートの文言：「To {benefit}, we&#39;ve {change}」という形式で、ユーザー特典を使用して説明を開始します。 例えば、「人が会社を離脱したときに統合が壊れるのを防ぐために、私たちは…」を追加しました。

`DE:Release notes` フィールドのリリースノート形式。 常に独自の行で`***FUSION***`から始まり、空白行、タイトルを入力します。これにより、メモが一目でFusionに属していることが示されます（core Workfrontとは異なります）。

```markdown
***FUSION***

## {Feature Title}

{Description of what changed and why it matters, in second person. A sentence or two is enough for a simple change - use multiple paragraphs and/or a bulleted list for anything with several parts or steps, the same way a full weekly release note would.}

For more information, see [{Article title}](/help/workfront-fusion/{path-to-article}.md).
```

作成呼び出しの前に、`read_workflow_docs`を`workfront://tools/create-any-object`で呼び出します。この呼び出しは、カスタムフィールドと列挙値（`DE:Preview Date Known`）を設定します。この値は、MCP サーバーのルールに従って必要です。

## 手順5：ユーザーに確認する

わかりやすい報告：

* 作業したブランチ（手順2に従って、プルリクエストとしてコミット、プッシュ、または開いたものはありません）。
* 変更したドキュメントファイルと追加したドキュメント。
* 変更された記事がタスクの`Articles to update` フィールドに一覧表示されていることを確認します。
* タスクの`Documentation Branch` フィールドに入力したブランチ名。
* 変更がブランチ上でコミットされず、ユーザーのレビューを待つこと。
* タスク名とURL。
* プレビュー日フィールドを含め、設定した正確なフィールド値。
* 完全に自信を持っていなかったこと – 例えば、Slackが届かず、ペーストされたテキストのみから作業していたこと、ターゲットのドキュメント記事があいまいだったこと、または技術的な詳細がソース資料になかったため、推測ではなくフラグが立てられたこと。

## 既知の値（以前の実行から）

これらは永続的であると仮定するのではなく、依然として解決することを確認します。

* プロジェクト「製品ドキュメント タスク – メッセージを必要とする開発問題」はID `5e69583f00236b9f767c3e3944100ee4`にマッピングされます
* 親タスク「Becky - Tasks from Fusion-Documentation channel」は、ID `6a9b065100003a7554832780c2015e93` （同じプロジェクト）にマッピングされます。変更が生じた場合は、ハードコーディングではなく`insights_find_id_by_name` （エンティティ `task`）で解決されます
* 製品ドキュメント カスタムフォーム （`categoryID`）は`5d7275b9000514604bd969d418725843`です
* 使用されるカスタムフィールド：`DE:Release notes`、`DE:Preview Date Known`、`DE:Preview Date`、`DE:Articles to update`、`DE:Documentation Branch`
