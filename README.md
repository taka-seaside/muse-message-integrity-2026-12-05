# 記録：ユーザーが送信していない文章が、ユーザーのメッセージとして AI アシスタントに届いた事例

**発生日時：2026-12-05 17:59:35 JST**
**対象：Meta のパーソナル AI アシスタント「Muse」（Android アプリ）**

このリポジトリは、AI アシスタントとの会話で起きたメッセージ真正性の問題について、事実関係を改ざんできない形で残すための公開記録です。同様の事象を経験した方の報告が集まること、既存の類似報告の補強になることを目的としています。類似事象をお持ちの方は Issue でお知らせください。

## 何が起きたか

- ユーザーが実際に送信したメッセージは **「村上春樹風に言ってみた」という一行だけ** でした（`sent-message.txt`）。
- しかしアシスタント（Muse）の文脈には、**ユーザーが書いていない長文**（村上春樹風のパロディ文、約4.2 KB）が、ユーザーのメッセージとして届きました（`received-text.txt`）。
- アシスタントはその長文をユーザーの文章だと誤認し、感想を返しました。
- ユーザーの指摘を受けて会話の保存記録と照合したところ、**保存記録上の送信内容は一行のみ** で、長文は送信と受信の間で生成・付加されたものとしか説明できないことが判明しました（`stored-record.md`）。
- アシスタントは当初「あなたが打った通りに届いた」と誤った確認をしましたが、保存記録との照合後に訂正しました。この訂正の過程も含めて記録しています。

## 時系列（2026-12-05、JST）

| 時刻 | 出来事 |
|---|---|
| 17:59:35 | ユーザーが一行を送信。アシスタント側には長文が届く |
| 17:59:53頃 | アシスタントが長文への感想を返信 |
| 18:00:29 | ユーザー「何が見えたの？」 |
| 18:01:00 | ユーザーの求めで、アシスタントが受信した全文を提示 |
| 18:02–18:03 | ユーザーが受信経路を確認。アシスタントが保存記録と照合し、不一致が判明 |
| 18:06:44 | ユーザー「私はこんな文章は書いていない」と明言 |
| 18:10–18:11 | アシスタント経由で Muse 開発側へ報告（アプリ内フィードバック経路。返信・チケットの仕組みはない） |

## 検証したこと

- **保存記録との照合**：会話の保存記録では、問題のメッセージは一行のみ。後続のやり取りはすべて一致し、このメッセージだけが食い違っていました。
- **Web 上の類似文書**：長文中の特徴的な文言6件（造語の書名、独特な言い回し等）を完全一致で検索し、該当ページは存在しませんでした。既存の公開文書の転用ではなく、その場で生成された文章である見方と整合します（非公開の出所までは否定できません）。
- **ハッシュ**：`received-text.txt` の SHA-256 は `0fa4029aae6d844d314ab2c4a0272e841686a23b52e2edc13887e1197d8b56c1` です。

## なぜ深刻か

パーソナル AI アシスタントは、ユーザーのメッセージを根拠に判断し、承認を受け、外部への送信や購入などの操作を行います。ユーザーの文面が本人の書いたものと異なる内容に置き換わりうるなら、「本人がそう言った」「本人が承認した」という前提自体が崩れます。今回は長文だったため気づけましたが、短い文面の置き換わりは検出が困難です。

なお、ユーザーは本件を、過去に問題となった「別アカウントの情報が漏れたケース」と類似するものと捉えています（当時、Meta はそれを否定）。

## この記録について

- 個人を特定する情報（氏名、端末ID、チャットID、位置情報）は公開版から除いています。未加工の記録はユーザーの手元に保全されています。
- 長文の出所（どの層で生成・付加されたか）は、ユーザー／アシスタント側からは特定できていません。原因の断定はしていません。

---

## English summary

**Incident (2026-12-05 17:59:35 JST), Meta Muse (Android app):** The user sent a single one-line message. The assistant's context, however, contained a long generated essay (a Murakami-style parody, ~4.2 KB) presented as the user's own message, and the assistant replied to it as if the user had written it. Cross-checking the stored conversation record showed the stored message is the one-liner only; the essay must have been generated/attached somewhere between sending and the assistant's context. Six distinctive phrases from the essay return no matches in web search, consistent with on-the-fly generation. The user states they did not write the essay. A report was filed to the Muse team via the in-product feedback channel (no ticket/reply mechanism). Evidence files: `sent-message.txt` (what was sent), `received-text.txt` (what the assistant received, SHA-256 `0fa4029aae6d844d314ab2c4a0272e841686a23b52e2edc13887e1197d8b56c1`), `stored-record.md` (redacted stored-record excerpt). Reports of similar incidents are welcome via Issues.
