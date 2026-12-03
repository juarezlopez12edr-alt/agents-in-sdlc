---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、ユーザー体験の改善と機能追加を目的とする 3 つの異なるタスクを Copilot cloud agent に依頼しました。Cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。この mission control では、オープンなプルリクエスト (PR) があるエージェントのタスクをすべて確認できます。エージェントの操作を調べたり、進行中のセッションに追加のガイダンスを送ったりできます。

このレッスンでは、次の作業を行います。

- エージェントページで cloud agent のタスクを監視する。
- 進行中のセッションに追加の機能を依頼する。

## シナリオ

チームは高コントラストモードの作成をエージェントに割り当てた後、ライトモードも追加するとよいと考えました。サイトのスタイルと切り替え機能を更新しているため、同じ作業に含めるのが自然です。高コントラストに加えてライトモードも追加するよう、エージェントの作業を案内します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。Copilot に割り当てた次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトに高コントラストモードを追加する。
3. 実行中のタスクを選び、Copilot が行った作業を確認します。次のような操作が表示されることがあります。
   - リポジトリからコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するためにさまざまな作業を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や選んだ方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR や変更されたファイルを確認でき、追加の監視に役立ちます。

## Cloud agent に追加の指示を出す

実行中のタスクを確認したので、高コントラストモードの作業中にライトモードへの切り替えも追加するよう Copilot に依頼します。

1. 高コントラストモードを追加するセッションを選びます。正確なタイトルは Copilot が付けた名前や作業状態によって異なります。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Copilot が作業中のセッションを案内するダイアログが表示されたエージェントページ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを受け取った時点で作業中の手順を終えた後、追加の依頼をワークフローに組み込みます。

前と同じように完了まで数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中と完了済みのタスクを追跡し、作業をレビューし、進行中のタスクの範囲やガイダンスを調整できます。

この演習では、次の作業を行いました。

- Mission control とエージェントページを使って cloud agent のタスクを監視した。
- 進行中のセッションに追加機能を依頼した。

Copilot がアクセシビリティ機能を完成させたら、次は Copilot が作成したプルリクエストを[反復して改善し][next-lesson]ます。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
