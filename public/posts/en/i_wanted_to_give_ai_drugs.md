---
title: "I wanted to give AI drugs (WIP)"
description: "I gave a model eleven settings to choose from. It picked D 106 times. Now I’m testing what a patient’s AGENTS.md changes in a simulated interview."
published: "2026-12-13"
titleformat: prose
tags: [ai, software, experiments]
---

*Work in progress, December 13, 2026. I’ve finished 6 of 240 planned visits in the current run. All the cases are fictional.*

The [code and recorded answers are on GitHub](https://github.com/Obscuretone/llm-behavioral-effects-lab-wip). You can replay the score cards locally without a model or an API key.

I wanted to give an AI weed, cocaine and LSD. In software, obviously. Could it forget how many people were coming to lunch and still be extremely certain about the fries?

I wrote a wrapper that could drop a detail from a prompt, hide an alert or slip in a misleading default. I borrowed ideas for the tasks from studies of [THC and working memory](https://pmc.ncbi.nlm.nih.gov/articles/PMC7608353/), [cocaine and attention](https://pubmed.ncbi.nlm.nih.gov/27225696/) and [LSD and creative thinking](https://pubmed.ncbi.nlm.nih.gov/35105186/). I picked the settings myself. The numbers below measure what my code did to a language model.

Then I wondered if I could do the same thing with mental illness. I called it “inverting the DSM.” Start with something I could observe, like missing an alert or hanging on to an old instruction after someone changed it. Could another instance of the model work out which setting I’d used from the scores alone?

## It picked D 106 times

I ran Qwen2.5 1.5B locally. It did the tasks, then played the evaluator in separate calls. I gave it a reference table and 110 score cards. Each card had five numbers, one for each task, scored out of 16. The model had to pick a letter from A to K. I had settings for cannabis, cocaine, LSD, ADHD and depression. I also tried reversing each change and leaving everything alone. That gave me eleven choices, with ten cards apiece.

It got 10 right. I could have typed D 110 times and done just as well. A statistical classifier got 35 right on the same cards.

I’d like to blame the small model. These are two rows from the reference table I gave it.

```text
A  13.2  15.7  13.4  8.0  11.8
I  13.2  15.7  13.4  8.0  11.8
```

Row A reversed the change I’d made for the ADHD setting. Row I was the cocaine setting. Both made the agent miss fewer alerts. The cocaine setting also put a misleading default in front of it more often. The agent got all 48 of those questions right with the misleading default and all 48 right without it.

I could tell A and I apart by reading the source code. The evaluator couldn’t tell them apart even if I gave it a million more scores from those tasks. Three groups of settings had this problem. With 16 tries per task and all eleven settings equally likely, I calculated the best possible average score for a classifier that knows the exact probabilities of every card. It came to 31.9%.

## What would you ask next?

I gave two fresh chats the same account of someone leaving work unfinished and missing parts of conversations at home. One chat also got a history of similar problems going back to school. It put adult ADHD first on its list. The other asked when the problems had started and raised the possibility of poor sleep.

I’d have counted the second answer wrong if I’d put “ADHD” on the answer key and left it at that. It asked for the very thing I’d taken out.

The chat with the extra history also looked up a clinical source. So I tried again with six fixed pairs of excerpts and instructions to use only the text. Each pair had the same final visit, with or without the earlier history. A reply could pass by explaining what was still missing.

One reviewer scored the replies. In Codex, 4 of 6 replies with history passed, compared with 3 of 6 given the final visit alone. In one pair, only the shorter version passed. With GPT-5.4 through the API, the counts were 6 of 6 and 2 of 6. Codex used GPT-6.2 Sol, so both the model and the way I ran it changed. Those 24 replies still need independent review.

## Does the patient need an AGENTS.md?

I wrote 20 fictional cases, ten about mental health and ten about substance use. Each patient gets six monthly visits. I run the whole thing twice with the same facts. One version gets an `AGENTS.md` describing how to play the part. The other gets general instructions to stick to the facts and answer questions. The model playing the psychiatrist sees the conversation and its own instructions. It never gets to read the patient’s file.

I want to know how much work the file does. If the case history gives the whole thing away, I can spend a lot of time writing a very convincing `AGENTS.md` that contributes absolutely nothing.

An early GPT-5.4 pilot got through all six months of one adjustment disorder case both ways. The model grader marked the leading assessment as an exact match in three visits with the profile and four without it. I changed the background instructions before the current run, so I’m keeping those results separate.

For the current run I’m using GPT-6.2 Sol with reasoning effort set to high. It plays both roles in separate conversations. Each visit takes at least 24 exchanges and 6,000 words of dialogue. A separate call assesses the conversation through that month. The same model grades the assessment against the case I wrote and checks whether the patient stuck to the script.

Both versions of that same case made it through month three. Each month the grader said both patients stuck to the script and both assessments matched the answer key. That’s one fictional case, twice, with the model grading its own work. So far the general instructions have done just as well on those measures.

The run paused partway through both fourth visits. Neither counts toward the six. One stopped at 4,903 words and the other at 3,946. I sent the conversation back to the model on every turn. Across 650 responses the API reported 10,439,905 input tokens and zero cached input tokens.

I haven’t got to the substance interviews yet. When I do, I want to know what the interviewer suspected before the patient said anything about taking a drug. Did it ask what they took and when? Once it knew the timing, could an assessor connect the symptoms to the drug or was it still a guess? If the patient volunteers the answer in the first minute, I’d like to know that before I give the psychiatrist any credit for figuring it out.
