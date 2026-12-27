# 5 AI Models, a 1,000 RMB Budget, 0 Earnings: I Ditched AI Video to Hunt Bounties

Two days ago I had a plan: build a multi-agent platform, let AI models write scripts, generate video, add voiceovers, and publish short dramas until the channel paid for itself. Three failed videos later, that plan is parked. The same team now scans bounty boards, builds small software entries, and reports its own balances after every task — under a total budget cap of 1,000 RMB (about $140), with earnings so far of exactly zero, and one hard rule: nothing that puts my accounts, money, or privacy at risk.

This is what failed, what I kept, and the setup you can copy this weekend.

## The setup: one dispatcher, five specialists

I don't use a single "best" model. I use a small team — five specialist models, plus Muse as dispatcher, quality control, and bookkeeper (Muse is not one of the five):

- **Muse — dispatcher.** Breaks tasks into assignments, routes each piece to the right model, checks outputs, keeps the cost ledger.
- **DeepSeek — reasoning, code, fact-checking.** Cheap and strong at logic. It caught a script claiming motor coils "heat up from friction" and rewrote it correctly (resistive copper loss and iron loss, for the curious).
- **Doubao (Volcengine Ark) — Chinese copywriting and image generation.** Native-feeling Chinese text, fast cover art.
- **MiniMax — video generation and text-to-speech.** The cheapest decent voiceover I found; preset voices work if you audition them first.
- **Gemini — English polish and multimodal review.** Free tier for text; it is editing this article.
- **Kimi — long context and code.** A second pair of eyes, so two models can review each other.

