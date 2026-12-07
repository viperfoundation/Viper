# On-device AI

> The model is fixed. The program around it is not.

Viper has an AI chat that runs entirely on your device — iPhone, iPad or Mac.
No cloud. No AI provider account. Your questions never leave the device.

On iPhone and iPad it runs smaller open models. This page is mostly about the
Mac: gpt-oss-20b, the largest model Viper runs, and the harness around it.
Since 1.5.37 there is also **Qwen Light Pack**, three small models (a core
that writes the answer, a reranker and an embedder) that answer about Viper on
a phone (see [Viper 1.5.37](#in-testflight-viper-1537)).

It knows Viper. Ask how keys work, how to move to a new phone, what TON Drop
does — it answers from Viper's own guides and shows where the answer came from.

It can act, too. Ask it to message someone, create an event or save a note, and
it prepares a draft. Nothing is sent until you tap **Send**.

**A stock open model. Viper's harness. Your device.**

![AI Chat in Viper on Mac answering questions about Viper, with sources under each answer](https://raw.githubusercontent.com/viperfoundation/Viper/main/on-device-ai-chat.png)

**What you see.** AI Chat in Viper on a Mac, offline. Three everyday questions:
what Viper is, how to turn on Face ID login, and what the clock and the single
check next to a message mean. Each answer comes with **Sources**: the in-app
guides it was taken from (*Enter via Face ID*, *Message marks*, *About Viper*).
Tap one to open that guide and check the answer yourself.

**Why it matters.** A messenger's help should not need the internet, an account
with an AI company or a support chat. People ask about keys, delivery marks and
privacy when something feels wrong — often offline, often in a hurry. Viper
answers on the device, from Viper's own guides, and points to the source, so
you can check the answer in one tap. Check it: the answers are not always right
yet — about half are fully correct in our strict test (see
[the numbers](#the-test-1534-vs-1535)), and making them reliable is the work in
progress.

---

## How it started

This page is about a harness, not about weights. But it started with weights.

**[Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming)**
(MIT CSAIL, Nov 2026) shows that frontier LLMs can read and edit a neural
network's weights much like code. In their example, editing a tiny share of a
small model's weights stopped it from looping in its reasoning: the model could
already solve the problems, something in the weights held it back. Their own
caveat: an edit like this removes what holds a model back; it does not add
abilities the model lacks.

That paper started a week of research for Viper. The question: can we program
a model on the device to know Viper the same way — by changing its weights?

### Step 1: reproduce MIT

We applied MIT's published edit to the same small model (Qwen3.5-0.8B) on our
own Mac. It reproduced: the edited weights matched MIT's byte for byte, and on
30 MATH-500 problems the edited model solved 15, the original 3.

### Step 2: try it for Viper — small models only

Then we tried to *add* something with weights, on small models (0.8B–1.7B),
on one Mac:

- **A weight edit to fix a real bug** (Qwen3.5-0.8B ignoring "Always answer in
  English"). The edit fixed the bug — and broke other things: answers in
  Russian, maths, an app-prompt check. By rules written before the edit, a
  failure.
- **A weight edit against invented facts** (Qwen3-1.7B, made-up biographies):
  no significant change.
- **Training a small model on Viper** (LoRA on
  [BotPsy](https://qvac.tether.io/blog/on-device-ai-agent-botpsy) 0.8B, Tether
  QVAC's tool-calling model, on data built from Viper's guides): worse than
  giving the same model the guides in its prompt.

Zero or negative every time — exactly MIT's caveat. Editing weights can remove
a fault; it did not put Viper's facts into a model.

One limit of this result: it all ran on a single laptop. We did not train on a
GPU cluster, with more data and longer runs. That is worth trying later. For
this work we set one condition: **no training.**

### Step 3: context space, on the final model

The model that ships is different: **gpt-oss-20b, weights exactly as
released.** None of the experiments above touched it.

Instead of changing what the model *is*, Viper changes what it *sees*: the
guide pages for the question, the question split into parts, the actions it may
propose — and then checks its answer in code. The work moved from weight space
to context space. Weight-space programming is on this page because it is where
we started and why we stopped: Viper's facts are something the model lacks,
and lacking is what weight edits do not fix.

---

## No training

Viper does not retrain the model to teach it Viper. Viper builds a *harness*
around an unchanged open model: the knowledge it needs at the moment you ask,
the actions it may propose, and checks that run before every build ships. Swap
in a better model tomorrow, and everything Viper taught it stays.

Or the better model may be Siri. If Siri learns to use apps on its own —
reading the screen and tapping through them — Viper adapts: its own AI chat may
no longer be needed, and we would take it out. If Apple opens Siri to
developers, so apps can use its AI through Siri, Viper will support that and
bring its guides and actions to it.

Some messengers already work with Siri: Telegram, for one, offers to send
messages through Siri, and asks to share data for analytics in return. Viper
analyzes nothing: no analytics on what you ask or send.

---

## Nothing new, just engineering

None of the building blocks here are new. Giving a model retrieved documents
at question time (RAG), letting it call tools, and wrapping it in a harness of
prompts and checks are all well known, and used widely. This is not a new way
to train LLMs — there is no training in it at all.

What is Viper's own is the engineering for one app, on macOS and iOS:

- **The knowledge:** Viper's in-app guides, rewritten for a model, with menu
  paths taken from the app's code and plain lines for what Viper does not have.
- **The retrieval (1.5.37):** LangChain's BM25 search over the guide pages. We
  built and measured it with LangChain in Python, then rewrote it in Swift for
  the app; a test checks that the scores match LangChain's to the fifth
  decimal. LangChain itself does not run in the app: it is a Python library.
- **The answer:** the model answers from the pages it gets and names the page
  it used; the app turns that into **Sources**. In Qwen Light Pack an embedder
  adds pages found by meaning, and a reranker picks the page first.
- **The actions:** message, event and note, always as a draft you confirm.
- **The checks in code** and **the tests** that decide what ships.

The 1.5.35 harness (a question split into parts, guide pages shown as they
are) is still experimental; see [below](#still-experimental-the-1535-harness).

---

## Private by design

- The model, the knowledge and your questions stay on your device.
- No API keys, no usage logs on someone else's server.
- The AI proposes; you decide. Every action is a draft until you confirm it.
- You choose what it knows: turn Viper's built-in knowledge on or off, add your
  own notes.

---

## Under the hood

### Two environments

Everything on this page lives in one of two places: a Python lab on a Mac,
where we build and measure, and the Swift app, which is what you run.

| | Python lab (macOS) | The app (Swift) |
|---|---|---|
| What it is for | Fast prototyping, building and measuring: every number on this page | What you use |
| Where it runs | MacBook Pro, M5 Pro, 24 GB, macOS 26.5; Python 3.12 | iPhone and iPad (iOS 17 or later); Mac with Apple silicon, as the iPad app on macOS |
| Search over the guides | LangChain: `BM25Retriever` (langchain-community 0.4.2, on rank-bm25 0.2.2) | The same BM25, rewritten in Swift (Viper's own code) |
| gpt-oss-20b | mlx-lm 0.32.2; LangChain talks to it through langchain-openai 1.8.5 | mlx-swift-lm 3.31.4 on mlx-swift 0.31.6; Mac only (24 GB) |
| Qwen Light Pack | mlx-lm 0.32.2 (mlx 0.32.5), the same models | mlx-swift-lm, on iPhone, iPad and Mac |
| Network at question time | None | None |

### Inference: what runs the models

- **[mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm)** (Apple's MLX
  team, 3.31.4, on [mlx-swift](https://github.com/ml-explore/mlx-swift)
  0.31.6) runs gpt-oss-20b, the three models of Qwen Light Pack and every other
  small model in the list below, on the device's GPU through Metal. Tokenizers
  and chat templates come from Hugging Face's
  [swift-transformers](https://github.com/huggingface/swift-transformers) 1.3.4
  and [swift-jinja](https://github.com/huggingface/swift-jinja) 2.5.1.
- **Edge0 8B** runs on Edge0Kit, our Swift package that runs
  [Edge0](https://github.com/Edge0-AI/Edge0)'s design on MLX: a
  mixture-of-experts model whose experts are read from storage when they are
  needed instead of all being held in memory, so an 8B model can fit a phone.
  Edge0's own engine today is `edge0-infer`, in C++; the app does not use it.
- No server and no cloud: the app loads the weights from your device and runs
  them there.

### LangChain: which one

- **In Python, the real LangChain.** `BM25Retriever` from langchain-community
  finds the 8 best guide pages; langchain-core builds the prompt and the chain;
  `ChatOpenAI` from langchain-openai sends it to gpt-oss-20b, run with
  mlx-lm. Qwen Light Pack in the lab is the same chain with the reranker
  and the 0.6B model in place of gpt-oss-20b.
- **In Swift, no LangChain library.** LangChain has no official Swift version,
  and the app needs only a small part of it. We rewrote that part: see
  [How LangChain runs in a Swift app](#knowledge-found-with-langchain).

---

## Where the models come from

Viper does not ship any model inside the app. A model is downloaded only when
you tap **Download**, straight from Hugging Face, to your device. All of them,
as of 1.5.37:

| In the app | Made by | Downloaded from (Hugging Face) | Pinned revision |
|---|---|---|---|
| Qwen3 0.6B | Qwen (Alibaba) | [mlx-community/Qwen3-0.6B-4bit](https://huggingface.co/mlx-community/Qwen3-0.6B-4bit) | `73e3e38` |
| Qwen3.5 0.8B | Qwen (Alibaba) | [mlx-community/Qwen3.5-0.8B-4bit](https://huggingface.co/mlx-community/Qwen3.5-0.8B-4bit) | `da28692` |
| Qwen3 1.7B | Qwen (Alibaba) | [mlx-community/Qwen3-1.7B-4bit](https://huggingface.co/mlx-community/Qwen3-1.7B-4bit) | `3b1b176` |
| MedPsy 1.7B | Tether AI Research (QVAC) | [viperfoundation/MedPsy-1.7B-MLX-4bit](https://huggingface.co/viperfoundation/MedPsy-1.7B-MLX-4bit) | `6c5f945` |
| Qwen Light Pack: core | Qwen (Alibaba) | [mlx-community/Qwen3-0.6B-4bit](https://huggingface.co/mlx-community/Qwen3-0.6B-4bit) | `73e3e38` |
| Qwen Light Pack: reranker | Qwen (Alibaba) | [mlx-community/Qwen3-Reranker-0.6B-mxfp8](https://huggingface.co/mlx-community/Qwen3-Reranker-0.6B-mxfp8) | `a82f9f1` |
| Qwen Light Pack: embedder | Qwen (Alibaba) | [mlx-community/Qwen3-Embedding-0.6B-8bit](https://huggingface.co/mlx-community/Qwen3-Embedding-0.6B-8bit) | `407ad23` |
| SmolLM3 3B | Hugging Face | [mlx-community/SmolLM3-3B-4bit](https://huggingface.co/mlx-community/SmolLM3-3B-4bit) | `d3a7e05` |
| Qwen3.5 2B | Qwen (Alibaba) | [mlx-community/Qwen3.5-2B-4bit](https://huggingface.co/mlx-community/Qwen3.5-2B-4bit) | `674aaa7` |
| Granite 4.0 Micro | IBM | [mlx-community/granite-4.0-h-micro-4bit](https://huggingface.co/mlx-community/granite-4.0-h-micro-4bit) | `0a29e17` |
| Phi-4 mini | Microsoft | [mlx-community/Phi-4-mini-instruct-4bit](https://huggingface.co/mlx-community/Phi-4-mini-instruct-4bit) | `ac1c269` |
| MedPsy 4B | Tether AI Research (QVAC) | [viperfoundation/MedPsy-4B-MLX-4bit](https://huggingface.co/viperfoundation/MedPsy-4B-MLX-4bit) | `b0b89e7` |
| Qwen3 4B | Qwen (Alibaba) | [mlx-community/Qwen3-4B-Instruct-2507-4bit](https://huggingface.co/mlx-community/Qwen3-4B-Instruct-2507-4bit) | `50d4277` |
| Ministral 3 3B | Mistral AI | [mlx-community/Ministral-3-3B-Instruct-2512-4bit](https://huggingface.co/mlx-community/Ministral-3-3B-Instruct-2512-4bit) | `a962dcb` |
| Edge0 8B | Edge0 (on inclusionAI's Ling) | [Edge0/Edge0-8B-A1B-preview](https://huggingface.co/Edge0/Edge0-8B-A1B-preview) | `269b9a2` |
| gpt-oss-20b | OpenAI | [mlx-community/gpt-oss-20b-MXFP4-Q8](https://huggingface.co/mlx-community/gpt-oss-20b-MXFP4-Q8) | `773a7da` |

Most files are not from the model's makers themselves: they are MLX versions
made by **mlx-community**, the community that converts open models for Apple's
MLX. The two MedPsy models are our own MLX conversion of Tether's release, and
Edge0 is published by its makers. Apache-2.0 and MIT licences only.

**What protects you.** The app downloads every model at a **pinned revision**
(a fixed commit, not "latest") and checks **every file against its SHA-256**
before the model may open. If someone changes the files on Hugging Face, the
check fails and the app refuses the model. All weights are **safetensors**:
plain numbers, no code that runs when the model loads.

**What does not.** This is not a guarantee. If a developer's account were
hacked *before* we pinned a revision, the pinned files would be the bad ones;
and a model is only as honest as its weights: it can still answer wrongly or
badly. When we move to a new revision, we check it again before it ships.

---

## Where it stands

Three kinds of things below: what **works now** in the App Store build, what
is **experimental** (measured on a test bench, not in the app yet), and what is
**planned**.

### Works now: Viper 1.5.34

Viper 1.5.34, now on the App Store, ships gpt-oss-20b on Mac with Viper's
knowledge: when you ask about Viper, the app gives the model the About Viper
card and the two in-app guides that match your question, and the answer shows
those guides as **Sources** (the screenshot above is 1.5.34).

On a small test this worked well: 20 questions about Viper went from 4 right
(the model alone) to 19 right (the model with the guides).

Also in this build: actions as drafts (message someone, create an event, save
a note — nothing happens until you confirm), turning Viper's knowledge on or
off, and your own notes as knowledge.

### In TestFlight: Viper 1.5.37

1.5.37 is built on 1.5.34, the App Store build. **The 1.5.35 harness below is
still experimental**: it stays on the test bench and is not in 1.5.37. 1.5.37
takes a different path to the same goal: **it finds knowledge with LangChain**,
a standard retrieval pipeline that we built and measured in Python and then
moved into the app, and it adds a second, small model pack for phones.

Still no training. Both models run with their weights exactly as released.

#### Knowledge, found with LangChain

We first built the pipeline in Python with LangChain: a BM25 search over every
guide page, in English and Russian, the 8 best pages handed to gpt-oss-20b,
and an answer that must end with the page it came from. On 100 real-style
questions about Viper, the cited page was the right one 87 times.

Then we moved the same retrieval into the app, in Swift, on the app's own
guides. What changed for you:

- **Pages, not whole guides.** The model gets the 8 guide pages that match the
  question, written in the language you asked in, instead of 2 whole guides.
- **The answer names its page.** The model ends with the page it used; the app
  hides that line and turns it into the **Sources** chip under the answer.
- **Prices from the App Store.** Ask what Viper Pro costs, and the answer uses
  the price your App Store shows, in your currency.
- **All guides in one place.** "What guides are there?" finds a page that lists
  every guide and where to open them (Settings → Help → Guides).
- **The chat is searched, not replayed.** Earlier questions and answers in the
  chat are found the same way as guide pages: the turns that share words with
  your new question, and the one before it for follow-ups ("how much is it?").
  The model no longer rereads the whole conversation every time, so long chats
  stay fast and leave room for the guides. Ask "what did we discuss?" and you
  get a short recap of the chat.
- **Sources only when Viper is the topic.** A question about something else,
  maths or history, gets an ordinary answer with no Sources under it.

**How LangChain runs in a Swift app.** It does not, and it does not have to.
LangChain is a Python framework, and its BM25 retriever is a thin wrapper: it
calls the `rank_bm25` library (`BM25Okapi`). BM25 itself is a formula of about
30 lines:

1. Split each page and the question into words.
2. For every word of the question, compute how rare it is across all pages
   (rare words count more).
3. Multiply by how often the word appears on a page, corrected for the page's
   length (a long page does not win just by being long).
4. Add it up over the question's words, sort the pages and take the top 8.

We wrote that formula in Swift with the same settings (k1 1.5, b 0.75,
epsilon 0.25) and the same way of splitting text into words. A test computes
the scores in Swift and compares them with the numbers `rank_bm25` gives in
Python on the same pages: they must match to within 0.00001. The rest of what
LangChain did in Python is rewritten too: putting the pages into the prompt,
the line that names the source, and turning it into Sources. So LangChain is
the prototype and the yardstick; the app runs the same algorithm in Swift,
with nothing to download and no Python on your phone.

![gpt-oss-20b in Viper 1.5.37 on Mac: what Viper is, the App Store link, and Viper Pro with its price, each with Sources](https://raw.githubusercontent.com/viperfoundation/Viper/main/images/on-device-ai-chat-gpt.png)

**gpt-oss-20b, 1.5.37, on a Mac.** "What is Viper Messenger", "Send me the
link", "What about Viper Pro". The link and the description come from *About
Viper*. The Pro answer comes from the *Viper Pro* guide, with the price the App
Store shows on this Mac (449 RUB). In the app's log on an M5 Pro, the model
loads in about 2 s and answers in 7–12 s.

#### Qwen Light Pack: three small models instead of one big one

gpt-oss-20b needs a Mac with 24 GB. Qwen Light Pack is meant for a phone: about
1.6 GB to download, three open models of 0.6B each that work together. In
TestFlight 1.5.37 (build 398) the pack is a **core**, a **reranker** and an
**embedder**:

1. The same BM25 search picks the 8 best guide pages by their words.
2. **Qwen3-Embedding-0.6B** (8-bit, 0.6 GB), the embedder, adds pages that are
   close to the question in meaning, not only in words. It is loaded only while
   it works, so the phone never holds all three models at once.
3. **Qwen3-Reranker-0.6B** (MXFP8, 0.6 GB) reads each page next to the
   question and scores how well it answers it. Your own notes and About Viper
   are candidates too; About Viper is used only when no guide page fits.
4. If nothing scores high enough, it says the guides do not cover it, instead
   of guessing.
5. **Qwen3-0.6B** (4-bit, 0.35 GB), the core, retells the best one to three pages of that
   guide in one short answer. The app, not the model, names the source.

It answers in well under a second on a Mac. Before it picks a page, it decides
what the question is about: Viper; this chat (then it recaps the chat); or
something else (then it answers on its own, with no Sources). It keeps no
history of its own: earlier turns come back through the same search.

![Qwen Light Pack in Viper 1.5.37: what Viper is and what Viper Pro includes, with Sources](https://raw.githubusercontent.com/viperfoundation/Viper/main/images/on-device-ai-chat-qwen-pack-light.png)

**Qwen Light Pack, 1.5.37, on a Mac.** It finds the right sources: *About
Viper* for "What is Viper Messenger", the *Viper Pro* guide for the
subscription. It is also why the pack is called *light*: a 0.6B model retells
less exactly. Here it attached the Pro price to Viper itself (Viper is free;
the price is Viper Pro's) and kept the Pro answer vague.

Treat the pack as a fast, small helper that points to the right guide, and
gpt-oss-20b as the one that answers well. The numbers below show the gap.

#### The numbers: gpt-oss-20b and Qwen Light Pack

Both use the same LangChain search; only what reads the pages differs. We ran
both on the same 100 questions about Viper: 56 in Russian and 44 in English,
short, vague, with typos, and 30 of them about things Viper does not have, where
the right answer is "the guides do not cover this".

| 100 questions, one run each | gpt-oss-20b | Qwen Light Pack |
|---|---|---|
| Search found the right page (in the top 8) | 89/100 | 89/100 |
| Right source | **87/100** | **73/100** |
| Correct answer | **85/100** | **54/100** |
| Correct answer, Russian questions | 48/56 | 30/56 |
| Correct answer, English questions | 37/44 | 24/44 |
| Said "not in the guides" where that is right | 27/30 | 23/30 |
| Time per question | 1.5 s | 0.3 s |
| The whole run | 2.5 min | 0.5 min |

The search is the same, so it finds the right page equally often for both
(89 of 100). The difference is what comes after: gpt-oss-20b reads all 8 pages
and names the right one 87 times; in the pack a 0.6B reranker picks one page
(73), and a 0.6B model retells it, which loses more answers on the way (54).

- **Right source:** the page the answer names is a page that answers the
  question, or "not in the guides" where that is the right answer.
- **Correct answer:** the right source, and the answer is true to that page,
  readable and in the language of the question. A judge model (gpt-oss-20b,
  not told which model wrote the answer) grades every answer against the page.
  The judge is the same model as the first column and may favour its style;
  an earlier check with a different judge gave gpt-oss-20b 82 of 100.
- **Time:** the same pipeline in Python on the M5 Pro Mac below, not in the
  app. In the app gpt-oss-20b takes longer (7–12 s in its log): it writes
  longer answers and the app does more around it.

For Qwen Light Pack we also test whole conversations: 105 chats we wrote with
follow-ups, questions about other topics and questions about Viper in the
middle of a chat. The pack handles 42 of them. On 12 phrases from our own
testing on the Mac it answers 10 right; the two it misses are about Viper's AI
itself, and the AI guide has no page that says in one line what it is.

**How to read these numbers.** They depend on how you measure in general and
on how complex the context is. Another question set, a stricter or softer
judge, or a longer chat gives other numbers. Our question sets are synthetic:
written by us and by a model, not collected from real users, and fairly ideal:
clear questions about things the guides describe, in short chats. Real
questions are messier, so expect real results to be lower. Use the numbers to
compare the two models with each other, not as a promise.

#### Also in 1.5.37

- **Select messages in AI Chat** — yours and the AI's — and forward them to a
  chat as one message, or delete them.
- **No more vanishing answers.** On low memory the app used to unload the model
  in the middle of an answer and drop the empty reply. Now an answer that is cut
  stays, marked with why; on a Mac the model is unloaded only after the answer.

*Draft note: 1.5.37 is in TestFlight, not yet on the App Store.*

### Still experimental: the 1.5.35 harness

1.5.35 is still experimental. Everything from here to *Planned* is test-bench
work: measured, not in any app build, 1.5.37 included.

#### We scaled the test

Twenty questions we wrote ourselves is not proof. So we built a large blind
test:

- **Hundreds of new questions**, written by two different authors (another
  open model and us), in Russian and English, in the ways people really ask:
  short, vague, with typos, slang, a situation ("my old phone broke…"), several
  questions at once — and questions about things Viper does not have.
- **Two blind judges** grade every answer against Viper's knowledge. An answer
  counts as *correct* only when both say so, and as *invented* when either one
  finds a made-up feature, menu or number.
- **Fresh questions decide.** A change counts only when it also wins on
  questions no version of the harness has seen.

At this scale the 1.5.34 approach fell short. On fresh situation-style
questions it was right about a third of the time, and invented something in
about a third of its answers. Reading the failures showed why: the model often
had the right guide in front of it and still added things that were not there.

#### What we changed

Still no training — the model's weights are untouched. Only the program around
it changed:

1. **Guides rewritten for the model.** Every guide page became short numbered
   steps with the exact menu path from the app's own code, plus plain lines for
   what Viper does *not* have (no groups, no QR scanner, no cloud sync).
2. **The question is taken apart.** A multi-part question is split into
   sub-questions; each finds its own guide, and the model first picks the guide
   lines that answer it.
3. **Answers come from the guide page itself.** Instead of retelling the guide
   in its own words, the assistant shows the guide pages it picked. When nothing
   fits, it says the guides do not cover it, instead of guessing.
4. **Checks in code**, not in the prompt: the answer's language must match the
   question, a refusal while a matching guide page exists falls back to a normal
   answer, and actions stay drafts.

#### The test: 1.5.34 vs 1.5.35

The same model in three setups, on **fresh questions no version has seen**
(167 Viper questions, two blind judges):

- **Model alone (no harness)** — stock gpt-oss-20b. It knows nothing about
  Viper, and it cannot: **gpt-oss-20b was released in 2025, and Viper Messenger
  appeared on the App Store in January 2026.** The model was finished before
  Viper existed in public, so everything it knows about Viper has to come from
  the harness.
- **1.5.34 (harness)** — now on the App Store: the About Viper card and two
  matching guides.
- **1.5.35 (harness)** — the patch that fixes what this test found in 1.5.34:
  the changes listed above.

| | Model alone (no harness) | 1.5.34 (harness) | 1.5.35 (harness) |
|---|---|---|---|
| Correct | 2% | **41%** | **61%** |
| Correct or partly correct | 11% | **68%** | **89%** |
| Invented something | 57% | **24%** | **4%** |

The model alone cannot know Viper: gpt-oss-20b was released in 2025, and
Viper Messenger appeared on the App Store in January 2026 — after the model was
made. Its few "correct" answers are generic
messenger advice that happens to match Viper (tap a photo, then Share → Save
Image) or an honest "I don't know". On 33 questions about things Viper does
not have, it invented an answer 76% of the time; 1.5.34 6%; 1.5.35 3%.

**Why these numbers look low.** On simple questions 1.5.34 already works, as
the screenshot shows: the answer may not be exact in every detail, but it
points the right way. This test is harder on purpose: varied questions at
scale — slang, typos, situations, several questions at once — and strict
grading: an answer counts as *correct* only when both judges agree that every
Viper detail in it is true.

On the set we studied the failures on (166 questions; higher, because we fixed
the guides where these answers went wrong): 1.5.34 43% correct, 28% invented;
1.5.35 71% correct, 2% invented. We publish it, but count only the fresh set.

*Draft note: 1.5.35 numbers are from the test bench, not yet from the app build.*

#### What it runs on

For now this needs a powerful Mac. Every number on this page was measured on
one laptop:

- **MacBook Pro, Apple M5 Pro** (15-core CPU: 5 super + 10 performance cores;
  16-core GPU), **24 GB** of memory, macOS 26.5.
- The model is **gpt-oss-20b** (MLX, MXFP4), about 12 GB, loaded fully into
  memory.
- **Speed:** the model alone writes about 57 tokens a second and answers a
  question in about 2.6 s (median; 5.6 s for the slowest tenth). The new
  harness asks the model 3–4 times per question (split, find, pick, answer),
  so a full answer takes about 6.4 s (median; 9.9 s for the slowest tenth).

The model itself takes about 12 GB of memory while it runs (13 GB at peak;
11 GB on disk). With macOS and the app on top, 24 GB is comfortable; a 16 GB
Mac is tight. iPhone is not there yet: the largest iPhones have 12 GB in
total, less than the model alone needs.

### Planned

- Pick the right guide page more often — most remaining misses are a missing or
  wrong page, not a wrong answer.
- Ship the new harness in the next build, then measure speed on real devices.
- Publish the test questions and grading rules alongside the results.

---

## Review & brainstorm

This page was roasted in a developer chat on November 19, 2026. Thanks to
**[Andrew (@skywardboundd)](https://github.com/skywardboundd)** for the
sharpest questions and ideas. His points, roughly in his words, each with our
answer from that chat:

- **Nothing new?** How is this different from any local agent with skills and
  MCP servers?
  *Our answer:* it is not. It is a knowledge wrapper. The hard part was making
  it work inside a macOS/iOS app.
- **Trust.** Why should anyone trust these weights?
  *Our answer:* they are the default weights, as released, downloaded from
  Hugging Face. We use trusted developers, but that is not a guarantee: a
  developer's account can be hacked, and at that moment users could download
  suspicious weights. Every model and where it comes from:
  [Where the models come from](#where-the-models-come-from).
- **Context.** The weight-editing link up front breaks the story: you did not
  change the weights, and you say you should not. Say it plainly: *"We tried
  both roads for Viper — editing weights and training a small model on Viper."*
  *Our answer:* agreed. The weights were never changed; weight editing turned
  out to be a dead end, but it is where this started. We will add an update
  that explains it.
- **Guardrails.** How will they work, and will a phone have the resources for
  them?
  *Our answer:* currently it is built so that the AI can only call
  send-message actions: a message, or an event or note card sent to a chat,
  and each one is a draft until you tap **Send**. The AI has no access to your
  keys or anything like that. These are the guardrails for now.
- **Not only keys.** Chats are sensitive too, and a harness holds sensitive
  data in its context. That is what local-only is meant to protect.
  *Our answer:* agreed, it goes to the backlog. For now the AI has no direct
  access to your chats: it sees only what you paste or forward into AI Chat
  yourself to have it looked at.
- **One small model is not enough.** Users' tasks differ, and one relatively
  small universal model will not cover them all, whatever the harness.
  *Our answer:* with training you teach a model, it gets dumber, and then you
  win back what it lost. What a harness can do for small models is still an
  open question for us.
- **The weights race.** Working with weights is what the smart people at
  OpenAI, Cerebras and Anthropic do; the rest of us wait for them to
  open-source it. Doing it yourself, even with a PhD, takes time and money, and
  by the time you are done an open model will be better than yours.
  *Our answer:* agreed. Or get your own GPU cluster.
- **One AI for every app.** Why would a user want a messenger with a smart AI,
  if they will have one AI that runs all their apps, locally?
  *Our answer:* that is a philosophical question. More than one startup was
  built because Siri is not smart. If Siri becomes smart, that is the killer;
  even then we can think of something, or take our own layer out.
- **MCP for the app.** Make an MCP server for Viper and let users connect any
  model, local or not. A developer can advise users, not dictate to them.
  *Our answer:* yes to MCP for private, local models. A cloud model on top of
  it is a red flag. Any user can do anything, and we cannot stop that, so the
  best practice is simply not to connect anything in the cloud. We will write a
  note: **no cloud.**
  Open question: whether Apple will let it through.

Have a question this page does not answer? Open an issue in this repo.

Viper's AI chat is available now on iPhone, iPad and Mac. gpt-oss-20b, the model
on this page, needs a Mac with Apple silicon and 24 GB of memory.
[Viper Messenger on the App Store](https://apps.apple.com/us/app/viper-messenger/id6754181968)
