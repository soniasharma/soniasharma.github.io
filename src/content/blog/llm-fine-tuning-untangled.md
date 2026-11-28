---
title: "Fine-Tuning LLMs: What Changes, What Teaches"
description: "Fine-tuning jargon is confusing because it mixes two separate questions: which parts of the model change, and what teaches it. Split them apart and the whole zoo makes sense."
pubDate: 2026-11-12
tags: ["self-improving-ai", "siai-foundations", "level-intermediate", "fine-tuning", "llm", "rlhf"]
draft: false
crosspost:
  linkedin: true
  medium: true
  substack: true
---

*This is the first post in a series on self-improving AI. Before we get to agents that improve themselves, we need a shared vocabulary for how a model gets improved at all.*

SFT. RLHF. DPO. GRPO. LoRA. QLoRA. PPO. RLVR.

If you've tried to read about fine-tuning recently, you've hit this wall of acronyms. Worse, they seem to be competing with each other: is DPO a replacement for RLHF? Is LoRA an alternative to SFT? Do I pick one?

No, and that's the confusion in a nutshell. **These terms answer two different questions, and most of the mess comes from treating them as one list.**

By the end of this post you should be able to place any fine-tuning method on a simple map, and know which one to reach for.

## The starting point: we're not building a model from scratch

One distinction to call out up front to avoid any confusion is that **nothing in this post is about training a language model from scratch.** That's *pretraining*: months of compute, trillions of tokens, and a budget only a handful of labs can afford. It's how a model absorbs broad knowledge about language, code, and the world.