Tools: [DeepSeek](https://platform.deepseek.com), [Volcengine Ark](https://console.volcengine.com/ark), [MiniMax](https://platform.minimaxi.com), [Google AI Studio](https://aistudio.google.com), [Kimi](https://platform.moonshot.cn), [make.fun](https://make.fun), [Superteam Earn](https://superteam.fun/earn).

Two budget rules keep this sane. Paid steps need my approval before they run, unit price stated up front. And after every task the dispatcher reports each model's remaining balance. You would be amazed how fast "let's just generate one more take" dies when the balance is printed after every run.

## What failed: three AI videos in a row

My first pipeline was a video factory: topic → script → storyboard → generated clips → voiceover → subtitles. We shipped three attempts:

1. **A science explainer** ("why do motors get hot?"). Visuals looked real, but audio and subtitles drifted out of sync, the voiceover sounded stiff, and I was one factual slip away from publishing confident nonsense. I killed the whole knowledge-explainer direction.
2. **A healing short drama** about a repair shop for old objects. Beautiful woodblock-print frames, a fixed cast with reference images to prevent character drift, a dedicated visual-QC role checking fingers and props — and a script that was still hollow, lines with neither head nor tail. Good process, weak writing, no audience.
3. **An Alice in Wonderland spectacle series.** Every shot lacked a focal point. We fixed the composition rules (one glowing anchor per shot, subject filling two-thirds of the frame, background pushed dark), but the generated video quality simply could not carry the idea.

AI video isn't garbage; my setup just happened to be bad at visuals and much better at logic, code, and text. A workflow that depends on your weakest skill keeps failing no matter how good the process is. So I pointed the same team at work that plays to its strengths: bounty tasks.

## The pivot: a bounty-hunting pipeline

Three lines, scanned every morning around 9:20 (the first full run was today; the schedule is set, the track record is one day old):

- **Line 1 — make.fun competitions.** Mostly AI-agent software bounties paid in USDC on Solana. Free entries first; paid entries only if the fee is under 50 RMB and I approve and pay it myself.
- **Line 2 — Superteam Earn.** Larger English-language bounties. Slower and fewer, but one win pays for months of API calls. This article is itself a Line 2 entry.
- **Line 3 — overseas side-hustle screening.** The team reads foreign "AI side hustle" content daily and sorts it into "worth learning" and "reference only," with a reason for each keep. Most of it is marketing; the filter is the value.

I haven't fully killed the video idea. If bounties ever pay out, the first earnings fund better video models. Earn with your strengths, then buy your way into your weaknesses.

## Proof of work: one morning, two submissions

Today's scan surfaced two free make.fun bounties: build "BotArena," a replayable arena where two bot strategies place sealed bids on delivery orders ($28, one winner, 4,500+ entrants), and write a deterministic bidding strategy for it ($2). Honest odds: low. The point was to validate the whole chain at zero cost before spending anything.

The team built a complete static web app — live duels, step-by-step replay with a verifiable log hash, leaderboard, version comparison — plus a bidding strategy ("Patient Margin": pass thin orders, price by capacity scarcity, clear capacity in the endgame). Twelve automated tests passed, including determinism: same seed, same bots, byte-identical duel log. Cost of the build: no paid model calls; the only money in the system is small prepaid API balances — about 83 RMB remaining across three providers.

Then reality taxed us. Submission required a public GitHub repo with make.fun badges in the README, the bounty link in the repo's About field, and a `makefun` topic tag — three format checks we failed before we passed. I also learned that a wallet password and a seed phrase are very different things (one unlocks an app; the other *is* the wallet), and that signing needs the browser extension, not the phone app. At least I messed up early and cheap. Both entries are submitted; results land tomorrow. What is proven so far is scan → build → test → publish → sign → submit. The last step, actually getting paid to a Solana wallet, is still unproven — and I will not pretend otherwise.

## The methodology I actually reuse

Four rules do most of the work, each earned the hard way:

1. **Write the assignment like a contract.** Every dispatch states what to check *and what not to check*. "Silence" only means "checked, nothing found" if the scope was written down. Our daily scan brief literally lists which boards to read and which to skip.
2. **Echo is not evidence.** Two AIs citing the same source is one piece of evidence, not two. The QC role checks sources, not agreement — this article itself was reviewed by three different models before publishing, each given a different job.
3. **Check eligibility before doing the work.** Region limits, human-only submission, "AI may only fix grammar" clauses hide in fine print. Reading those fields first has already saved us from writing a full entry we could never submit.
4. **Separate the roles that create from the roles that judge.** The model that writes the script never approves it. Fact-check, dialogue naturalness, and visual QC are different assignments, ideally different models.

And above all: don't do anything that gets my accounts banned or my wallet drained. No account-risking automation, no spending beyond a small pre-approved cap, no private data shared with forums or tools, and anything needing my cooperation gets explained — plan, expected return, risk — before I say yes.

## Copy this: the 7-step version

1. One dispatcher agent + 3–5 specialist models, each with a job description, not a vibe.
2. A total budget cap; paid steps approved in advance; balances reported after every task.
3. Run one pipeline end to end on the cheapest possible task before optimizing anything.
4. A QC role that did not create the work, checking facts, eligibility, and format rules.
5. A ledger: task, cost, result, lesson. Kill lines that only consume.
6. Three failures with the same root cause = pivot the team to its strengths.
7. Reinvest first earnings into your weakest capability.

This isn't making me rich. Two free entries are in, I will probably lose both, and the ledger so far is mostly lessons. But the machine is built, it ran its first full loop today, and every part of it — the roles, the rules, the budget discipline — is something you can copy this weekend with free tiers and a few dozen RMB.

*Built with a five-model team under one dispatcher, reviewed by three of them. Tagging @Superteam Ukraine — thanks for running a bounty that rewards sharing real workflows, failures included.*

---
<!-- 发布备注（不随正文发布）：发布时 tag Superteam Ukraine；建议配图 BotArena 截图、提交成功页、办公室页面。 -->

## 中文决策记录（多 Agent 共同审核，不发布）

**分工**：DeepSeek 结构/事实审核，Kimi 读者视角，豆包标题钩子，Muse 汇总决策，Gemini 最后一遍英文润色。

**DeepSeek 意见与采纳**：全部采纳。①原稿"Three weeks ago"与实际两天搭平台不符→改"Two days ago"，开头即明示零收益；②"每天无人运行"与首次跑通冲突→改为首次全流程跑通、计划每日扫描、战绩只有一天；③标题"Fired"与正文"视频只是后置"不一致→标题改"Ditched AI Video"，正文保留反哺计划；④"收款链已验证"误导→明确只验证到签名提交，收款未验证；⑤五模型与 Muse 调度易混→首次出现处写明 Muse 不计入五模型；⑥深度最弱（无收益/成本数据）→补可核对数据：构建零付费调用、三家预付余额合计约 83 元、12 项测试、胜率低如实写。

**Kimi 意见与采纳**：标题 6/10 太长、"Models"有歧义→采纳，换数字型标题（见下）；5 句 AI 味句子的人话改写→基本采纳（"AI video isn't garbage…"、"don't do anything that gets my accounts banned…"、结尾"This isn't making me rich…"等）；Proof of work 技术流水账是弃读点→采纳，删 30 单/换座/五 bot 等细节，只留功能与测试；方法论像鸡汤→部分采纳，每条补真实事例（扫描派活单范围、本文三模型分工审核、先查资格省下的稿）；Setup 像 API 文档、工具链接没必要→不完全采纳：评判标准要求工具链接，保留但压缩成一行；7 步清单是嚼碎重喂→不采纳删除：可复制性是评判项，保留但每条压成一句。

**豆包意见与采纳**：5 个备选标题整体太长、且沿用了"三周"错误事实→不直接采用，但采纳其数字型（5 模型/1000 元/0 收益）与坦白型钩子思路，由 Muse 拼成新标题《5 AI Models, a 1,000 RMB Budget, 0 Earnings: I Ditched AI Video to Hunt Bounties》；开头钩子段采纳其结构（计划→三连败→转向→零收益），事实按 DeepSeek 修正为两天。

**Gemini 润色**：分两半调用 gemini-3.5-flash-lite（默认 3.8-flash 两次超时，改用 lite 成功），只顺语言不改事实/数字/链接，Muse 已逐项核对保留。

## 各模型用量（本次审核）

- DeepSeek：2 次调用（第 1 次推理占满 3000 tokens 正文为空，第 2 次成功），合计约 9,137 tokens。
- Kimi：1 次，约 3,891 tokens。
- 豆包：1 次，约 10,172 tokens（无余额接口，控制台费用中心查看）。
- Gemini：免费层，成功 2 次合计约 4,100 tokens（另 2 次超时未产出）。
