---
layout: post
title: "To reproduce a paper's benchmark scores, I had to guess three things it never wrote down"
description: "I added Google's IndicGenBench to the evalscope harness and checked it against the paper. BLOOMZ came within 2 to 5 points of the published scores. A chat model given the same prompt translated the worked example instead of the test sentence and scored near zero, and an unstated answer-cleanup rule was worth 5 points on one language."
tag: Evaluation
image: /assets/img/indicgenbench/cover.png
image_alt: "BLOOMZ-7B one-shot chrF on full test sets, this adapter vs the paper: English to Hindi 67.6 vs 65.2, Hindi to English 60.7 vs 57.3, English to Santali 13.2 vs 8.4, Santali to English 19.5 vs 16.1. Right: Gemma-7B-IT given the same prompt in its chat template answers by translating the worked example (In London, about 200 people protested...) instead of the test sentence, scoring chrF 0.1 against the paper's 35.7"
---

IndicGenBench (Google, ACL 2024) tests how well language models *write* in 29 Indian languages: translation both ways with English, summarization, and question answering. Several of them, like Santali, Bodo, Garhwali and Haryanvi, have few other benchmarks. I implemented it in [evalscope](https://github.com/modelscope/evalscope), ModelScope's open-source evaluation harness, and the translation and summarization tasks are now merged.

The paper gives its prompts and metrics, and the data is public. That sounds like enough to reproduce the numbers. It wasn't. Three details that decide the score are not in the paper, and getting any of them wrong produced numbers that looked plausible.

**The short version:**

- **It can be reproduced.** Run through my adapter on the full test sets, BLOOMZ-7B, one of the paper's models, lands 2 to 5 points above every published FLORES-IN score, a consistent offset.
- **The chat template changes what the model does.** The paper's prompt is one block of text: a worked example, then the test sentence. Sent to Gemma-7B-IT as a single chat message, the model translated *the example* instead of the test sentence, prefixed with "Sure, here is the translation:". Its score was near zero.
- **Answer cleanup is a hidden choice.** "SQuAD-style F1" doesn't say what happens to punctuation. Most Haryanvi answers end in the Devanagari full stop `।`. One reasonable rule gives 16.0, another 10.6, and the paper says 10.2.
- **Checking every row pays off.** Validating the full data, here and in Global-MMLU, which I added in the same week, found missing options, a missing question, and subject names in the wrong language.

## What I built

IndicGenBench has four tasks. Two are merged ([evalscope #2220](https://github.com/modelscope/evalscope/pull/2220)):

- **FLORES-IN:** translation between English and 29 languages in both directions, 58 subsets of 1,012 sentences each.
- **CrossSum-IN:** writing a one-sentence summary of an English BBC article in each language, 12,463 articles.

Both are scored with chrF, a character-overlap score that works better than word-based scores for languages with rich word forms. It is computed over each language's whole test set, as the paper does. The two QA tasks are built and tested, and wait on one scoring decision described below.

Before checking any model, I checked the data. All 116 FLORES-IN files load, every test file has 1,012 rows, and every row is in the language and direction its file name says. About 1,200 source sentences and 170 references carry stray leading or trailing spaces. chrF ignores whitespace, so this doesn't change scores, but the adapter strips them so prompts read cleanly.

## BLOOMZ reproduces the paper

I ran BLOOMZ-7B on the full test sets of four FLORES-IN subsets, on two Kaggle T4 GPUs: Hindi, a high-resource language, and Santali, a low-resource one written in its own Ol Chiki script, each in both directions.

| BLOOMZ-7B, one-shot chrF | my adapter | paper (Table 17) |
|---|---:|---:|
| English → Hindi | 67.6 | 65.2 |
| Hindi → English | 60.7 | 57.3 |
| English → Santali | 13.2 | 8.4 |
| Santali → English | 19.5 | 16.1 |

All four land a little above the paper, by 2.4 to 4.8 points. Two independent checks back the numbers. I recomputed every score from the saved outputs with the reference `sacrebleu` library and got the same values. And before merging, evalscope's maintainer reran both tasks end to end and recomputed chrF from the saved predictions.

The offset has a likely cause, which is the first unstated detail.

## Unstated detail 1: which example the model sees

Each prompt starts with one worked example: an instruction, a sentence, and its translation. Then comes the test sentence. The paper says the example is drawn at random from the development set. It doesn't say with which seed, or whether it changes per question.

A random example means two runs of the same model see different prompts. I fixed the example to the first development sentence of the same language and direction, so every model sees exactly the same prompt. That is reproducible, but it is not literally what the paper did, and a consistent few-point gap is the kind of difference a different example produces. I state this in the benchmark's documentation rather than claim exact parity.

## Unstated detail 2: chat models misread the prompt

The paper also evaluates Gemma-7B-IT, an instruction-tuned chat model. Most harnesses, evalscope included, send a chat model its prompt as a chat message, wrapped in the model's chat template. That is the right default for modern chat models. Here it broke the task.

Gemma got the whole prompt, example included, as one user message, and answered like this:

```
Sure, here is the translation:

**To Hindi:** In London, about 200 people protested outside some major copyright holders' offices.

**Output:** लंदन में, लगभग 200 लोगों ने ...
```

That English sentence is the **worked example**, not the test sentence. Every answer I looked at did the same. The model treated the first sentence it saw as the task. Scored on the first line, as the paper's format implies, English → Hindi came out at **0.1**, against the paper's 35.7.

Sending the same text as a raw prompt, the way a base model reads it, fixed the behaviour. Gemma then answered after `Output:` like BLOOMZ does. But its scores no longer matched the paper in the other direction: on English XQuAD-IN it scored 79.8 against the paper's 45.7. The paper doesn't say how Gemma was prompted, and neither form reproduces it, so I compare only against BLOOMZ, which has no chat template and reproduces cleanly.

The lesson for anyone using few-shot benchmarks with chat models: **read a few raw outputs before trusting the score.** A score of 0.1 at least looks broken. A model that translates the example *well* would score in the 20s and look merely weak.

## Unstated detail 3: what counts as the same answer

The QA tasks use "SQuAD-style Token-F1": split the answer and the reference into words and count the overlap. Before splitting, SQuAD's original script lowercases the text, removes English articles, and removes punctuation, but only ASCII punctuation.

That matters for Indian scripts. In XorQA-IN, 54% of Haryanvi reference answers, 75% of Garhwali and 67% of Malvi end with the danda `।`, the Devanagari full stop. Under the original rule, the danda stays attached to the last word. A model that answers `पोर्टलैंड` against the reference `पोर्टलैंड।` scores **zero**.

MLQA's multilingual version of the script removes all Unicode punctuation, which looks like the obvious fix. To decide, I asked the maintainers and ran the experiment. I scored the same BLOOMZ outputs both ways and compared with the paper:

| XorQA-IN, BLOOMZ-7B | SQuAD rule | MLQA rule | paper |
|---|---:|---:|---:|
| Haryanvi (54% of answers end in `।`) | **10.6** | 16.0 | **10.2** |
| Garhwali | 12.3 | 13.0 | 9.5 |
| Hindi | 20.2 | 20.4 | 16.5 |
| Hindi question, English answer | 72.2 | 72.2 | 66.1 |

On Haryanvi the original rule lands right at the paper's number, while the multilingual rule adds 5.4 points, entirely from the danda. So the paper almost certainly used the original rule. The fairer rule would make the numbers incomparable with every published result.

I proposed keeping the paper's rule as the default and offering the multilingual one as an option, documented as fairer but not comparable. That decision is with the maintainers.

## What checking every row found

The same week I added Cohere's Global-MMLU, MMLU translated into 42 languages, also merged ([evalscope #2235](https://github.com/modelscope/evalscope/pull/2235)). Loading all 598,963 questions through the adapter, rather than a sample, found four problems in the released data:

- **39 questions lost an option in translation**, mostly in Amharic, Hindi and Vietnamese. In 12 of them, the missing option is the correct answer.
- **One Burmese question has no question text.**
- **The Hungarian rows name their subject in Hungarian** (`csillagászat` for astronomy). That would have broken choosing examples from the same subject.
- **Welsh has no development split** to draw examples from.

Each is now handled and documented, with a test: the lost options are kept and shown empty, as the reference lm-evaluation-harness does, the empty question is skipped, examples are matched on the English subject in each row's ID, and Welsh runs zero-shot. None of them would have crashed anything. They would have quietly shifted a score or failed one language halfway through a long run.

## What I'd check before trusting a reimplemented benchmark

- **Compare against at least one published number, on the full test set.** A sample of 50 can't separate a 3-point offset from a bug.
- **Read raw model outputs, not just scores.** Chat templates, preambles and answers to the wrong question all produce plausible-looking scores.
- **Ask what the paper didn't say.** Example selection, prompt wrapping and answer cleanup are rarely written down and each one moves scores.
- **Load every row.** Released benchmarks have holes, and translated ones have more.

## Method and limits

- **Models:** BLOOMZ-7B and Gemma-7B-IT, in fp16 on two Kaggle T4s, with greedy decoding and one-shot prompts. Each subset used its full test set: 1,012 FLORES-IN sentences and 520 to 1,190 QA questions.
- **Coverage:** I reproduced 4 of the 58 FLORES-IN subsets and 13 of the QA subsets, chosen to include a high-resource language, a low-resource script, and the languages where punctuation matters. The rest are validated on data and scoring, not against the paper.
- **The offset:** I attribute the consistent 2 to 5 point gap to the fixed example, but haven't proven it by trying the paper's random draws.
- **Dates:** results reflect evalscope, the models and the datasets as of late November 2026.

## Status

| What | Status |
|---|---|
| [evalscope #2220](https://github.com/modelscope/evalscope/pull/2220): FLORES-IN and CrossSum-IN | merged |
| [evalscope #2235](https://github.com/modelscope/evalscope/pull/2235): Global-MMLU and Global-MMLU-Lite | merged |
| [evalscope #2194](https://github.com/modelscope/evalscope/issues/2194): XQuAD-IN and XorQA-IN scoring rule | waiting on maintainers |