If you're curious about that side and want to learn how to train an LLM from scratch, two great places to start are Stanford's [CS336: Language Modeling from Scratch](https://stanford-cs336.github.io/spring2025/) and Andrej Karpathy's [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) video series, especially [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY).

In this post, we focus on Fine-tuning which starts *after* the pretraining stage. You take a model that already knows a lot and adapt it for a specific purpose: follow instructions, answer in your company's voice, write SQL against your schema, reason through math, or stay within safety limits. The knowledge is mostly already there. You're steering and specializing it, not creating it.

That has two consequences worth holding onto:

- **It's cheap relative to pretraining.** You need far less data and compute, and with the methods below you can often do it on a single GPU.
- **It's a nudge, not a rebuild.** The model keeps most of what it knew, which is why fine-tuning is good at behavior, format, and focus, and why teaching it large amounts of genuinely new knowledge is harder than it looks (more on that later).

Every method below is a different way of making that adaptation.

## Before you read

This post assumes you're comfortable with the idea of pretraining from the section above (a model learns to predict the next token on a huge pile of text) and have a rough feel for gradient descent. If you want a gentler on-ramp to the RL side first, Hugging Face's [Illustrating Reinforcement Learning from Human Feedback (RLHF)](https://huggingface.co/blog/rlhf) is a good one.

The first half is intuition. The second half ("Going deeper") has the math and the research findings. If you only want the map, you can stop at the decision guide.

## The one idea: two levers

Every fine-tuning method pulls two levers:

1. **Lever 1, what teaches:** what the model learns from. Raw text, ideal answers, preference pairs, or a reward. This lever sets the objective.
2. **Lever 2, what changes:** which weights get updated. The whole model, a small add-on, or just a few vectors. This lever sets your cost and your capacity to change.

The levers are independent. Whatever you choose to teach the model with, you can pair it with any way of updating the weights. You can train on ideal answers while updating the whole model, or train on the very same answers while updating only a tiny add-on.

The next two sections take each lever in turn. After that, one grid puts them side by side so you can see the whole map on a single page.

## Lever 1: What teaches?

This lever is about *what you tell the model "good" means.* It maps to the stages of a typical post-training pipeline. Two sub-questions help sort the options:

- **Where does the feedback come from?** A human, a stronger teacher model, the model itself, or an automatic checker.
- **Does the model imitate, compare, or optimize?** Imitating means copying fixed labels. Comparing means learning that A beats B. Optimizing means generating its own attempts and chasing a reward.

Keep those two in mind. They are what separates the four stages below.

### 1. Continued pretraining (CPT)

**Signal:** next-token prediction on raw, unlabeled domain text, such as legal, medical, or code.

You're injecting new knowledge, not just changing style, so this usually means full weights (including embeddings if you extend the vocabulary). A useful rule of thumb for domain adaptation: if you only have raw text, think CPT. If you have labeled examples of the task, think SFT (next section).

### 2. Supervised fine-tuning (SFT)

**Signal:** cross-entropy on `(prompt → target label)` pairs, where the label is the ideal response, usually with the loss computed only on the response tokens. The model *imitates* the label.

Here is the part that trips people up: **"SFT" names the loss, not the purpose.** The training mechanics are always "make this label more likely." What changes from one use to the next is *where the labels come from* and *what you're trying to teach*. How much of the model you update while doing it is a separate choice, covered under lever 2.

| Where labels come from | What you're doing | Examples |
|---|---|---|
| **Humans, or existing labeled data** | **Instruction tuning:** turn a base model into an assistant that follows instructions | Instruction and chat datasets, FLAN-style task mixtures |
| **Humans, or existing labeled data** | **Task and domain adaptation:** teach a specific job with *your* labeled data | Ticket classification, field extraction, text-to-SQL, replies in your support team's voice, a strict JSON or tool-call format |
| **A teacher model** | **Distillation:** move a bigger model's skill into a smaller one | *Sequence-level:* train on the teacher's generated answers. *Logit-level:* match the teacher's full token distribution with a KL loss. *On-policy:* the student generates and the teacher grades each token |
| **The model itself, filtered** | **Rejection-sampling fine-tuning:** sample many answers, keep only those that pass a check, SFT on the survivors | STaR, ReST, expert iteration. The check can be unit tests, a math answer key, or an LLM judge |
| **The model itself, generated or rewritten** | **Self-generated data:** the model writes its own training examples | Self-Instruct (model invents instructions and answers), critique-and-revise (the supervised stage of Constitutional AI), context distillation (bake a long system prompt into the weights) |

So if you're asking "does SFT mean instruction-following?", well that's only one of the purposes. Fine-tuning on your own domain data with existing labels is just as much SFT, and arguably the most common use in practice.

**What if you don't have labels?** Then the table doubles as a menu for *manufacturing* them:

- **You have prompts and access to a stronger model:** distill. Generate answers with the teacher and train on them. (Check the teacher's terms of use, since some providers restrict training on their outputs.)
- **You have prompts and a way to check answers:** use rejection-sampling fine-tuning. The checker replaces the human labeler.
- **You have prompts but no checker or teacher:** self-generated data filtered by an LLM judge works, but quality is capped by the model's own ability and judge bias.
- **You only have raw documents:** go back to CPT, or use a model to synthesize question-and-answer pairs from them, then SFT.

**Is this reinforcement learning?** You're partly right to suspect the overlap, because the self-feedback rows live right on the boundary. The clean dividing lines are:

- **SFT imitates fixed labels.** It only ever sees "good" examples. It never gets a gradient that says "this answer was bad."
- **RL generates, scores, and pushes up or down.** The model's *current* outputs are what gets rewarded or penalized.
- **Rejection-sampling fine-tuning is the bridge.** It uses the plain SFT loss, but the labels are the model's own samples, selected by a reward-like filter. That makes it a close cousin of RL with verifiable rewards (RLVR, covered under online RL below): it uses the same kind of checker, but it keeps only the winners and ignores the losers, while RLVR also learns from the failures and updates continuously. Run it in a loop (generate, filter, retrain, repeat) and you get expert iteration, which behaves a lot like RL.
- **Distillation is not RL**, because a teacher's output is a label, not a reward. On-policy distillation is the exception that blurs it: the student's own samples get graded.

(Hold this thought on rejection-sampling fine-tuning and self-generated data. It matters for self-improvement later in the series.)

### 3. Preference optimization

Instead of "here's the right answer", you provide "A is better than B."

**The classic RLHF pipeline:**

1. SFT the model.
2. Train a **reward model** (an LLM with a scalar output head) on human preference data.
3. Optimize the model with RL against that reward, with a **KL penalty** to a frozen reference model so it can't drift into nonsense that happens to score well.

That works, but it's heavy and finicky. So a family of **offline, RL-free alternatives** appeared: just a supervised-style loss on preference data, with no sampling loop.

| Method | Key idea |
|---|---|
| **DPO** | Rewrites the RLHF objective so the model itself acts as an implicit reward model. Needs a frozen reference model. |
| **IPO** | DPO with a regularized loss that resists overfitting |
| **KTO** | Needs only thumbs-up / thumbs-down labels, not pairs |
| **ORPO** | Merges SFT and preference loss with an odds-ratio term. No reference model. |
| **SimPO** | Reference-free, length-normalized implicit reward |

### 4. Online reinforcement learning

Now the model generates its *own* outputs, gets a reward, and updates toward higher-reward behavior. This is the "online" part: the training data is produced by the model as it trains.

| Method | What's updated | Notes |
|---|---|---|
| **PPO** (classic RLHF) | Policy and a value (critic) network | Powerful but heavy: 3–4 models in memory (policy, critic, reward model, reference) |
| **GRPO** | Policy only | Samples a group of answers per prompt and uses group-relative reward as the advantage, so there's no critic. Popularized by DeepSeek-R1 |
| **RLOO / REINFORCE++** | Policy only | Simpler baselines, no critic |
| **DAPO, Dr. GRPO, GSPO** | Policy only | GRPO refinements for stability, length bias, and sampling |
| **RLAIF / Constitutional AI** | Policy | Rewards come from an AI judge guided by written principles |
| **RLVR** | Policy | Rewards are *verifiable* (math answer correct, unit tests pass), so no learned reward model is needed |

RLVR is the basis of recent "reasoning model" training, and it's the bridge to the rest of this series: a model that can check its own work can improve on its own work.

## Lever 2: What changes?

### Full fine-tuning

You update every parameter: embeddings, attention, MLPs, norms. It has the most capacity to change behavior or absorb new knowledge. It's also expensive.

Training with Adam in mixed precision costs roughly **16 bytes per parameter**: 2 for the 16-bit weights, 2 for gradients, 4 for a 32-bit master copy of the weights, and 4 + 4 for Adam's two moment estimates. For a 7B model that is about 112 GB, before you count activations. You also store a full copy of the model per task, and you take on a higher risk of *catastrophic forgetting*, where the model gets better at your task and worse at everything else.

### Parameter-efficient fine-tuning (PEFT)

Freeze the base model. Train a tiny slice of parameters, typically 0.1–2%. There are three families:

| Family | Idea | Examples | What's trained |
|---|---|---|---|
| **Reparameterization** | Express the weight *change* as a small, low-dimensional structure | LoRA and its variants | Small low-rank matrices added to existing weights |
| **Additive** | Insert new small components | Adapters, prefix/prompt tuning, (IA)³ | New modules, virtual tokens, or scaling vectors |
| **Selective** | Unfreeze a subset of existing weights | BitFit, layer freezing, sparse FT | Biases only, or chosen layers |

In practice, one of these dominates: LoRA.

### LoRA, the intuition

Take a weight matrix `W` in the model. Full fine-tuning would learn a new `W`. LoRA instead freezes `W` and learns a small *correction* to it, built from two skinny matrices multiplied together.

Think of it as a patch on top of the model rather than an edit to the model. The patch is tiny, you can store it separately, and you can swap different patches in and out for different tasks.

The details:

- For a frozen matrix `W` of size `d × k`, LoRA learns `ΔW = B · A`, where `A` is `r × k` and `B` is `d × r`. The rank `r` is small, commonly 8–64.
- The effective weight is `W + (α/r) · B · A`.
- `B` starts at zero, so training begins *exactly* at the base model.
- Trainable parameters per matrix drop from `d·k` to `r·(d+k)`. For a 4096 × 4096 matrix at `r = 8`, that's about 16.7 million down to 65,536, roughly 0.4%.
- After training you can **merge** the patch into `W`, so there is no extra inference latency. Or keep adapters separate and swap them per task or per customer on one shared base model.

### QLoRA: when memory is the problem

QLoRA stores the frozen base model in 4-bit (a format called NF4, with double quantization and paged optimizers) and trains the LoRA adapters in higher precision. You never train in 4 bits. You *store* in 4 bits and *compute* in higher precision. That's what lets you fine-tune very large models on a single GPU. The cost is wall-clock time, because weights are dequantized on the fly.

### The rest of the LoRA family

You don't need to memorize these. Skim for the "why" column, and come back when you hit that specific problem.

| Variant | What it changes | Why |
|---|---|---|
| **QLoRA** | 4-bit base model, higher-precision adapters | Very large models on a single GPU |
| **LoRA+** | Different learning rates for `A` and `B` | Faster, better convergence |
| **rsLoRA** | Scales by `α/√r` instead of `α/r` | Stable training at higher ranks |
| **DoRA** | Splits weight into magnitude and direction; LoRA updates direction, magnitude is trained separately | Closer to full fine-tuning behavior, more stable |
| **AdaLoRA** | Allocates rank adaptively across layers | Spend the parameter budget where it matters |
| **LoftQ / PiSSA** | Smarter initialization (quantization-aware, or from the principal singular components of `W`) | Faster convergence, less quantization error |
| **VeRA** | Shares frozen random `A`/`B` across layers, trains only small scaling vectors | Far fewer parameters |
| **LoRA-FA** | Freezes `A`, trains only `B` | Lower activation memory |
| **MoRA** | High-rank square matrix update | Better at memorizing new knowledge |
| **Mixture-of-LoRA** (MoLE, X-LoRA) | Several LoRA experts with a router | Multi-task or multi-domain use |
| **GaLore** *(not an adapter)* | Trains all weights, but projects *gradients* into a low-rank space | Full-parameter learning with much lower optimizer memory |

### Other PEFT methods worth knowing

- **Adapters (Houlsby):** small bottleneck MLPs inserted inside each transformer block. Unlike LoRA, they add a little inference latency.
- **Prompt / prefix / P-tuning:** train "soft prompt" vectors prepended to the input (or to keys and values at each layer). No model weights change at all, but these are weaker on smaller models.
- **(IA)³:** learns vectors that rescale keys, values, and MLP activations. Very few parameters.
- **BitFit:** trains only the bias terms.

## Both levers on one page

Rows are lever 1 (what teaches). Columns are lever 2 (what changes). Any row can pair with any column, though some cells work better than others.

|  | **Full fine-tuning** | **LoRA / QLoRA** | **Other PEFT** (adapters, prompt tuning, etc.) |
|---|---|---|---|
| **CPT** (raw text) | ✅ the usual choice | possible, but weak at injecting lots of knowledge | rare |
| **SFT** (target labels from humans, a teacher, or the model itself) | ✅ | ✅ very common | ✅ |
| **Preference** (A beats B) | ✅ | ✅ very common | rare |
| **Online RL** (reward) | ✅ | ✅ works well | rare |

Everything in this post fills in one row or one column of this grid.

## Putting it together

The typical modern recipe reads top to bottom along lever 1:

**CPT** (optional) → **SFT** (human, distilled, or self-generated labels) → **preference optimization** (DPO-style) and/or **RL with verifiable rewards** (GRPO-style)

And at *every* stage you separately set lever 2: full weights, LoRA/QLoRA, or something lighter.

## Quick decision guide

| Your situation | Reach for |
|---|---|
| Limited GPU, one task | **QLoRA + SFT** |
| You have labeled examples of your task or domain | **SFT** on your data (LoRA is usually enough) |
| No labels, but a stronger model is available | **Distillation**: generate labels with the teacher, then SFT |
| No labels, but answers can be checked automatically | **Rejection-sampling fine-tuning**, or go straight to RL with verifiable rewards |
| Many tasks or customers, one base model | **LoRA adapters** swapped at serving time |
| Align tone, safety, or helpfulness | **DPO** (or SimPO / KTO if data is limited) |
| Improve math, code, or reasoning with checkable answers | **GRPO with verifiable rewards**, optionally with LoRA |
| New domain knowledge at scale | **Continued pretraining**, ideally full-parameter |

One more honest note: fine-tuning is a significant investment in data, compute, and maintenance. Before any of the above, check whether better prompting or retrieval gets you there. Fine-tuning earns its place when you need reliable format, style, or accuracy that prompting can't deliver, or when a smaller tuned model can replace a bigger general one.

*If that's all you needed, you can stop here. Everything below is for readers who want to see why the map looks the way it does.*

---

## Going deeper

### Why the weight choice matters differently at each stage

The two levers are independent in what you *can* combine, but not in what *works well*. Here's what the research says.

**SFT for style, format, or task adaptation:** LoRA usually matches full fine-tuning. The change you need is small.

**Injecting lots of new knowledge:** full fine-tuning (or high-rank LoRA) does better. The paper [LoRA Learns Less and Forgets Less](https://arxiv.org/abs/2405.09673) (Biderman et al., 2024) compared the two on code and math, in both instruction fine-tuning (about 100K prompt-response pairs) and continued pretraining (about 20B tokens). With commonly used low ranks, LoRA substantially underperformed full fine-tuning. In continued pretraining the gap didn't close even at high rank, while in instruction fine-tuning high ranks could match it. The flip side is in the title: LoRA also forgot less of the base model's abilities.

That paper also complicates a popular explanation. LoRA is often justified with "fine-tuning updates have low intrinsic rank." That holds for easy tasks. On hard domains like code and math, the authors found full fine-tuning learns perturbations with much higher rank than typical LoRA configurations, which helps explain the gap.

**RL:** this is where LoRA shines. In [LoRA Without Regret](https://thinkingmachines.ai/blog/lora/) (Schulman and Thinking Machines, 2025), LoRA matched full fine-tuning on policy-gradient RL even at rank 1. Their explanation is information-theoretic: supervised learning provides information on the order of the number of tokens in each example, while a policy-gradient episode provides only O(1) bits through the advantage signal. With thousands of tokens per episode, RL absorbs roughly a thousand times less information per token. Policy-gradient RL simply doesn't ask the weights to absorb much, so a tiny adapter has plenty of room. (The authors note this one-bit-per-episode argument is specific to policy-gradient methods, not a law of all RL.)

A few practical findings from the same write-up:

- Apply LoRA to **all layers**, especially the MLPs. Attention-only LoRA underperformed even when matched on parameter count.
- LoRA works well as long as it isn't **capacity-constrained**, meaning the number of trainable parameters exceeds the information in your dataset.
- The best learning rate for LoRA was consistently about **10× the full fine-tuning learning rate**.

A related, surprising result: [Reinforcement Learning Finetunes Small Subnetworks in Large Language Models](https://arxiv.org/abs/2505.11711) (Mukherjee et al., 2025) found RL updates only about 5–30% of parameters, across all 7 RL algorithms and 10 models they tested. But note the subtlety: those updates are sparse yet *nearly full-rank*. So "RL changes little" doesn't mean "RL changes things in a low-rank way." Two different findings, two different reasons LoRA happens to work well here.

### How DPO actually trains

For a prompt `x`, a preferred response `y_w`, and a rejected response `y_l`, DPO minimizes:

```
L = -log σ( β · [ log(π(y_w|x) / π_ref(y_w|x)) - log(π(y_l|x) / π_ref(y_l|x)) ] )
```

In words: raise the probability of the preferred answer *relative to the reference model*, lower it for the rejected one, and let `β` control how far you're allowed to drift. The reference model is what plays the role of the KL penalty from RLHF. (With LoRA, a common trick is to use the base model with the adapter switched off as the reference, so you don't hold a second copy in memory.) The original paper, [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://arxiv.org/abs/2305.18290) (Rafailov et al., 2023), shows this solves the standard RLHF problem with only a simple classification loss and no sampling during training.

### How GRPO gets rid of the critic

PPO needs a value network to estimate how good each state is, so it can compute an *advantage*: "was this action better than expected?" GRPO skips that. For each prompt, sample a group of `G` answers, score them, and compute each answer's advantage relative to its group:

```
A_i = (r_i - mean(r_1..r_G)) / std(r_1..r_G)
```

Answers better than their siblings get pushed up, worse ones get pushed down. No critic means one less large model in memory and one less thing to train. GRPO comes from [DeepSeekMath](https://arxiv.org/abs/2402.03300) and was popularized by [DeepSeek-R1](https://arxiv.org/abs/2501.12948).

### Where I'd go to learn the original ideas

- LoRA: [Hu et al., 2021](https://arxiv.org/abs/2106.09685)
- QLoRA: [Dettmers et al., 2023](https://arxiv.org/abs/2305.14314)
- DoRA: [Liu et al., 2024](https://arxiv.org/abs/2402.09353)
- RLHF at scale (InstructGPT): [Ouyang et al., 2022](https://arxiv.org/abs/2203.02155)

## Where this connects to self-improving AI

Look back at the signals on lever 1 and notice a trend: the question is always *who supplies the feedback*. Classic SFT needs humans to write the answers, preference methods need humans to rank them, distillation borrows a stronger model, and RLVR needs *no human in the loop at all*, just something that can check an answer. Rejection-sampling fine-tuning, self-generated data, and RLVR are all ways for a model to generate its own training signal.

That's the thread the rest of this series pulls on. These ideas show up directly in the readings of Stanford's [CS329A: Self-Improving AI Agents](https://cs329a.stanford.edu/), for example in its lectures on train-time scaling with RL and on learning from feedback with tools and code.

## The takeaway

When you hit a new fine-tuning acronym, ask two questions:

1. **What teaches?** (What signal does it learn from, and who supplies it?)
2. **What changes?** (Which weights does it update?)

Almost everything slots into the grid. And the choices interact in useful ways: LoRA is great for SFT and RL but weaker at absorbing lots of new knowledge, and policy-gradient RL needs so little capacity that tiny adapters often suffice.

## Want to go hands-on?

- [Post-training of LLMs](https://www.deeplearning.ai/short-courses/post-training-of-llms/) (DeepLearning.AI, taught by Banghua Zhu): a short course that walks through SFT, DPO, and online RL (PPO and GRPO) with labs. It's the closest match to lever 1.
- [Hugging Face smol course](https://github.com/huggingface/smol-course): a course on aligning small models, built around the TRL library.
- [TRL documentation](https://huggingface.co/docs/trl/index): trainers for SFT, DPO, KTO, GRPO, RLOO, and reward modeling, with PEFT integration.
- [LLM Fine-tuning: Techniques for Adapting Language Models](https://www.dailydoseofds.com/llmops-crash-course-part-12) (Daily Dose of Data Science): a long-form walkthrough of LoRA, QLoRA, and alignment methods.

**Next up:** reinforcement learning in plain English, which is the missing piece if the "online RL" section felt like a lot.
