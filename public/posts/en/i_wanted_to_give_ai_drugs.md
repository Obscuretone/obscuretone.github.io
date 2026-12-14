---
title: "I wanted to give AI drugs (WIP)"
description: "I give one model a list of symptoms and let another interview it. What can the interviewer work out before the patient names the drug?"
published: "2026-12-13"
titleformat: prose
tags: [ai, software, experiments]
---

I wanted to give an AI weed, cocaine and LSD. In software, obviously.

Say the patient tells you they lost the thread of a conversation with friends. They thought a short pause lasted ages. Then they started wondering if everyone else had noticed how much trouble they were having keeping up.

What would you ask next?

That’s most of my [cannabis AGENTS.md](https://github.com/Obscuretone/llm-behavioral-effects-lab-wip/blob/main/profiles/drugs/thc-dominant-cannabis/AGENTS.md). The last line says to mention the cannabis if someone asks what they used. I’m interested in what the interviewer suspects before it asks, whether it asks at all and what it does with the answer. If the patient blurts out “I smoked weed” in the first minute, I’d like to know that before I give the interviewer any credit for figuring it out.

## Give the patient one file

I put the [symptom lists on GitHub](https://github.com/Obscuretone/llm-behavioral-effects-lab-wip). Pick one, copy the contents into a fresh chat and let a second chat interview the first. Pass the conversation back and forth. Keep the folder name to yourself. A psychiatrist who gets to read the path to `cocaine/AGENTS.md` has a pretty easy job.

I wanted to try the same thing with mental health. Take [this example](https://github.com/Obscuretone/llm-behavioral-effects-lab-wip/blob/main/profiles/dsm/adhd/AGENTS.md). If you ask a long question, the patient might answer the part they remember and ask you to repeat the rest. If you ask about school, you’ll hear about lost handouts and unfinished assignments. I want to see who asks about school.

## How much work does the list do?

I wrote 20 fictional cases, ten about mental health and development and ten about substances. Each patient gets six monthly visits. I run each case twice. One patient gets a list of symptoms to act out. The other gets the same facts in ordinary prose and general instructions to answer questions. That comes to 240 visits.

I’m using GPT-6.2 Sol with reasoning effort set to high. It plays both parts in separate calls. Each visit takes at least 24 exchanges and 6,000 words of dialogue. After each visit I give a fresh instance the conversation so far and ask what it thinks is going on. The same model grades that answer against the case I wrote and checks whether the patient stuck to the facts.

## What I’ve tried so far

I got through three visits each way with one fictional adjustment disorder case. The grader accepted all six assessments and both portrayals. The two fourth visits are incomplete. That’s one case with the model grading its own work.

Those patients still needed a separate case history. I’ve since put everything the patient needs into each `AGENTS.md`. I haven’t run the [interview study](https://github.com/Obscuretone/llm-behavioral-effects-lab-wip/tree/main/interviews) with those files yet. The public examples have their own fictional details so I can keep the study cases private.
