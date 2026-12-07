---
title: "The P-256 seed came from a clock. I checked."
description: "Reproducing the public P-256 curve seed with a 1997 timestamp and two C library calls."
published: "2026-12-07"
titleformat: prose
tags: [cryptography, c, verification]
---

I asked Codex to see if a C library could spit out the exact 20 bytes printed in the P-256 standard. We fed it a timestamp from August 1997. Candidate 1,842 matched every byte. The candidate right before it was different. [SEC 2, §2.7.2](https://www.secg.org/SEC2-Ver-1.0.pdf#page=22)

Anthropic found the recipe, and Filippo Valsorda checked it independently in Go. The input is Unix timestamp `871696354`, or August 16, 1997 at 01:52:34 UTC. Pass it to `srand48()`, then take the top eight bits from each `lrand48()` return value. The first 20 bytes are candidate 1, the next 20 are candidate 2, and so on. [Anthropic’s research](https://www.anthropic.com/research/ecdsa-curve-origins) · [Valsorda’s Go reproduction](https://words.filippo.io/seeds-solved/)

Codex first reproduced the seed with a JavaScript implementation of the generator. I asked for the verifier in C, so the published version calls the system C library directly. Here’s what it printed.

```text
Candidate 1841     e5df50dd797f1c951c06f58ff57146b4d91f9517
Candidate 1842     c49d360886e704936a6678e1139d26b7819f7e90
SEC 2 seed         c49d360886e704936a6678e1139d26b7819f7e90
PASS: candidate 1842 matches, candidate 1841 differs
```

Those bytes are a public input to the curve’s parameter generation. The match checks the published timestamp and candidate number. How the original designers chose which candidate to keep, and how secure ECDSA is, are questions this byte comparison can’t settle.

The C verifier takes a single compiler command and runs offline. [Code and run instructions](https://github.com/Obscuretone/p256-seed-verification)
