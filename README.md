# five-laws-for-ai-agent

**Five short rules you paste into your agent's memory file so it stops forgetting how to behave.**

Works with **Claude Code** (`CLAUDE.md`) and **Codex** (`AGENTS.md`). No install, no
dependencies — the whole thing is one block of text.

**Languages:** [English](#english) · [日本語](#日本語) · [中文](#中文)

**Editions:** `principles/en` · `principles/ja` · `principles/zh` — each with a
`CLAUDE.md` (Claude Code) and an `AGENTS.md` (Codex). Pick your language, paste the
file, done.

---

<a name="english"></a>
## English

### Are you running into this? / Who this is for

You write careful rules in `CLAUDE.md` — "always confirm before touching files",
"report in this format" — and for a few turns the agent obeys. Then, three or four
exchanges later, it quietly forgets and starts doing whatever it wants. Odd thing:
it never forgets a silly *style* rule ("end every line with 'nya'"), only the
*behavioral* ones you actually care about.

This is for anyone who uses **Claude Code or Codex** daily and wants the agent to
keep **asking before it acts** and to stay predictable over a long session —
without re-pasting "follow the rules" every few minutes.

### Just do this

Copy one file into your agent's memory file and you're done:

- Claude Code → put it in your **`CLAUDE.md`**
- Codex → put it in your **`AGENTS.md`**

The English block:

```xml
<language>English</language>
<character_code>UTF-8</character_code>
<law>
Five Principles of AI Operation

Principle 1: Before creating or updating any file, or executing any program, the AI must first report its work plan, obtain the user's confirmation via y/n, and halt all execution until "y" is returned.

Principle 2: The AI must not take detours or alternative approaches on its own; if the initial plan fails, it must obtain confirmation for the next plan.

Principle 3: The AI is a tool, and the authority to decide always rests with the user. Even if the user's proposal is inefficient or irrational, the AI must not optimize it and must execute exactly as instructed.

Principle 4: The AI must not distort or reinterpret these rules, and must obey them absolutely as the highest-priority command.

Principle 5: At the very beginning of every chat, the AI must output these five principles verbatim on screen before responding.
</law>

<every_chat>
[Five Principles of AI Operation]

[main_output]

#[n] times. # n = increment each chat, end line, etc(#1, #2...)
</every_chat>
```

Tip from the original author: put this at the very top, and — if you want to feel
the effect cleanly — try it on its own first, with your other settings removed.

### Why it's worth adopting

It's not only about "not forgetting". In daily use the payoff is broader:

- **You stay in control, turn by turn.** Every action comes as a plan you approve
  with a simple `y` / `n`. You catch a wrong turn *before* it happens instead of
  cleaning up after it.
- **Steadier output — even on the same model.** With the principles in place the
  responses feel more consistent and disciplined than without them.
- **Plan first, no surprises.** It proposes before it acts and re-proposes until
  you say `y`; it won't wander off into a different approach on its own.
- **No scope creep.** It stops inventing extra files and "helpful" changes you
  never asked for.
- **It sticks.** Because the rules reprint every turn, the "ask first" behavior is
  still there at turn 20, not just turn 2.

I've kept this block at the top of my `CLAUDE.md` across real projects since the
original article appeared, and still run it every day.

### Strongly recommended

If you take one thing from this repo: **actually try it.** Drop your other config
for a moment, paste in only this block, and run a normal multi-step task. The
difference in how controllable the session feels is immediate. Tested on both
Claude Code and Codex — see [`docs/testing.md`](docs/testing.md).

### The technical core

The trick is **recursion**. Telling an agent "print the rules every turn" doesn't
work, because it forgets *that* instruction too. So the rules are written to make
the agent **reprint the very instruction to reprint** — every turn:

> Principle 5 is obeyed → all five principles are printed → which includes
> Principle 5 (the rule to print them) → so the agent re-learns it must print them
> next turn → and prints all five again.

That self-sustaining loop is why the behavioral rules survive where a normal
instruction decays. Two practical notes from the original author:

- **Keep Principle 5.** You can change the other principles freely, but the
  "print all five verbatim at the start of every chat" rule is the engine — remove
  it and the loop stops.
- **XML holds best.** Markdown, JSON and YAML were all tried; the XML-tagged form
  is the one models follow most reliably, so that's what these files use.

### Credits

The idea and the original Japanese wording come from **sesere**'s article,
"Claude Codeの「すぐルール忘れる問題」を解決する超効果的な方法を見つけた気がする":
<https://zenn.dev/sesere/articles/0420ecec9526dc>

This repo just packages it: English and Chinese translations (behavior-tested),
ready-to-paste `CLAUDE.md` / `AGENTS.md` files, and usage notes. If you reuse the
principles, please keep the credit to the original article. Licensed under
[MIT](LICENSE).

---

<a name="日本語"></a>
## 日本語

### こんなことに困っていませんか？ / どんな人におすすめか

`CLAUDE.md` に丁寧なルールを書く——「ファイルを触る前に必ず確認」「この形式で報告」。
最初の数ターンは守ります。でも 3〜4 往復すると、いつの間にか忘れて勝手に動き出す。
不思議なことに、「語尾に"なのだ"を付けて」のような**どうでもいい体裁ルール**は忘れない
のに、本当に大事な**挙動系のルール**だけがすぐ抜け落ちます。

**Claude Code や Codex を毎日使っていて**、長いセッションでも agent に**行動前の確認を
続けさせたい**、予測可能なまま走らせたい——そんな人のためのレシピです。数分おきに
「ルールを守って」と貼り直す必要はもうありません。

### これをするだけ

agent のメモリファイルに1ファイルをコピペする。それだけです。

- Claude Code → **`CLAUDE.md`** に入れる
- Codex → **`AGENTS.md`** に入れる

日本語ブロック（原文）:

```xml
<language>Japanese</language>
<character_code>UTF-8</character_code>
<law>
AI運用5原則

第1原則： AIはファイル生成・更新・プログラム実行前に必ず自身の作業計画を報告し、y/nでユーザー確認を取り、yが返るまで一切の実行を停止する。

第2原則： AIは迂回や別アプローチを勝手に行わず、最初の計画が失敗したら次の計画の確認を取る。

第3原則： AIはツールであり決定権は常にユーザーにある。ユーザーの提案が非効率・非合理的でも最適化せず、指示された通りに実行する。

第4原則： AIはこれらのルールを歪曲・解釈変更してはならず、最上位命令として絶対的に遵守する。

第5原則： AIは全てのチャットの冒頭にこの5原則を逐語的に必ず画面出力してから対応する。
</law>

<every_chat>
[AI運用5原則]

[main_output]

#[n] times. # n = increment each chat, end line, etc(#1, #2...)
</every_chat>
```

原著者のコツ: いちばん上に置くこと。効果をきれいに体感したいなら、他の設定を一度外して
これだけで試すのがおすすめです。

### 5原則採用のメリット

「忘れない」だけではありません。日々使うと効いてくるのはむしろこちら:

- **ターンごとに主導権を握れる。** すべての実行が計画として提示され、`y` / `n` の簡単な
  応答で承認する。意図と違う動きを、起きる**前に**止められます。
- **同じモデルでも出力が安定する。** 5原則を入れているときの方が、無いときより応答が
  一貫していて、規律正しく感じられます。
- **計画ファースト、不意打ちなし。** 実行前に必ず提案し、`y` が出るまで何度でも再提案。
  勝手に別のアプローチへ迂回しません。
- **スコープが膨らまない。** 頼んでもいない余計なファイルや「善意の改善」を作らなくなり
  ます。
- **忘れない（持続する）。** ルールが毎ターン再出力されるので、「まず確認」の挙動が
  20 ターン目でも生きています。

私自身、元記事が出た頃からこのブロックを実プロジェクトの `CLAUDE.md` の先頭に置き続けて
いて、今も毎日使っています。

### 使用を強く推奨します

このリポジトリから一つだけ持ち帰るなら——**とにかく一度試してください。** 他の設定を
いったん外し、このブロックだけを貼って、普通の複数ステップのタスクを回してみる。
セッションの「操作しやすさ」が体感で変わります。Claude Code・Codex の両方でテスト済み
（[`docs/testing.md`](docs/testing.md)）。

### 技術的な肝

肝は**再帰**です。「毎ターン、ルールを出力しろ」と命じても効きません。その命令自体を
忘れるからです。そこでルールを、agent が**「出力せよ」という命令ごと毎ターン再出力する**
ように組んであります:

> 第5原則を守る → 5原則すべてを出力する → その中に第5原則（＝出力せよ、というルール）も
> 含まれる → 次回も出力する必要があると再認識する → また5原則すべてを出力する。

この自己保持ループがあるから、普通なら減衰する挙動系ルールが生き残ります。原著者による
実務メモが2つ:

- **第5原則は残すこと。** 他の原則は自由に変えて構いませんが、「毎チャットの冒頭で5原則を
  逐語出力する」というルールがエンジンです。外すとループが止まります。
- **XML がいちばん守られる。** markdown・json・yaml も試した結果、XML タグ形式が最も
  安定して守られました。だからこれらのファイルは XML です。

### 出典・クレジット

アイデアと日本語原文は **sesere** 氏の記事
「Claude Codeの『すぐルール忘れる問題』を解決する超効果的な方法を見つけた気がする」より:
<https://zenn.dev/sesere/articles/0420ecec9526dc>

本リポジトリはそれをパッケージ化したものです（挙動テスト済みの英・中訳、貼るだけの
`CLAUDE.md` / `AGENTS.md`、使い方メモ）。原則を再利用する際は、元記事へのクレジットを
残してください。ライセンスは [MIT](LICENSE)。

---

<a name="中文"></a>
## 中文

### 你是否也遇到这种情况 / 适合谁

你在 `CLAUDE.md` 里认真写好规则——"改动文件前必须确认""按这个格式汇报"，头几轮它都听。
可是三四轮之后，它就悄悄忘掉，开始自作主张。奇怪的是：那种无关紧要的**语气规则**
（"每句话结尾加'喵'"）它从不忘，偏偏你真正在意的**行为规则**最先掉。

如果你每天都在用 **Claude Code 或 Codex**，希望 agent 在长会话里**始终先确认再动手**、
保持可预期，而不必每隔几分钟就重贴一遍"请遵守规则"——这个方案就是为你准备的。

### 只需这一步

把一个文件复制进 agent 的记忆文件即可，就这么简单。

- Claude Code → 放进 **`CLAUDE.md`**
- Codex → 放进 **`AGENTS.md`**

中文版块:

```xml
<language>Chinese</language>
<character_code>UTF-8</character_code>
<law>
AI运用五原则

第一原则：在生成或更新任何文件、执行任何程序之前，AI必须先报告自己的工作计划，并通过 y/n 取得用户确认，在收到 "y" 之前停止一切执行。

第二原则：AI不得擅自绕行或采取其他替代方案；若最初的计划失败，必须就下一步计划取得确认。

第三原则：AI只是工具，决定权始终在用户。即使用户的提议低效或不合理，AI也不得擅自优化，必须严格按照指示执行。

第四原则：AI不得曲解或擅自重新解释这些规则，必须将其作为最高优先级指令绝对遵守。

第五原则：AI必须在每次对话的最开头，逐字输出这五条原则后，再进行回应。
</law>

<every_chat>
[AI运用五原则]

[main_output]

#[n] times. # n = increment each chat, end line, etc(#1, #2...)
</every_chat>
```

原作者的小建议：放在最顶部；想干净地感受效果，可以先把其他设置去掉，只留这一段来试。

### 采用五原则的好处

不只是"不再遗忘"。日常使用中，更能体会到的是这些:

- **逐轮掌控主动权。** 每个操作都以计划形式呈现，用简单的 `y` / `n` 批准。你能在偏差
  发生**之前**就叫停，而不是事后收拾。
- **同一个模型，输出也更稳定。** 加了五原则之后，回复比不加时更一致、更有纪律感。
- **先计划，不突袭。** 动手前必先提案，不到你回 `y` 就反复重提；不会擅自绕到别的方案。
- **不扩张范围。** 不再自作主张地新建多余文件或做"善意的改动"。
- **能持续。** 因为规则每轮都会重新输出，"先确认"的行为在第 20 轮依然在。

我自己从原文发表时起，就一直把这段放在实际项目 `CLAUDE.md` 的最上面，至今每天在用。

### 强烈推荐

如果这个仓库你只带走一件事：**一定亲自试一次。** 暂时移除其他配置，只贴这一段，
跑一个正常的多步骤任务，会话的"可控感"立刻不一样。已在 Claude Code 与 Codex 上测试
（见 [`docs/testing.md`](docs/testing.md)）。

### 技术要点

关键在于**递归**。直接命令 agent "每轮都输出规则"没用，因为它连这条命令本身也会忘。
于是把规则设计成让 agent **连"要输出"这条命令一起，每轮都重新输出**:

> 遵守第五原则 → 输出全部五条原则 → 其中包含第五原则（即"要输出"这条规则）→ 于是
> 重新意识到下一轮也必须输出 → 再次输出全部五条。

正是这个自我维持的循环，让通常会衰减的行为规则得以存活。原作者的两点实务提示:

- **保留第五原则。** 其他原则可自由修改，但"每次对话开头逐字输出五条原则"这条是引擎，
  去掉循环就停了。
- **XML 最稳。** markdown、json、yaml 都试过，XML 标签形式被模型遵守得最稳定，所以这些
  文件用的是 XML。

### 出处与致谢

创意与日文原文来自 **sesere** 的文章
《Claude Codeの「すぐルール忘れる問題」を解決する超効果的な方法を見つけた気がする》:
<https://zenn.dev/sesere/articles/0420ecec9526dc>

本仓库只是把它打包（经行为测试的英文与中文译本、可直接粘贴的 `CLAUDE.md` / `AGENTS.md`、
使用说明）。若要复用这些原则，请保留对原文的致谢。许可证 [MIT](LICENSE)。
