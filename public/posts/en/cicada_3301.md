---
title: "I asked Codex to solve Cicada 3301"
description: "Twelve emails, 80,845,440 ways to read a book in a circle, and a test you can run yourself. An ongoing account of our work on Liber Primus."
published: "2026-12-15"
titleformat: prose
postgraph: false
tags: [cryptography, puzzles, python, codex]
---

I asked Codex to solve Cicada 3301. I also asked it to email me every time it found something new it could prove.

Twelve emails later, we’d deciphered exactly zero new pages.

The latest email was about a space at the end of a book. I’d asked if we’d tried reading it in a circle.

## December 15, 2026

The book is *Liber Primus*. It’s written in runes, and it’s part of a series of puzzles published under the name Cicada 3301. Of the [58 pages released in the second set](https://www.cicadasolvers.com/quickstart/), the last two have known readings. That leaves pages 0 through 55.

The [last page](https://github.com/relikd/LiberPrayground/blob/main/pages/p57_parable.jpg) tells us to shed our circumferences and find the divinity within. There’s a reason to take those two words seriously.

Solvers had already used [two keys](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/MASTER_TRACKER.md) to read earlier passages. One is `DIVINITY`. The alphabet uses the same rune for U and V, so it comes out as `DIUINITY`. Take the S off `CIRCUMFERENCES` and replace every C with F. You get `FIRFUMFERENFE`, the other key. Both words also turn up together earlier in the book.

So I wondered how literally we should take “circumferences.”

## A very short book

Write `WE MUST SHED` around a circle. Use ordinary English letters for this example and leave a space after SHED. That gives us 13 positions. Start at W and move forward five places at a time. You’ll visit every position once before you get back to W.

![Two rings spelling WE MUST SHED. A jump of five puts all three spaces together after WSE.](/images/cicada-3301/five-steps.svg)

The orange dots are spaces. Number the positions from zero and the spaces are at 2, 7 and 12. Five apart. You could start reading anywhere you like and you’d still have at least two spaces together.

Now try that with the 12,956 runes in the unsolved pages. We joined words split across lines and put one space between each pair of words. We left out the numbers and the grid. [Wulfic’s transcription](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) and [relikd’s](https://github.com/relikd/LiberPrayground/tree/main/pages) agreed on all 2,896 words.

We let the jump size change. You could jump five, then seven, then three, and repeat. The rule had to cover every position once, including the spaces, and follow the same pattern on the jump back home. Reading forwards or backwards from a different starting point hardly counts. What’s the shortest pattern that changes the order and still keeps the spaces apart?

**With a space after the last word, the shortest pattern takes 1,321 jumps. Without it, just 121.**

That one space changes which patterns can fit around the circle. With it, we have 15,852 positions. The length of the shortest repeating pattern has to divide 15,852 exactly. Every divisor below 1,321 divides 12. Without it, we have 15,851 positions and every divisor below 121 divides 11.

Take the 12-jump case. Every 12 jumps you’ve moved the same total distance. To visit every position once, the first jump in each block has to leave from every position in one group, say 0, 12, 24 and so on, in some order. The next jump covers a different group. The [space checker](/downloads/cicada-3301/gap-period-verifier.txt) tries every jump in each group. Anything other than moving one place forwards or backwards either revisits a position or puts spaces together. Switching direction takes you straight back to a position you’ve already visited. The same argument works for 11.

The program also builds examples at both limits. They’re gibberish with excellent spacing.

## What if the spaces stay put?

There are 83 one-rune words on those pages. In the solved material, all 27 one-rune words read as A or I. Suppose that holds here too.

Keep the printed word lengths, put just the runes on a circle and pick a fixed jump. There are 6,240 jumps that visit every rune exactly once. With 12,956 places to start, that gives us 80,845,440 readings.

For each reading we let the two most common symbols in the one-rune slots stand for A and I. That gives a single substitution alphabet every possible advantage. **The best reading gets 27 of 83.** Only one does that well. Start at position 12,762 and jump 4,375 each time, counting from zero.

We could turn that result back into the original 12,956 runes perfectly. We’d still have 56 one-letter words to explain. Re-encrypting it proved we could undo the shuffle. It told us nothing about whether the result made sense.

## Back to the parable

There’s a two-rune word on that last page that reads as THE. TH is one rune, the third in the alphabet. E is the nineteenth. If you alternate jumps of 3 and 19, you get all the way around the unsolved text without missing a rune.

The rune alphabet also assigns each rune a prime number. That gave us two other pairs to try, 59 and 7 from TO, and 19 and 67 from WE. For each pair we tried both directions, either jump first and every starting point. We tested the two keywords and the [prime-minus-one rule from page 56](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/MASTER_TRACKER.md). We also checked both ways of handling F, which sometimes passes through unchanged without advancing the key.

None of the 932,832 settings made all 83 one-rune words A or I. The same program picked up all 72 examples we’d planted to make sure it could find a working route.

That still leaves room for a different key, a rule that starts over on each page, or a completely different interpretation of the parable. I’ll add dated updates here as we get results worth checking.

## Run the checks

Save [Wulfic’s transcription](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) as `liber_primus_master.txt` alongside the [parable checker](/downloads/cicada-3301/parable-check.txt), [space checker](/downloads/cicada-3301/gap-period-verifier.txt) and [fixed-jump checker](/downloads/cicada-3301/circle-verifier.txt). They’re plain text. Each checks the file’s fingerprint before it uses the data.

```sh
python3 -B parable-check.txt
python3 -B gap-period-verifier.txt
python3 -B circle-verifier.txt
```

Use Python 3.10 or newer. The first check re-encrypts 2,977 runes from the known readings before it tries the alternating jumps. The last one checks the best fixed jump and an example with the fewest distinct one-rune symbols. To repeat the full count two ways, you’ll also need a C++17 compiler named `c++`.

```sh
python3 -B circle-verifier.txt --full
```
