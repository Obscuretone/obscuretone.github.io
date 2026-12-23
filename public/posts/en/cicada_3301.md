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

## December 15, 2026, later that morning

We got all 83 one-rune words to read as A or I. Here are the first four words of the result.

```text
SIAXOETIAJ JHNINGT THUTHAE EAINGOE
```

To try reading the book from the outside in, Codex took the first and last runes of each word or line, then the next pair, and so on. That worked on examples scrambled that way. Nothing readable came out of the book.

Then we let the program rearrange each of the 594 lines however it liked. Every rune had to stay on its own line. The spaces stayed put. Each key started at the beginning and ran straight through pages 0 to 55. We used the F rule from the solved passages. A plaintext F gets copied unchanged and the key stays where it was. Call that a pause.

With `FIRFUMFERENFE`, the program needed just **10 pauses** to produce the nonsense above. It left 12,097 of the 12,956 rune positions unchanged. All 83 one-rune words passed, and reversing the procedure restored the source exactly.

The minimum was **26 pauses** with `DIVINITY` and **20** with the prime-minus-one rule. Each key got its own rearrangement.

### Why even one pause matters

Take `DIVINITY`. The first one-rune word is at position 176, counting from zero. With no pauses, the key has come back to D, a shift of 23. To get A or I, we’d need a rune worth 18 or 4. Neither appears anywhere on that line.

Pause once before that word and the key is still on Y, a shift of 26. Now a 7 will give us I. There’s one nine places to the right.

![Two swaps in one line put F at position 173 and the rune worth 7 at position 176, which now decodes to I.](/images/cicada-3301/first-pause.svg)

We can put a lower limit on the number of pauses without picking a single rearrangement. At each one-rune word, ask whether any rune on that line could work. If none can, increase the pause count until one can. The count can never go down. We’re even letting two words claim the same rune for now.

The [line checker](/downloads/cicada-3301/line-permutation-check.txt) then builds an actual rearrangement for each key, using each rune exactly once. All three reach their lower limits. A separate check worked backwards from the last line using [relikd’s transcription](https://github.com/relikd/LiberPrayground/tree/main/pages) and got the same numbers.

The program picked the swaps after seeing where the one-rune words were. The test I care about now is whether a rule picked on one part of the book can predict a passage we held back.

## December 15, 2026, the last jump

The line trick didn’t hold up. When we made Codex learn a rearrangement from earlier lines and use it on later ones of the same length, the result still read like the sample above.

Look at the quotation that starts on the ninth line of [page 40](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/40.jpg) and the one on the third line of [page 53](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/53.jpg). Both have 14 words. Count the runes in the first five words of each and you get 5, 7, 2, 3, 4. The sixth words are different lengths.

Suppose those first five words say exactly the same thing, spelled the same way. We don’t know that they do. What would it tell us about the key?

[Other solvers have counted](https://github.com/Leo-Y-Zhang/LiberPrimusAnalysis/blob/main/docs/REPORT.md) just 86 places in the unsolved text where a rune repeats immediately. That’s out of 12,955 chances. One idea is that the message is in how far you move around the alphabet from one rune to the next. A repeat would mean you stayed put. That leaves 28 different ways to move.

Put those 28 jumps on a wheel in any order you like. Number the slots 0 through 27. To read a rune, find the jump on the wheel and move back by the amount the key tells you. Each slot stands for a different plaintext rune. Keep the same wheel for both pages.

Now try an idea from page 56. Subtract one from an odd prime and you get an even number. On a wheel with 28 slots, an even shift takes you from even to even or odd to odd. Draw a line down a sheet of paper. Put the jumps in even slots on one side and the ones in odd slots on the other. Each side has room for 14 jumps.

The first two runes in the quote on page 40 are numbered 0 and 23. That’s a jump of 23. On page 53 they’re 28 and 14. Going forward and wrapping around the 29-rune alphabet gives us a jump of 15. If the second rune decodes the same way on both pages, 23 and 15 have to go on the same side of the line. Two jumps later we get 24 paired with 15. Now all three belong together.

We kept going across the spaces and line breaks. After 20 runes there were still six ways to divide up the jumps.

![At rune 21, the jump of 7 on page 40 pairs with 26 on page 53. That joins groups of 4 and 13. Each side holds only 14.](/images/cicada-3301/last-jump.svg)

**Rune 21 kills all six.** The last jump on page 40 is 7. It’s already tied to three other jumps. On page 53 it’s 26, tied to twelve others. That puts 17 jumps on the same side.

What if the two passages differ by a single rune? We dropped one comparison at a time. The only places where that helped were rune 21, the end of the fifth word, and rune 13, the start of the third.

The [checker](/downloads/cicada-3301/jump-check.txt) counts the splits by keeping linked jumps together. A second program tried all 20,058,300 splits using [relikd’s transcription](https://github.com/relikd/LiberPrayground/blob/main/pages/p40-53.txt). Both found 16 ways through if you skip rune 13 and six if you skip rune 21.

That rules out an all-even key on this wheel **if the two openings match**. The actual page 56 cipher works on 29 runes, and its first shift, 2 minus 1, is odd. We still don’t know what either quotation says.

## December 15, 2026, the last rune on line 12

Go to the end of line 12 on [page 10](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/10.jpg). There’s a little vertical stroke, ᛁ. It’s a whole word.

I wanted to know how much of the prime trick from page 56 we could keep if we’d got the alphabet completely wrong.

Give each of the 29 plaintext runes a slot on a wheel. Start at the slot for the letter you want to write. Take the next prime, subtract one and move that many places. Write down the symbol printed on the rim where you land.

You can put the letters in any order. You can shuffle the symbols on the rim separately. You can even cut the wheel up into several smaller wheels. Keep that arrangement for all 56 unsolved pages.

Each section can start anywhere in the first 12,956 primes. I picked that limit because we have 12,956 unsolved runes. Keep the printed order and use one prime per rune, including the red ones. Skip the spaces, punctuation, numbers and grid. **No pauses**, even for F. That last bit is a departure from page 56.

We’ve been assuming that a word written with one rune has to be A or I. This time we allowed a third letter too. Pick any three you like.

Set aside the two one-rune words in red. The other 81 use **28 different symbols**. That’s a lot of ground to cover from three starting slots.

Take a wheel with an even number of slots. By the time we hit the first one-rune word in any section, we’re well past the prime 2. Every move is even. A letter in an even slot can never give us a symbol in an odd slot. On a wheel with 15 slots, the primes have to dodge multiples of both 3 and 5. That leaves only eight places a single letter can reach.

We tried every way to divide 29 slots among the wheels. We threw out any arrangement where the three letters couldn’t possibly reach 28 symbols. That left 148 layouts, counting rotations of the same wheel once. We still hadn’t decided what to print on the rim.

Start on page 15 just after the nine-rune caption and read through page 22. The 18 one-rune words there left 176 combinations of layout and starting prime. Give pages 40 through 55 their own starting prime and we’re down to two combinations. Both use one wheel of 29 slots.

Now go back to pages 8 through 14. After five one-rune words, each combination had just one possible starting offset left, even if we let different symbols claim the same slot. An offset of zero means start at 2, the first prime. Then we hit that little stroke on page 10.

![The first layout needs slot 12 but allows only 0, 5 or 7. The second needs slot 8 but allows only 0, 22 or 26.](/images/cicada-3301/prime-wheel.svg)

You can do the last step of the first case by hand. Our three letters start at 0, 2 and 24. The prime here is 56,527. Subtract one and you get 56,526, which is 1,949 trips around the wheel plus five slots. Add five to each starting point and wrap around. You land at 5, 7 or 0.

The other two sections had already forced us to put ᛁ at 12.

The [checker](/downloads/cicada-3301/prime-wheel-check.txt) works through both cases. We also tried filling in the rest of the alphabet for the two sections that did fit. On six examples we made up, the program recovered 9,294 of the 9,300 runes we’d hidden in longer words. On page 22 we got `CEAAIAX FAEX CSST`.

We still can’t read that little stroke. I’m curious how many times the key would have to pause to make this work.

## December 15, 2026, what if we let F pause?

That same little stroke got us again.

This time we let every printed F go either way. Copy it and leave the prime alone, or treat it like any other rune. We also asked the wheel to do one more thing. It had to give us the [known reading of page 56](https://github.com/relikd/LiberPrayground/blob/main/pages/solved_p56_an_end.txt).

[Other solvers have tried letting F pause](https://cicadanotebook.com/sessions/86.html). What I wanted to know was how much freedom we’d still have to shuffle the two alphabets.

### Working backwards from a page we can read

Take two I’s on [page 56](https://github.com/relikd/LiberPrayground/blob/main/pages/p56_an_end.txt). Count from zero, leaving out the hash. At positions 6 and 63 the same letter goes in and the same symbol comes out. The two shifts have to differ by a whole number of trips around the wheel.

How big a wheel? Draw a dot for each plaintext letter on the left of a sheet of paper and one for each printed symbol on the right. Connect each letter to the symbol it produced. Set aside the one place where F went in and F came out. You can still follow the lines from any printed symbol to all 28 others. They have to be on the same wheel.

If we pause at that F and start with the prime 2, the primes for those two I’s are 17 and 307. The difference is 290. Ten trips around.

We tried the first 12,956 starting primes again. Four pairs like that leave just one choice of starting point and pause on page 56. Start at 2 and pause at position 56. Now write the shift on each connecting line. Once you number one dot, you can follow the lines to number all 29 printed symbols and 21 plaintext letters, including A and I.

### Back to page 10

Start fresh on page 8. Give it any of those 12,956 starting primes. After the first five one-rune words have all come out as A or I, only three places in the prime list are possible. There’s just one printed F between us and the sixth word.

![Pausing at F gives slots 22, 15 or 20. Advancing gives 18, 16 or 16. A needs 24 and I needs 10.](/images/cicada-3301/sixth-word.svg)

There’s a good reason to keep mentioning the limit on starting primes. **Offset 51,102 works** for those six words. It’s the first one that does.

### How many letters would we need?

Back inside the original range, let each section pick its own starting prime. Forget A and I for a minute. Pick any four letters that could stand on their own.

There are 23,751 ways to pick four slots. The 18 one-rune words from just after the caption on page 15 through page 22 leave six choices. None works on pages 27 through 33.

**Five is enough.** With A, I, U, G and E, we got all 83 one-rune words to fit, including both red ones. We could reverse every step and get the original 12,956 runes back.

Here’s how that reading starts on page 0.

`BHFHUHII MLGOX CHEAT HNE`

Of course the one word I can read is CHEAT.

The [page 56 checker](/downloads/cicada-3301/page-56-check.txt) prints every starting point and pause in that example. The minimum of five depends on using the same wheel and alphabets as page 56, the printed order, the section breaks and the starting range. The example leaves the longer words free to say whatever they like.

## December 15, 2026, hiding the last three words

There’s a fairly obvious problem with asking Codex to read page 56. It knows how page 56 ends.

So we gave a [short Python program](/downloads/cicada-3301/last-word-check.txt) the first 75 runes of the published answer, up to and including SEEC. The last ten runes it gets are the ones printed in the book.

`ᚱᚷᛡ ᛝᚱᛒ ᚫᚾᚢᛋ`

[People have been able to read this page since 2014](https://cicadanotebook.com/sessions/119.html). [Cicada Notebook tried hiding the text after the hash](https://cicadanotebook.com/sessions/257.html). I wanted to see how much of the cipher itself we could take away and still get a word back.

Shuffle both alphabets again. Take a prime, subtract one and divide by 29. Use the remainder to look up how many places to move on the wheel. This time the program starts with a blank lookup table. A remainder of 14 could tell us to move five places. So could a remainder of 3.

We tried a million starting primes. In the part we can read, there are four places where the same rune went in and came out. At each one we let the program either use a prime or copy the rune and pause.

Here’s one way to catch a bad guess. Suppose we have two places with the same remainder and the same printed rune. The wheel has to move the same distance both times and land in the same place. If the known letters at those two places differ, we can throw that guess out.

That test and its reverse cut 16 million guesses down to 1,478. The program then filled in the tables, keeping each letter in its own slot. It found 16 ways to do it, counting equivalent ways of numbering the slots once and leaving unused letters blank.

All 16 start at the prime 2 and pause once, at the F in OF. There’s no printed F in the last ten runes, so we kept the primes moving.

![The two uncertain letters give eight possible endings. All sixteen tables read the last four runes as PAGE. One table reads OUT THIS PAGE.](/images/cicada-3301/last-word.svg)

PAGE occurs earlier in the answer we supplied. The first time it’s written `ᛞᚾᚣᛄ`. The second time it’s `ᚫᚾᚢᛋ`. Only the second rune matches.

You can check that A by hand. Count from zero and skip the hash. The rune ᚾ at position 31 stands for A. The prime there is 131. At position 82 we get ᚾ again, this time with the prime 421. Subtract one from each and both leave a remainder of 14. Whatever we wrote in box 14, the second ᚾ has to be A too.

**All 16 tables give us PAGE.** If we require the 29 boxes to hold 29 different shifts, just one table survives. It gives us `OUT THIS PAGE`.

I was hoping the numbers on pages 49 through 51 might tell us which box to use elsewhere in the book. We tried 30 ways to read the grid and let each long section choose its own table, advancing once per rune. On eight examples we made up, the program read all 3,865 runes we’d held back. It still couldn’t read the book.

## December 15, 2026, three in a row

We got all 83 one-rune words to come out as A or I, in the order they’re printed in the book.

Here are the first five words on page 0.

`WMPEJLML XIMNC UMIAEO YNJ XIAR`

I wanted to know how much freedom we’d given the program to get those 83 words right. It turns out we can put a price on the apostrophe on [page 21](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/21.jpg).

### What does a space cost?

Suppose a space uses up a prime. The next letter gets the prime after that. Or maybe a space uses up two primes, and a group of four dots uses up four. We tried every cost from 0 through 28 for each of those two marks. Other kinds of marks can cost more. Each kind of mark costs the same wherever it appears. We keep counting across line and page breaks.

Each section gets its own place to start. Its first one-rune word has to land on one of the first million primes, counting from zero. A printed F can still pass through without using a prime. Otherwise each rune takes one prime. We ignore the numbers in the grid.

Number the runes from 0 to 28 in Gematria Primus order. Multiply the printed number by any fixed number from 1 through 28, subtract the prime minus one and take the remainder modulo 29. That tells us which slot to read. We can put A and I in any two slots, as long as we leave them there for the whole book.

### The thirtieth word

Start just after the nine-rune caption on page 15. The first 15 one-rune words leave 117 ways to pick the two costs, the multiplier and the pair of slots. Try those same choices on the 12 one-rune words in the section starting on page 27. Two survive. In both stretches, the only marks between the words we checked are spaces and groups of four dots.

That’s 27 words. Now go back for the last three in the earlier section. On the way to the first of those there’s a group of three dots at the start of a line on [page 20](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/20.jpg) and that apostrophe on page 21.

One choice gets us to 29 words if those two marks use up 31 primes between them. Then we hit ᚾ on page 21. Depending on what we do with the intervening F, we get prime 9,819,959 or 9,819,961. Those give us slots 4 and 2. We need 11 or 13.

We counted up from zero again, this time insisting on all 30 words. The first choice works at **400** extra steps. The second takes **642**. Even in the cheaper case, one of those two marks has to cost at least 200 steps.

We tried 200 for each. A space costs 12, four dots cost 11, ten dots cost 43 and thirteen dots cost 6. Double quotes and digits cost nothing. Multiply by 27. Put I in slot 11 and A in slot 13.

That works for all 83 words. We even got all 12,956 printed runes back when we ran it in reverse. The [checker](/downloads/cicada-3301/thirty-check.txt) includes the differences between the punctuation in the text file and the [page images](https://github.com/krisyotam/cicada3301/tree/main/liber-primus/original-onion7).

### Could we fix the rest by moving the letters around?

Look at the third line of [page 27](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/27.jpg). With no mark costing more than 200, the only possible prime index for the first one-rune word in that section is 517,737. From there to the end of `ᛒᚷᚣᛗᛠᛒᚫ` there’s no F to pause on.

![The three highlighted runes have values 6, 26 and 19. All three give slot 10.](/images/cicada-3301/three-in-a-row.svg)

The checker swaps I with J and A with P. That puts J in slot 10 and gives us `GJJJSMEA`. Put any other letter there and you still have to read it three times in a row.

None of the 47 seven-rune words in the parts we can already read does that. I wouldn’t count even the A’s and I’s as deciphered.

## December 15, 2026, giving every mark the same limit

I let an apostrophe cost 200 primes and stopped a space at 28. What happens if they both get the same limit?

**The smallest limit that works is 42.** Keep everything else the same, including the million places to start at the first one-rune word in each section.

Allow up to 42 steps for any mark. The first 15 one-rune words in our test now leave 264 settings. Eight get through the next 12 words. Just one of those eight can account for all 30, and it needs the full 42 for a space. That rules out every smaller limit.

Four dots cost 41. Multiply by 28. Put I and A in slots 26 and 27. To get from 30 words to all 83, we gave ten dots a cost of 30 and thirteen dots a cost of 9. The other marks can cost nothing, including that apostrophe.

Page 0 now starts `THUMUINGFSW UCNDN THYWW PINGING NEP`.

### Two words we can check without reading them

[Cicada Notebook points out a pair of words](https://cicadanotebook.com/dec-10-repeats-evidence.html) near the top of page 27 that also close page 55.

`ᛞᛄᚢ ᛒᛖᛁ`

Suppose the two copies spell the same thing. The printed runes already match. The six shifts have to match too.

There’s one F between the pair on page 27 and the first one-rune word. Depending on whether we pause there, the pair starts at prime index 407,111 or 407,112. We looked for those six shifts everywhere the pair on page 55 could start. Each set turns up exactly once, right back at its own index.

Now count backwards from the pair on page 55 to the last one-rune word. There are 180 rune positions and 38 spaces to account for. Four of the runes are F, so we can pause anywhere from zero to four times.

![The last one-rune word would have to land in slot 26 or 27. Neither starting index allows it.](/images/cicada-3301/last-pair.svg)

If the two copies spell the same thing, we can throw out every key in this test with a limit of 42. The part we don’t know is whether Cicada meant those six runes to say the same thing twice.

## December 15, 2026, the word after A

We managed to get an elephant seal out of page 17.

`MIROUNGA` is the genus of the [northern elephant seal](https://www.fisheries.noaa.gov/species/northern-elephant-seal). I’m fairly confident we can leave the seals out of this.

[Cicada Notebook tried using the previous encrypted word](https://cicadanotebook.com/sessions/4.html) to decide how far to move the next one. I wondered what would happen if we used the word we’d just *deciphered* instead.

We hid the ends of eight sections and tried 156,162 settings on each. We also made up eight passages with the same word lengths. On those, the program read all 3,865 runes we’d held back at the ends. It even recovered both copies of YOU ARE that we’d put where the repeated words occur on pages 27 and 55. On the real pages, the model gave every ending a lower probability than a uniform random guess.

There’s a way to check one version of this idea without guessing a single key.

### Five words and two keys

Suppose every A starts the next word with the same key, and every I does the same with a second key. Each key can be as long as we like. We’ll even let a printed F pass through without using a letter of the key.

In the section just after the number square on page 15, five one-rune words are followed by a word at least seven runes long. Here they are in order.

1. [Page 16](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/16.jpg) · `ᛁ ᚣᚷᚠᛝᛡᛈᚷᛒ`
2. [Page 17](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/17.jpg) · `ᛠ ᚳᛖᚱᚦᚣᚩᚣ`
3. Page 17 · `ᚱ ᛞᛁᚢᚦᚻᛗᛡᚾ`
4. [Page 19](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/19.jpg) · `ᚹ ᚫᚻᚩᛄᚢᚱᚩᚣ`
5. Page 19 · `ᚦ ᛠᛝᛞᚾᛟᚷᚫ`

If two of the long words use the same key, subtract one from the other, rune by rune. The key cancels out. The differences between the words we can see must also be the differences between the words we’re looking for.

We tried a [list of 370,105 English words](https://github.com/dwyl/english-words/blob/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt) and added the book’s spelling of BELEIUE. We allowed several ways to write a word. For example, ING can take one, two or three runes. That gave us 69,416 seven-rune spellings and 84,602 eight-rune spellings.

**No two of the five long words could share an ordinary additive key.**

### Where the seal came from

Give each key its own multiplier from 1 to 28. Multiply each printed rune number by it before subtracting the key. Keep taking remainders modulo 29.

Word 1 can’t share a key with 3 or 4. So 3 and 4 have to go together. There are exactly two ways for that to happen.

![Multiplying by 10 and subtracting the same eight shifts gives MIROUNGA on page 17 and IMAGERIAL on page 19.](/images/cicada-3301/two-dictionary-words.svg)

Multiply by 19 instead, change the shifts and you get the same two words with the pages reversed.

Neither 2 nor 5 can join that pair with either multiplier. Both have to go with 1. Words 1 and 2 need a multiplier of 5, 9 or 28. Words 1 and 5 need 18.

That exhausts the two keys. It doesn’t exhaust English. A missing word or a different spelling could change the result. So could a key that remembers more than the previous word.

## December 15, 2026, the missing shift

Could we get a key back if we forgot what it was?

We took two words from [a koan people have already solved](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/MASTER_TRACKER.md).

`ᛞᛁᛉᚾᚢᛚᚠᚻᚱᚹᛈᛞᛡ`  
`ᛖᚩᛈᚢᛠᛁᛁᚻᛞ`

For each word, the program tried every spelling of the right length from the 370,105-word list. This time we left out the extra spelling of BELEIUE. Subtract a guess from the printed runes and you get the shifts that would make the guess work. If both words use the same repeating key, the shifts have to agree wherever the two words overlap.

We let each word start anywhere on the circle and go either way. A printed F could use a shift or pass through unchanged. We started with a circle of one letter and kept making it bigger.

The first fit came at 13. There was only one way to do it once we’d fixed where the first word started and which way it went.

![CIRCUMFERENCE supplies twelve shifts. EXPLAINED shares eight of them and supplies the missing zero.](/images/cicada-3301/missing-shift.svg)

The first word has 13 letters, but its F sat out. The E at the start of EXPLAINED gave us the missing zero. Zero is F in the key. Read from the third column and wrap around to get the familiar `FIRFUMFERENFE`.

At 14, we could put any of 29 letters in the extra space. We tried three more words from later in the passage. The 13-letter key gave us `STUDENT`, `STUDENTS` and `ENLIGHTENED`. Each had just one reading. All 29 longer keys missed all three.

### The trouble with THEORETICIANS

On pages 34 and 35 we got `CARPOPODITIC` and `THEORETICIANS` out of a 16-letter key.

There are 65 other words at least seven runes long in that section. The key didn’t give us a single dictionary match among them.

### How short could the key be?

On pages 40 through 55, six words have at least twelve runes left even if we let every F sit out. They’re on pages 40, 43, 46, 52, 52 again and 55. We checked them against [a second transcription](https://github.com/relikd/LiberPrayground/tree/main/pages).

Take twelve shifts. You can read a run of eight starting at position 1, 2, 3, 4 or 5. The first of the two words on page 52 has thirteen shifts, so it has room for six starts. That gives us **31 starts** across the six words.

Turn any backwards run around so we’re reading them all clockwise. What if two of those starts land on the same spot on the key? All eight shifts have to match.

We checked every spelling on the list, including every allowed choice for F. Within any one reading of a word, the runs were all different. Between words we couldn’t match a single run of eight, even backwards.

So a repeating key shared by those six words needs **at least 31 positions**. Even if we throw out any three words, the other three still need at least 15. That rules out both familiar keys for those three under these rules.

A different spelling, a break inside a word or a change in how the shifts work could change that count. We still haven’t read a new page.

### What happened to 377?

For a while we had a reason to look at a key 377 letters long.

Suppose every one-rune word stands for A or I. Run one repeating key through pages 0 to 55, moving one place for every rune. We tried lengths 1 to 464. Only 377 fit all 83 one-rune words.

Two longer words spoil it.

* Across pages 5 and 6, `ᛏᛉᚳᛏᚻᛞᛇ`
* On page 7, `ᛁᚳᛖᛏᛋᚹᛖᚾᛡᚣᛄᛗ`

Their first runes are 376 places apart. On a circle of 377, the seven shifts used for the first word come round again at the **second** rune of the longer word.

There are four Fs between the two starts. Let any of them sit out and the repeat moves further along the second word. Even with four pauses the seven shifts still fit, right up to the last rune.

![The seven shifts would have to repeat starting in column 2, 3, 4, 5 or 6. No pair of spellings fits any of the five alignments.](/images/cicada-3301/period-377.svg)

Subtract the printed numbers where the rows line up. The shifts cancel out. We tried 69,415 spellings of seven runes and 48,500 of twelve. No pair had the right differences. We can drop the assumption about A and I and still rule out 377.

We took that test to all 514 words with at least seven non-F runes. If two stretches of seven shifts can’t match, we know which pause counts between them are impossible. The counts have to add up. If we need at least two pauses before a particular word and three more after it, four Fs won’t do.

With one continuous additive key, the printed word breaks, optional F pauses and that word list, **every length from 1 through 935 fails**. We checked through 940. The test left 936 to 939 open and ruled out 940. We haven’t found a working key at any of those lengths.

## December 15, 2026, what about 3,301?

We left four lengths hanging. We tried them again and kept going to 3,301.

At 3,301 we found a way to place 291 pauses that passed every comparison of seven shifts. There were 28 pairs to check. Each pair could work on its own.

Then we tried six shifts on the same 514 words. We got 152 pairs to check, and 13 of them failed.

Here’s one. Count the first rune on page 0 as position zero.

* On page 0, the last six runes of `ᚾᛖᚹᛒᚪᛋᛟᛇᛁᛝᚢ` start at 28.
* On page 13, the first six runes of `ᛒᚷᛞᛉᛗᛒᛉᚳᛝᚦᚣᛞᚫᛠ` start at 3,405.

This particular arrangement puts 76 pauses between those two positions. That leaves exactly one full turn around the key. The last six runes of the first word would use the same shifts as the first six of the second. We’d missed the overlap because there’s no seventh rune left in the first word.

![With 76 pauses, the two groups of six runes are 3,301 key positions apart. No pair of spellings has all six differences.](/images/cicada-3301/six-shift-overlap.svg)

That rules out one arrangement of pauses. What about the rest?

The earlier test kept a minimum and a maximum number of pauses between words. It could miss a hole in the middle. For instance, at length 3,301, look at the 105 Fs from the 218th through the 322nd. Any count from 28 to 56 would force at least one impossible overlap. That leaves two cases. At most 27 of those Fs sat out, or at least 57 did.

We split those cases again wherever a gap mattered. Eight splits gave us nine cases to check. All nine failed.

**Every key length from 1 through 3,301 failed**, including those four we’d left open. Two programs agreed. We picked the stopping point because of the name. The next length is still an open question.

This assumes one repeating key that adds shifts all the way from page 0 through page 55. A printed F can still pass through without taking a step. All 514 words need a spelling in the list. The list even misses the book’s own spelling of BELEIUE. We put it back in a larger list and got the same result.

## December 15, 2026, starting over in red

What if the key starts over at each red heading? We can check that without knowing how long the key is. It could even go through the whole section without repeating.

Count from the first red rune on [page 3](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/3.jpg), [page 8](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/8.jpg) and [page 27](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/27.jpg). Ignore the dots. On all three pages, runes 5 through 12 fall inside the second word. There’s no F to pause on before we get there or along the way.

* Page 3 gives us `ᛝᚳᚦᛏᚫᛄᛏᛉ`.
* Page 8 gives us `ᚢᛉᛗᚳᚦᛈᚩᛒ`.
* Page 27 gives us `ᛋᚩᚪᚫᚻᛚᛖᛇ`.

Suppose we add the same shift on each page at position 5. Subtracting the page 3 rune from the page 8 rune cancels the shift. Whatever the two original runes were, their numbers have to differ by 9, since 1 minus 21 wraps around to 9 on a wheel of 29.

We tried that with five runes at a time. We let each piece come from anywhere in any word on the list. We even let the next piece come from a different word. All it had to do was agree with the four runes we’d already read on that page.

![There are 75 ways to start, six ways to reach the sixth shift and two ways to reach the seventh. Neither reaches the eighth.](/images/cicada-3301/five-fragments.svg)

What if the list is missing a piece?

There are twelve places to make an exception, four on each page. Allow one and we get **19 ways to finish**. That gives us 57 strings of eight runes to look up. We couldn’t find a single one, even inside a longer word.

We also tried starting the key on the first black rune *after* the red heading. For this we needed pages where the first black word was at least five runes long. On [page 23](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/23.jpg), [page 27](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/27.jpg) and [page 33](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/33.jpg), we found 20 ways to share the first five shifts. [Page 40](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/40.jpg) ruled out all 20.

Both tests assume the same sequence of shifts starts in the same place each time. Different starting points could change the answer. So could a spelling we missed.

## December 15, 2026, where does page 23 start?

We got two answers, 167 places apart.

Suppose the eight long sections use the same string of random shifts. Each section can start somewhere different on that string. Compare [page 0](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/0.jpg) with [page 8](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/8.jpg) and the best fit puts page 8 **76 places later**. Now compare page 8 with [page 23](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/23.jpg). Add another 86.

That puts page 23 at +162. Compare it with page 0 directly and the best fit is **five places earlier**.

![Going through page 8 puts page 23 at +162. Comparing it directly with page 0 puts it at −5.](/images/cicada-3301/page-23-start.svg)

How do you compare two sections when you can’t read either one?

We took the first 716 runes after each red heading. That’s all we had in the shortest section. We used six texts from the earlier puzzles to estimate how often each rune appears, say, at the end of a four-rune word. We tried adding the original rune number to the shift and subtracting it from the shift. For each pair we kept whichever version gave a shared key the better score against two independent keys.

Two things can throw the count off. An F in the message passes through unchanged. An F on the page could also be an ordinary letter that landed on F after a shift. We counted both possibilities. We also borrowed [an experiment from pnotisdev](https://github.com/pnotisdev/cicada3301/blob/main/work/pad_reuse_power.py) where the writer skips a shift 82% of the time it would print the same rune twice in a row. That percentage is a guess.

We made eight samples from words we can already read in *Liber Primus* and encrypted them with a shared key. We used the red headings to choose the starting positions. Given five samples, the program picked the right rule and predicted where all three others would start. On the real pages the rule it picked did worse than separate keys on all three.

Maybe we’d missed the right rule. So we let each section start at **any of 256 positions**.

There are 28 pairs of sections. A compromise could still work even if it gave up the best fit on a few pairs. We looked at all 56 ways to pick three sections. Within each group the first two distances have to add up to the third. Each pair appears in six groups, so we split its score among them. Then we let each group pick its own best answer, even if it disagreed with the others. That gives us an upper bound on what a single set of starts can score.

Even with that advantage, the sum of the 28 scores stayed below zero. That favors separate keys under these assumptions. It leaves open a longer range of starts, a different way of advancing the key, or a language model that fits the book better.

## December 15, 2026, how much of a key could they reuse?

On the fourth line of [page 32](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/32.jpg) there’s a nine-rune word, `ᚹᛝᚢᚻᛇᛝᛡᛠᛄ`. We found 97 spellings that fit the first four positions and 142 that fit the last five. No spelling made both lists.

Go back 4,144 runes to the first line of [page 16](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/16.jpg). The nine runes there straddle a word break. We get the last four runes of one word, `ᛉᚳᛠᛏ`, and the first five of the next, `ᚩᛞᚳᛠᚾ`.

Suppose somebody added the same nine shifts to both passages. Subtract one passage from the other and the shifts cancel. Whatever the original words were, their differences have to match the bottom row.

![Of 86,083 spellings for the word on page 32, 97 fit the first four positions and 142 fit the last five. None fits both.](/images/cicada-3301/one-word-two-tests.svg)

Take the first column. The rune on page 32 is number 7. The one on page 16 is number 14. Subtract and wrap around the 29-rune alphabet and you get 22.

We tried all 86,083 nine-rune spellings we could make from the word list. For each one we worked backwards to see what would have to be on page 16. Could a 13-rune word end that way? Could an eight-rune word start that way? The 97 spellings that passed the first test all failed the second.

We looked at this particular word because the two stretches lined up for 2,123 runes in our first pass. Looking at six or seven runes at a time missed the problem with that one word.

We let two stretches start anywhere on pages 0 through 55, even halfway through a word, as long as they didn’t overlap. Each rune used one shift, including F. Every word of seven runes or more that either stretch touched had to have a complete spelling on the list. Shorter words could be gibberish.

With addition, we could make **1,801 consecutive shifts** work twice, starting on pages 12 and 27. At 1,802 there are 43,743,981 pairs of starting points. The six- and seven-rune checks left 559 pairs. Four word conflicts ruled out all 559. Any longer match would have to get through those first 1,802 runes.

Subtract the original rune from the shift instead and the limit is **1,782**, starting on pages 13 and 28.

The program makes up words and shifts that reach both limits. The shorter words are a mess. We still can’t read the passages. A missing spelling, a copied F that doesn’t use a shift or a skipped shift could change the answer.

What if we’re missing a few words? We already know the list misses BELEIUE.

We tried sharing exactly 3,301 shifts. There are 20,196,190 ways to place two stretches that long. At every placement we found at least **seven conflicts** for addition or **six for subtraction**. We counted conflicts that had no words in common, so one unusual spelling in one place couldn’t get us out of two of them.

Those limits are tight. We could make up an example for addition with seven of 275 long words missing from the list. For subtraction it took six of 277. We counted each appearance of a word separately. A word like BELEIUE could turn up more than once.

## December 15, 2026, one break in the key

Could a single F passing through unchanged account for the trouble we had sharing 3,301 shifts?

This time every word of seven or more runes that we use has to fit the list. Stop at the same point in the key each time. Skip as much of either passage as you like, then pick up where you left off in the key. The two passages still have to be separate, including the parts we skip. Even part of a long word has to fit a complete spelling.

![Both passages use 1,684 shifts, skip 1,451 and 246 runes respectively, then use the last 1,617 shifts.](/images/cicada-3301/shared-shifts-break.svg)

With addition, the shortest break skips **1,697 runes** across the two passages. Every way of reaching that minimum skips 1,451 in the first passage and 246 in the second. We can stop after any shift from 1,653 through 1,684. That gives us 32 ways to do it.

We checked all 3,300 places to cut the key. Subtraction failed at every one, even with the gaps as long as we wanted.

That rules out a single copied F under these assumptions. It leaves open several Fs scattered through a passage. The example in the diagram is still made up.

## December 15, 2026, find the divinity within

I’d been thinking about the word *circumference*. If Cicada wanted us to read something in a circle, would they put the instructions in the parts we could already read?

There’s a precedent. One passage singles out primes and Euler’s totient function. Take the first few primes, 2, 3, 5, 7 and 11. Their totients are 1, 2, 4, 6 and 10. Those are the first five shifts you subtract to read [page 56](https://www.cicadasolvers.com/quickstart/).

There’s even a [signed message from 2016](https://raw.githubusercontent.com/krisyotam/cicada3301/main/tools/solvers/ibotpeaches/messages/2016/hello-the-path-lies-empty.asc) that says “their meaning is the road.”

So I went back to the [parable](https://github.com/relikd/LiberPrayground/blob/main/pages/p57_parable.jpg). Its last line tells us to find the divinity within. Its first three words after the title are “Like the instar.”

What happens if we look for those words in the encrypted book?

In runes they’re `LICE THE INSTAR`. C and K share a rune. TH takes one. We need three words of four, two and six runes. One place they fit is 346 runes into *Welcome*. Number the runes from 0 to 28 and subtract our guess from what’s printed there.

![The twelve shifts read INITY followed by DIUINIT. Start at the fourth rune of DIUINITY and wrap around after Y.](/images/cicada-3301/instar-key.svg)

Read the shifts as letters and you get `INITYDIUINIT`. The alphabet uses U for V. We’ve caught `DIVINITY` partway round a turn.

Why start at the fourth letter? Seven of the first 346 runes are Fs that passed through unchanged. That leaves 339 steps on the key, or 42 trips through eight letters with three left over.

We went back and tried **every three-word phrase** on the last page, including the title. For each phrase we tried every other word outside it on that page as a repeating key, starting at every letter. We tried addition and subtraction, with and without copying F. We kept each group of three inside a single section.

There were 173 pairings of a phrase and a spot earlier in the book with the right word lengths. Of those, 134 were in the unsolved sections. The only match was “Like the instar” with `DIVINITY` in *Welcome*. It works with either F rule because the phrase has no F.

The poem was already in the [2013 recording](https://uncovering-cicada.fandom.com/wiki/Instar_emergence_%28mp3_and_hidden_poem%29). That makes it a useful clue someone could have had before seeing the book. I don’t know if that’s how anyone actually found the key.

And *circumference*? Take the singular spelling printed in the book and walk around the 29-rune alphabet by each rune’s number. The steps add up to **116**, exactly four trips around. Six of the 271 distinct spellings in the solved text land back at zero. `YOURSELF` is another one.

The spelling that actually decrypts the second koan, `FIRFUMFERENFE`, adds up to 101. I’d put more weight on the twelve shifts we can read.

## December 15, 2026, the F that had to move

Earlier we let two passages skip a chunk of text and pick up the same key on the other side. They had to skip at least 1,697 runes between them to share 3,301 shifts.

What if they could skip a single F here and there instead?

In *Welcome* an F in the original message goes straight onto the page. The key waits. You can’t just skip every F you see on the page, though. Other letters can turn into F when you encrypt them.

I let the computer cheat a little. Every time it came to an original F, it could choose whether to copy it or encrypt it. I let it pick any two stretches of the unsolved book that didn’t overlap and add the same 3,301 shifts to both. Each word of seven runes or more that either stretch touched had to fit the word list. Shorter words could be gibberish.

It took **at least 13 copies** between them. With 12, even an upper bound that ignores some conflicts stops at 3,296 shifts.

Four copies on one side and nine on the other worked. The two stretches started on pages 17 and 36. All 6,615 printed runes checked out.

Here’s a taste of what passed for English. Six shifts shared by the start of one word and the end of another forced the pair *potestative* and *noncalumniating*.

Three steps later we hit a problem. The ninth rune of *potestative* is I. The book has O. That takes a shift of 22.

![The shift that turns I into O would turn F into OE. Copying the F leaves the wrong rune on the page.](/images/cicada-3301/copied-f.svg)

We’re counting runes from zero on page 0, leaving out everything except runes. At 9,685, the only way to get OE with that shift is to start with F. The rule in *Welcome* would have left that F alone.

Could we put the 13 copies somewhere else? The checker keeps track of all possible placements as it works through the book. Once every original F has to sit out, the upper bound is 3,300 shifts. That leaves us one short. We don’t know how many more copies it would take or whether the result would make any sense.

## December 15, 2026, the last S

The earlier passage says *circumference*. The last page says *circumferences*. What does the plural do to those four trips around the alphabet?

![Adding S adds 15. Changing three Cs to Fs takes 15 away. The altered plural sums to 116.](/images/cicada-3301/circumference.svg)

That’s the same change from C to F used in the [key for the second koan](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/MASTER_TRACKER.md). Could we have found it from the arithmetic alone?

We used the four sections you can read straight off the page. They give us 129 distinct spellings. Only `CIRCUMFERENCE` and `YOURSELF` add up to a whole number of turns. Of those two, only `CIRCUMFERENCE` appears again with one more rune at the end.

Suppose we want to cancel the extra 15 exactly by changing every occurrence of one letter in the original word. There are three ways.

| Change | How much we lose | First five runes of the koan |
|---|---|---|
| All three Cs to Fs | 3 × 5 | A COAN |
| All three Es to Ps | 3 × 5 | M COMN |
| M to R | 1 × 15 | M COMN |

C and K share a rune. Starting each key at its first letter gives us one readable title, *A Koan*. The title can’t tell us whether to keep the S. We haven’t got that far into the key yet.

For that we can forget English altogether. If the key and the printed rune are the same, subtracting gives zero. That’s F. An original F would have stayed F on the page and the key would have waited. So if the page and key agree on any letter other than F, we’re stuck.

I tried both ways of getting a printed F wherever the rules allowed it. Keep the S on the end of the key and **rune 25 is impossible**. Start anywhere on the key and the best we can do is 152 runes. Drop the S and the [known reading](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/pages/page_14/README.md) checks out for all 319.

I knew the answer going in. The coincidence gave me a way to guess the key. I can’t tell whether Cicada meant us to notice it.

### Can we change direction halfway around?

We put each of the 271 distinct spellings in the solved text around a circle. We added the three altered spellings above, each with and without the S. That gave us 277 possible keys.

Pick a starting letter and a step size. After each letter you can go that far clockwise or counterclockwise, or stay put. We tried all four ways of giving the message and the key a plus or minus sign. An F could also pass through unchanged.

We tested the longest word in each passage, taking the first one in a tie. Using the same 370,105-word list, we got exactly one match in each of two solved passages.

| Passage | Key | Word we got back |
|---|---|---|
| Welcome | DIUINITY | INTELLIGENCE |
| Second koan | FIRFUMFERENFE | CIRCUMFERENCE |

None of the eight long unsolved sections gave us a match.

Then we let the key jump to **any** of its letters at each step. Four sections failed on the longest word. Three more failed on the second. In the last section still standing, `BEHAUIARS` worked twice. It’s how the book spells *behaviors*. It failed on the third word.

That rules out using one of those 277 keys throughout a section with fixed signs, provided those long words are in our list and we’ve allowed the right spellings. The nine-rune caption has two short words. This test tells us nothing about it.

## December 15, 2026, two ways to write FF

We got 832 of 834 runes back from two passages people had already solved.

They’re the word *of*.

One passage in the book is called *The Loss of Divinity*. I wondered what would happen if you took that literally and subtracted `DIVINITY` from another key. To see whether this might work, we tried recovering [two known keys](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/MASTER_TRACKER.md) by looking for pairs of words.

We started with the 129 spellings you can read directly and the six variations on *circumference* from the last entry. For each passage we took just the two longest encrypted words and tried every spelling of the right length in the word list.

Put two keywords on separate circles. Add or subtract the current letter of each key and the proposed original rune. The result has to match the printed rune, wrapping around at 29. Each key can move one step or wait. A matching pair of Fs can pass through without using either key.

Each new word gets a fresh choice of starting letters and directions. We keep the same two keywords and the same plus and minus signs. We also allow one or both keys to be silent.

In *Welcome*, 44 combinations of keys and signs worked for the longest word. For the next longest we got 397. Only 39 worked for both.

All 39 contained `DIUINITY`. The second key could be silent, or it could be any of the 19 candidate words containing F, with either sign. F is zero. You can sit on it all day.

The same thing happened in the second koan. We got 39 combinations again. Every one contained `FIRFUMFERENFE`.

### Where those two letters went

Now we had a single key for each passage. We went back to the simpler rule the original solvers used. Move one place for each letter except an original F, which goes onto the page unchanged. We tried every starting point and both directions. We left the positions of those Fs for the program to work out.

That gave us 4,480 possible readings of *Welcome* and six of the koan. We counted how many words in each reading fell outside the word list, allowing only A or I for a one-rune word.

One reading of the koan got every word. It matched all 319 known runes. Two readings of *Welcome* tied. Both missed just one word, the book’s spelling `WIDSOM`. They agreed on 513 of 515 runes.

![OF and FO both print as FF and leave the next key letter at D.](/images/cicada-3301/two-fs.svg)

Count from zero in *Welcome*. At positions 47 and 48, the page has two Fs. Either the O used the last letter of `DIVINITY` and the F waited, or the F waited and the O used it. Every rune after that comes out the same.

The word list accepts both `OF` and `FO`. The sentence gives us “the end of all things.”

### How we got SPECTACULAR

For the unsolved pages we expanded the pool to all 277 candidates from the previous entry. We took the five longest words in each of the eight long sections, breaking ties in print order. We left out the nine-rune caption.

On pages 0–2, the two longest words seem to work with `PRACTICES` and `PILGRIMAGE`. Look at the signs needed to get each one onto the page.

| Proposed word | Message | PRACTICES | PILGRIMAGE |
|---|---|---|---|
| PREHUMILIATE | − | + | + |
| SPECTACULAR | + | − | + |

Even after letting the keys stop and start wherever they liked, we had to flip two signs. The only other pair of keywords that worked for both words when we let the signs change, `THAT` and `REPLIED`, also needed different signs for the two words.

With fixed signs, **no pair worked for the two longest words** in any of the eight sections. No pair got more than two of the five, whichever two you picked.

We’ve already seen the book spell *wisdom* in a way our list missed. To explain these results with missing spellings alone, at least three of the five words in each section would have to be missing. That’s a limit on this particular way of combining keys. The unsolved pages are still open.

## December 15, 2026, circumfluence

I asked if *circumference* was a hint to read something in a circle.

We found a second way to read the word. It came out `CIRCUMFLUENCE`.

I had to [look it up](https://www.dictionary.com/browse/circumfluence). It means flowing around.

It’s wrong.

### The two letters ENLIGHTENED missed

This time we let the key be any sequence of one to thirteen runes. It didn’t have to spell anything. We tried to find one key that would read two words in the second koan.

Two keys worked. Both gave us `ENLIGHTENED`. For the other word, one gave us `CIRCUMFERENCE` and the other gave us `CIRCUMFLUENCE`.

Here are the two keys, lined up so you can see the difference.

```
F I R F U M F E R E N F E
F I R F U B O E R E N F E
```

The F in *circumference* goes straight onto the page. We allow an F to do that without using up a key letter. The next two letters are ER, and the key adds MF. With the other reading, they’re LU and the key adds BO. Either way, you get HR.

![ER plus MF and LU plus BO both give HR. Only the first key also reads EXPLAINED.](/images/cicada-3301/circumfluence.svg)

It turns out `ENLIGHTENED` uses the other eleven positions on the circle. We could have put anything in those two spots.

A third word settled it. The first key gave us `EXPLAINED`. With the second we couldn’t get a single spelling in the word list, even starting anywhere on the circle and going either way.

We did the same thing in *Welcome*. Three keys survived two words. The third word left us with `DIUINITY`.

We’d set aside the other 25 words of seven runes or more in those two passages. Each had just one reading in our list. All 193 runes agreed with the published solutions.

### What if the key skips a letter?

[Jens Wedin has been looking at how rarely the same rune appears twice in a row](https://jens-wedin.github.io/liber-primus/). We counted 86 repeats in 12,947 neighbouring pairs on the unsolved pages, ignoring spaces and stopping at section breaks. You’d expect about 446 if you drew each rune independently from a hat with one of each in it.

We allowed one extra move in this search. If adding a shift would print the same rune again, you can throw that shift away and try the next one. Keep going if it happens again. You can also take the repeat. Neither reading of *circumference* needed this trick.

We picked the two words with the most non-F runes in each of the eight long unsolved sections. Longer words won ties, then we took whichever came first. We let each word start anywhere and go either way. We even tried subtracting the original rune from the shift, as long as we did it for both words.

In all eight sections we ran out of keys on the first pair. That depends on both words having spellings in our list. A name we don’t have, a different word break or a longer key could change the answer.

## December 15, 2026, two laps

I’d been looking at *circumference*. I’d forgotten there’s a word in the book that suggests what to do on the **second** trip around.

Here’s the middle row of the [square in *Some Wisdom*](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/decoded/DECODED-PAGES.md).

```
226  OBSCURA  FORM  245  MOBIUS
```

Give the first rune in the alphabet the first prime, the second rune the second prime, and so on. Add up the six runes in MOBIUS and you get the number at the other end of the row. Turn the whole square upside down and every cell keeps its value.

![A half turn exchanges MOBIUS with 226 and OBSCURA with 245. FORM stays in the middle.](/images/cicada-3301/mobius.svg)

That part was known. Here’s the guess. Run a finger along the edge of a Möbius strip. One lap takes you across from your starting point. A second lap brings you back.

What if a key does that? Take the thirteen shifts in `FIRFUMFERENFE`. On the way back, flip the alphabet so that 0 becomes 28, 1 becomes 27 and so on. Now we have 26 positions before the key repeats.

For ordinary addition we can give the second lap any thirteen shifts we like. We still come up two places short.

### Where the 28 comes from

Take an eleven-rune word with no printed F. Guess a spelling and subtract it from the printed runes. You get eleven shifts. There are four places you can start reading eight of them in a row.

Do this for every spelling we have. Wherever a pair of Fs lets us copy a rune and pause the key, try both ways. We only count starts that exist even if we take every possible pause. Each word can start anywhere and go either way. We’ve turned off the extra skips from the previous test.

If two runs start in the same place once you turn them both clockwise, they have to agree on all eight shifts. In **each** of the eight long unsolved sections we found 28 starts that can’t share a place. The checker lists them by word and offset.

We also tried subtracting the original rune from the key. For that test we required the second lap to be a reflection. Pick any number and subtract each shift from it, wrapping at 29. This changes the sign of every difference between neighbouring shifts. Nine shifts give us eight differences to compare. Even allowing a change of sign and a reversal, we found 14 starts in each section that need separate places on a single lap.

Both counts are lower bounds. A fourteen-letter key might still fail. Both tests depend on the printed word breaks and the spellings we have.

## December 15, 2026, the seven words in between

I think I’d have been pretty excited if we’d got *acquisition* out of page 0.

We did. Twice.

The other word was *sulphanilate*.

We took words 6 and 14 on page 0 of the second release, counting from one. Both are eleven runes long. We gave the key thirteen places on the first lap. For the second lap we picked a number and subtracted each of the first thirteen shifts from it, wrapping at 29. We tried all 29 numbers.

At first we let each word start anywhere on either lap and go either way. Four keys worked.

| Word 6 | Word 14 | Number to subtract from |
| --- | --- | --- |
| ACCWISITION | SULFANILATE | 11 |
| ACCUISITION | SULFANILATE | 11 |
| ACCERSITION | SULFANILATE | 11 |
| BARRAMUNDAS | MICROSPLENIA | 7 |

Our spelling rules allow QU to become CW or CU, and PH to become F. That accounts for both readings of *acquisition*. The fourth key subtracts the original rune from the shift. The others add them.

All four put the start of word 14 five places ahead of the start of word 6. So what happens if we keep turning the key through the seven words in between?

We let those words say absolutely anything.

![The two words need 31 or 57 steps. Only 37 through 40 are reachable.](/images/cicada-3301/four-keys.svg)

The first word uses eleven shifts. Then we’ve got 28 runes to get through, including two Fs that could pass without using a shift. That gives us 37, 38 or 39 steps.

We also let the key skip a shift whenever using it would print the previous rune again. We tried all 29 original runes at each step and kept every position we could reach. We even allowed skips on the first letter of word 14. One key got as far as 40.

A full turn takes 26 steps. To land five places ahead we’d need 5, 31, 57 or another 26 after that. Even if both Fs pass through, we’re already six steps past 31.

Even with a fresh start for every word, none of the four keys read any of the other 36 words of seven runes or more in this section. That last check depends on the word list. The count through the middle doesn’t.

## December 15, 2026, reading the spaces

The copy of Emerson’s *Self-Reliance* in the Cicada archive starts with “I read the other day some verses…”

Write the first three words in runes and count them. I get `1 3 2`. The EA in *read* takes one rune. So does the TH in *the*.

I wanted to know if we could spot English with that little to go on. [Dukotah’s Round 49 report](https://github.com/Dukotah/cicada3301/blob/8fb0483aa440dd3108ce8ad20d6c8f77d301880a/liber-primus/analysis/round49/SYNTHESIS.md) had found surprisingly little order in the lengths of consecutive words on the unsolved pages. What if we were reading the words in the wrong order?

We counted pairs of neighbouring word lengths throughout Emerson’s essay. For instance, how often does a three follow a one, given how many ones and threes there are? We gave more points to pairs that turned up more often than we’d expect by chance.

Then we threw away the letters in the solved pages of *Liber Primus*. That left 739 numbers. We put them in a circle and tried every jump from 1 to 738. If a jump took us back to the start too soon, we picked up at the first unused number. We counted the pair across the join, too.

**The winning jump was one.** The program picked the order the words appeared on the page.

We shuffled the lengths within each solved section 999 times. At a jump of one, none of those copies scored as well as the book. Give each copy its pick of all 738 jumps and 60 of them did.

![Of 999 shuffles, 60 matched or beat the solved pages, 667 did as well on one circle of unsolved words and 364 on eight circles.](/images/cicada-3301/word-jumps.svg)

We tried the same thing with the 2,896 word lengths on pages 0 through 55. Jumping ahead 431 places scored highest. **667 of the 999 shuffles did at least as well.**

We also made a separate circle for each of the eight longer sections, leaving out a two-word caption. We tried the same jump on all eight, up to 3,301 places in either direction. We left out jumps that stood still in any section. Of the 6,436 choices left, going back 2,450 places won. This time 364 shuffles did as well or better.

To see if we could actually find a hidden jump, we took another book Cicada had used, *The Book of the Law*. We dealt out its word lengths every 17 places around one circle, then tried again with a jump of 3,301 in eight circles the same sizes as the ones in *Liber Primus*. The program picked the right jump both times. No shuffle matched either score.

We still don’t know whether those spaces mark the ends of words. We do know how easy it is to get a score like the one we got for 431.

### What happens at the dot?

Look at the sixth line of [page 0](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/0.jpg). There’s a dot between two copies of the same rune, `ᚦ · ᚦ`. That’s where word 27 ends and word 28 begins.

We already knew that [identical runes rarely sit next to each other](https://jens-wedin.github.io/liber-primus/). If we move whole words around, the pairs inside each word stay put. The pairs across the dots change.

So we kept the runes in each word facing the same way and tried the circle again. This time we counted how often a word ended with the rune that started the next one.

![Printed order gives 23 matches across spaces. A jump of 1,134 gives at least 68 and a jump of 431 gives 106.](/images/cicada-3301/equal-joins.svg)

We let every jump pick its best starting word. If we came back to it early, we moved over one place in print and started the next lap. We included the join back to the beginning.

Reading straight through gave us **23 matches**. The closest we could get with any other jump was 68, starting at word 480 and advancing 1,134 places at a time. Even if we let that reading erase any nine joins, one for each section break around the circle, it would still have at least 59.

The word lengths gave us very little reason to prefer the printed order. The runes on either side of the spaces did. The dots could still have gone in after encryption. We haven’t established that they mark the ends of the original words.

## December 15, 2026, putting the dots back

On [page 56](https://github.com/relikd/LiberPrayground/blob/main/pages/p56_an_end.txt) we got every rune right and spelled *pilgrim* as two words.

We’d taken all the spaces out of three passages people have already solved. We kept the runes in order and gave the program 813 possible keys, including variations on words from other pages. We also let it try the primes minus one. It had to work out where an F might have passed through unchanged.

We used seven texts from earlier puzzles to estimate how likely a string of runes was to be a word. The program could try both `PIL GRIM` and `PILGRIM` and carry both readings forward while it chose a key.

| Passage | Runes right | Real breaks found | Extra breaks |
| --- | --- | --- | --- |
| Welcome | 515 of 515 | 122 of 123 | 9 |
| The koan about the I | 319 of 319 | 84 of 86 | 2 |
| An End | 85 of 85 | 24 of 24 | 2 |

In the [known reading of An End](https://github.com/relikd/LiberPrayground/blob/main/pages/solved_p56_an_end.txt), the other word we split was `HASHES`. So we gave the program the right word count and asked it to space the same runes again.

| Version | Reading |
| --- | --- |
| Known | A PAGE THAT HASHES TO |
| First try | A PAGE THAT HAS HES TO |
| Told there were 25 words on the page | APAGE THAT HAS HESTO |

It kept `PIL GRIM`.

We picked the key and the rule for advancing it on the first 70% of each passage. That left 277 runes across the three solved passages. We got all 277 back.

The eight long unsolved sections left us 3,888 runes to check. In every section, giving each rune an equal chance beat the key we’d picked on the opening. We tried skipping shifts that would print the previous rune again inside a word, leaving any copied Fs alone. All eight still failed.

### Could the repeats tell us where to put the spaces?

Suppose Cicada never allowed the same rune twice in a row inside a word. Then every time we see a pair of identical neighbours, there must be a break between them, even if the dot has gone missing.

There are 86 such pairs on the unsolved pages, counting across spaces. The printed breaks account for 23. This time we left the runes alone and moved only the spaces.

We put the 2,896 word lengths in a circle. We wanted a single jump that visited every length once before coming home. That left 1,440 jumps. For each one we laid the lengths out over the runes, trying all 12,956 places to begin.

**The best of those 18,656,640 arrangements split 40 of the 86 pairs.** That leaves 46 repeats inside words.

![At least 46 repeats remain unexplained with no exemptions, 41 with one, and one with 17. It takes 18 exempt rune types to reach zero.](/images/cicada-3301/moved-dots.svg)

Since F gets special treatment elsewhere, we let it repeat anywhere. That got us down to 42. Letting the program pick which rune to exempt got us to 41.

To account for every repeat we had to let **18 of the 29 runes** repeat freely. Only one arrangement managed it with 18. Start at rune 4,894, counting from one, lay down the first length and then jump ahead 1,183 places in the list of lengths each time.

That’s a limit on this way of moving the dots. It leaves open what happens if the lengths came from somewhere else, or if the cipher sometimes allows a repeat.

### What about the other 1,455 jumps?

Jump two places at a time and you’ll read all the odd-numbered lengths before you get back to the first one. Move over one place and you can read the even ones.

We tried that rule for every jump that comes home early. Each time we got stuck we took the first unused length, counting forward from wherever we’d started. We tried all 2,896 starting lengths and all 12,956 places to put the first break. That made 54,592,438,080 combinations.

We can rule out a single exemption without counting every miss. Put all the repeated Fs in one pile, all the repeated THs in another and keep going until you’ve got a pile for each rune that repeats. Then deal the piles into four groups, keeping each pile together.

Our groups contained 23, 23, 20 and 20 pairs. No arrangement managed to split every pair in even one group.

That leaves at least one repeat inside a word in each group. Since we kept each rune’s pile together, **at least four different runes** would need an exemption. We haven’t shown that four would be enough.

### What if the solved text is the key?

We have 2,977 runes we can read. Suppose we write them under the next page. When we run out, we go back to the beginning.

We tried each solved section on its own and all nine together. We tried the runes’ alphabet positions, their prime values and a version with C changed to F as in `FIRFUMFERENFE`. Reading in either direction and trying both signs gave us 120 strings and 71,448 places to start.

There’s a snag with the repeats. What if Cicada kept one pair in five and skipped ahead to a different shift the other four times? We can test that idea without knowing the odds.

Give both choices full credit. If a reading needs a repeat, let it through. If it needs the next different shift, give it that too. Add up the probabilities of the English readings, including all the ways to place the spaces. The total gives us an upper bound for any split between the two choices.

We took the last 30% of each long unsolved section, 3,888 runes altogether. This time every key got a shot at the ending, even if it did badly on the first line.

**Even with that advantage, none beat guessing each rune with equal odds.**

![All eight unsolved endings fell below zero. All eight passages of Emerson encrypted with solved text scored above zero.](/images/cicada-3301/solved-keys.svg)

For the other side of the chart we encrypted eight passages of Emerson’s *Self-Reliance* with keys taken from the solved text. Each time a rune was about to repeat, it had a one-in-five chance of staying. We encrypted each passage again until its repeat count matched the section of the same length. We left Emerson out of the English model on both sides. The program picked the key and rule we’d used all eight times.

Our English model only knows which runes tend to start or end a word and which rune tends to come next. It could miss a pattern that depends on a whole phrase. The solved pages could also tell us something besides which shifts to use.

## December 15, 2026, no end

We got the first letter of [page 56](https://github.com/relikd/LiberPrayground/blob/main/pages/p56_an_end.txt) wrong.

The [known title](https://github.com/relikd/LiberPrayground/blob/main/pages/solved_p56_an_end.txt) is `AN END`. A two-letter key, `US`, gave us `IN END`. It got the other 84 runes right.

Could we make the title say the opposite?

### How to get NO END

The square with `MOBIUS` in it comes just after a passage about primes and the totient function. We’d tried a Möbius strip. There’s also [Möbius inversion](https://crypto.stanford.edu/pbc/notes/numbertheory/mobius.html), which gives us a way to calculate totients.

At a prime, the arithmetic is easy. Start with the numbers 1, 2, 3 and so on. For a prime p, subtract the number at position 1 from the number at position p. You get p − 1, the shifts we already know work on page 56.

Now write `ERASER` over and over under the numbers and add each letter’s rune value to the number above it. Count letters from one and rune values from zero.

| Prime | Letter at that position | Ordinary shift | New shift |
|---|---|---|---|
| 2 | R | 1 | 1 + 4 − 18 = 16, wrapping at 29 |
| 3 | A | 2 | 2 + 24 − 18 = 8 |
| 5 | E | 4 | 4 + 18 − 18 = 4 |
| 7 | E | 6 | 6 + 18 − 18 = 6 |

Every prime after 3 lands on the first or fifth letter of `ERASER`. They’re both E. From there on the two Es cancel.

The first two printed runes have values 25 and 11. Subtract 16 and 8 and you get 9 and 3. That spells `NO`.

**We picked the key to get that result.** With a six-rune key we could put any two runes except F at the front and leave the other 83 runes untouched. That gives us 784 possible openings. Every version encrypts back to the page. We kept the usual F pause and left the printed hash alone.

### Hide the title

So what does the rest of the page tell us about those five letters?

We gave the program the [published reading](https://github.com/relikd/LiberPrayground/blob/main/pages/solved_p56_an_end.txt) starting at `WITHIN`. We stopped at the second H in `HASHES`. That’s 36 runes.

We let it start at any of the first million primes. It could divide each prime by any number from 1 to 29 and use the remainder to look up a shift. It had to use the same divisor throughout, but it could make up the entire table. It could also multiply the plaintext by any number from 1 to 28 before adding the shift. The five title runes each use a prime. None is a printed F. In the known passage an unchanged rune could instead be a copy that used none.

One setting survived. Start at 2, divide by 29, multiply by 1 and take no pauses in those 36 runes. Two slots in the table were still blank.

`AN E?D`

We gave it one more rune. The E in `HASHES`.

![Prime 181 at body position 37 supplies the shift for prime 7 in the title. Subtracting 6 from 15 gives N.](/images/cicada-3301/hidden-title.svg)

The E has value 18. It came out as 24, so the shift was 6. Its prime, 181, leaves the same remainder as 7. That fills in the missing shift in the title.

`AN END`

One table entry was still unknown. We tried every value for it and both ways to handle each printed F in the remaining 43 runes. An F in the original text passes through without using a prime. A different letter can also produce a printed F by using a shift.

There were 332 readings. The first five runes of the ending came out the same in all of them. To pick among the rest we used the English model from the earlier puzzle books.

| Rank | Two words that changed |
|---|---|
| 1 | PILGRIM · PAGE |
| 2 | PILGAIM · PAGN |
| 3 | PILGUIM · PAGS |

The winner matched all 48 runes we’d hidden, five at the front and 43 at the back. The arithmetic settled the title. The English score picked the ending. This was a test on a page people had already solved.

### What happened on the unsolved pages?

We tested the six-letter trick on the eight long sections. In each we picked the longest word without a printed F, breaking ties by taking the first. At least two runes other than F had to come before it. That way there’s no pause inside the word and we’ve passed 2 and 3.

None of the six-letter keys gave us a spelling on our word list at any starting prime from the third through the millionth.

We gave the program more freedom. It could multiply the printed rune and the prime by separate numbers, then add a different shift according to which of two remainders the prime left. We tried division by 6 and by 4.

That gave us 263 matches, including `PATRIOTICAL` on page 0. We kept each setting and tried the next word of at least ten runes without an F. We allowed every possible number of F pauses in between.

All 387 attempts missed. The result depends on the word list, the printed breaks and the rule for advancing through the primes.

## December 15, 2026, both ends

How much of page 56 do we have to translate for the computer before it can read the rest?

Last time we gave it 37 runes of the answer. This time we gave it **none**.

We cut off the five runes of the title and the four at the end. We kept the 76 encrypted runes in between, with their word breaks. We told the program how many runes we’d cut from the front so it could start at the sixth prime, 13.

We did give it a big hint. We told it what kind of cipher to try.

Take a prime, divide it by 29 and use the remainder to look up a shift. Each shift from 0 to 28 has to go somewhere in the table, once. We left all 29 spaces blank.

A plain F goes straight through without using a prime. Another letter can turn into an F after a shift. There are five printed Fs in the middle, so we tried all 32 ways to tell them apart.

What filled in the table? The words had to fit together. If a guess for one word puts a 6 in slot 7, every other word that uses that slot has to work with a 6. And no other slot can take it.

We allowed A or I for a single rune. Every longer word had to be a possible spelling from the same list of 370,105 words we’d used earlier. We didn’t give extra credit for sounding like English.

One table worked.

```text
Remainder    0  1  2  3  4  5  …  27  28
Shift       28  0  1  2  3  4  …  26  27
```

There’s the rule for page 56. Subtract one from the prime and wrap around the alphabet. The fourth printed F, the one in `OF`, was the only pause.

Then we put the two ends back.

![The 76 middle runes predict AN END at the front and PAGE at the back. The last letter comes from 15 minus 26 plus 29.](/images/cicada-3301/both-ends.svg)

You can check the last E by hand. Its prime is 433. Divide by 29 and you get a remainder of 27. The table says to subtract 26. The printed rune is 15, so we get −11. Add 29 and we’re at 18, E.

A second program worked from another transcription. It built the spellings backwards and added shifts instead of subtracting them. It found the same answer. We checked all 85 runes against the published solution and encrypted them again.

Page 56 was already solved, and we chose the rules with that in mind. There’s also a second `PAGE` in the middle. Its four printed runes differ from the four at the end. The program had to find the shifts that made them agree.

### What about the pages we can’t read?

In each of the eight long sections we took the longest stretch of complete words without a printed F. The shortest stretch was 73 runes. The longest was 180.

We started the primes over at 2 in each section and allowed every possible count of F pauses before the stretch. We even let different slots share a shift and tried multiplying the printed numbers by anything from 1 to 28.

None of the 9,352 combinations of section, starting position and multiplier gave us a spelling for every word. A name missing from the list could sink a whole passage. So could a different starting point.

### Eleven runes in a circle

We’d been talking about circles and repeating keys. Guess what turned up in the sixth word on page 0.

`REOCCURRING`

Start at prime 6,863,347. Subtract each prime from the printed number. Divide the prime by 12 and look up what to add back.

| Remainder | 1 | 5 | 7 | 11 |
|---|---|---|---|---|
| Add | 1 | 18 | 28 | 4 |

Keep the answer between 0 and 28 by wrapping around. The eleven runes fit exactly. There’s no F to give us a choice about what comes next.

`E E N OE Y`

That’s five runes. OE takes one. We checked 25,446 five-rune spellings and it wasn’t there.

We found that example by taking remainders after division by 5, 8, 10 or 12. Above 5, division by 10 groups primes exactly as division by 5 does. Each group of primes with the same remainder gets its own correction. There are four groups for each of those periods.

We tried the fourth through the millionth prime as starting points for the long words from the previous test. We also let the program multiply the printed number and the prime separately. It found 288,382 ways to make one word fit. If a word left a table entry blank, the next word could fill it in.

We kept the settings and tried the next word with at least ten runes and no printed F. In the one section where we’d run out of those, we looked back instead. We allowed every possible number of F pauses between the two. All 534,704 checks missed.

We went looking for a cycle and got a word about repetition. It lasted eleven runes.

## December 15, 2026, three Fs

Here’s a way a theory about this book can fail without translating a single word.

Look at the two 14-word quotations on [page 40](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/40.jpg) and [page 53](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/53.jpg). Both start with words of five, seven, two, three and four runes. Suppose the first four words are identical in the original, right down to the spelling.

![The F on page 53 is in position 16. The two on page 40 are in positions 1 and 17. None line up.](/images/cicada-3301/four-openings.svg)

On page 56 an F in the original goes straight onto the page. It doesn’t use a prime. A different letter can also turn into F when it uses a prime.

If there were an original F in those four words, it would show up in the same column in both rows. That never happens. So if the openings match, all 17 runes in each row have to use primes.

### What we let the key do

We gave the last section, pages 40 through 55, its own key. It could start at any of the first 12,956 primes. That’s the number of unsolved runes in the book, a limit we chose for the search.

Divide the next prime by 29 and use the remainder to pick a shift. Write anything from 0 to 28 in each of the 29 slots. Use the same value as often as you like. Keep the table for the whole section. Spaces, punctuation and the number grid don’t advance the primes.

Take the first column in the picture. The two printed numbers are 0 and 28. If they came from the same letter, the shift on page 53 has to be one less than the shift on page 40, wrapping around at 29. Each of the other columns gives another relationship. When two columns use the same slot, we can join the relationships together.

There are four printed Fs before the first quotation and 114 between the end of those four words and the second quotation. That gives 12,960 possible prime positions for the first opening and 115 possible distances to the next one.

Of 1,490,400 alignments, 519,849 got through the arithmetic.

### The part that breaks

The other 3,282 runes still have to work. Suppose a printed 9 uses a shift of 9. Subtract and you get zero, F. That can’t work. An original F would have been copied and we’d be looking at a zero on the page.

Every time we reached a printed F we kept both possibilities if they worked. Copy it and save the prime, or spend the prime on another letter that turned into F. However we counted, we had to arrive at the second quotation on the prime we’d chosen for it.

One partial key survived through seven groups of linked slots. It needed exactly 54 copies of F between the two openings. The next two slots to fill were 12 and 17. Choosing one fixed the other.

| What we checked, in order | Choices left |
|---|---|
| The two openings | 28 |
| The 171 runes before the first opening | 19 |
| The 417 runes after the second opening | 7 |
| The 2,694 runes between the openings | 0 |

**No table worked.** Two Rust programs used different transcriptions and crossed the gap in opposite directions. They agreed on every count once we put tied groups of slots in the same order. We also gave the first checker 24 made-up passages with a matching opening and a known key. It accepted all 24.

We never asked whether a letter was likely or a word existed. Under these rules, the first four words can’t be identical. We could be wrong about the words, the cipher or where to start counting.

### Could the first three words match?

Yes. We found a table that makes the first 14 runes identical in both places. Start at 11, the fifth prime. Let 57 printed Fs pass through unchanged. Encrypt the result again and all 3,316 runes come back.

Here’s what those first three words look like in rune numbers.

```text
22 22 27 28 7   /   3 7 15 3 12 28 11   /   5 23
```

The first group transliterates as `OE OE IA EA W`. The 15 single-rune words in this version use twelve different letters. I wouldn’t call it a translation.

It gives us an exact limit for this particular cipher and search range. The quotations can share three whole opening words. They can’t share four.

### What if we try a word list anyway?

Before dropping the dictionary we tried to make all **five** opening words match. We let the computer multiply the printed numbers by any value from 1 through 28 before adding a shift. We kept only spellings from the earlier word list. In the fifth word the two rows finally have an F in the same column, so we tried both readings there.

We got 7,233 fits, counting different settings separately. These are strings of dictionary spellings. For instance, one was `ECTAD RESURGE GING ROS PUDS`. None let us read the sixth word on either page with the same settings.

Even if we stopped caring about words after the opening, the best fit got just 596 runes into the gap before it broke the F rule. It needed to get through 2,690.

## December 15, 2026, one rune short

We missed four matching words by a single rune.

Start page 40 at the prime 10,427. Let 63 Fs pass through unchanged. The vertical bar marks the end of the match.

```text
p40   2 2 21 22 4   13 7 27 5 19 4 27   11 9   16 4 | 12
p53   2 2 21 22 4   13 7 27 5 19 4 27   11 9   16 4 | 10
```

Encrypt that reading again and all 3,316 runes come back. Under the prime and F rules above, the two quotations can agree for exactly 16 runes. The test we ran on 17 rules out anything longer.

The first word starts with TH TH. Could another key give us something we can read?

### Seven words to check

Once we let the fourth words end differently, the F at the end of that word in the first quotation can be a copy. Of 1,503,360 ways to line up the primes under the two quotations, only two work. One gives us 25 tables of shifts and the other gives us eight. I’ve left out one unused slot. The only prime divisible by 29 is 29 itself, and every working start comes after it.

The 33 tables produce just two openings. The other starts D W D. I checked both against the 15 one-rune words scattered through the section. In the solved pages, all 27 words that short read A or I.

![Seven one-rune words have no possible letter in common with one another.](/images/cicada-3301/seven-words.svg)

Count from zero at the start of page 40, skipping the marks and the number grid. The word at 136 has to be 11 or 15. The one at 1,211 has to be 14 or 23. At 1,332 it’s 7 or 24. Even if you get to rename the whole alphabet, you need three different letters for those three words.

Sometimes a printed F works either way. We tried each table with every valid starting prime and every way to copy the Fs. Those 1,996,714,368 combinations give us 176 different lists of one-rune words. Every list uses at least eight letters. At best, three of the 15 words read A or I. Pick any two letters you like and the best you can do is six.

Neither opening fits the spelling we see in the solved pages.

### What if only the first three words match?

I went back to 14 runes and gave the fourth word complete freedom. This time I required all 15 one-rune words to read A or I in the usual rune alphabet. We tried all 1,503,360 alignments again. None worked.

To check the program, we took the earlier example that starts at prime 11. We changed just the 15 short words to encrypt A or I, keeping every F in place. Both programs found the planted key.

That still leaves room for two matching words, a change of alphabet or a different cipher. We haven’t translated either quotation.

## December 15, 2026, every pilgrim

[Page 56](https://github.com/relikd/LiberPrayground/blob/main/pages/solved_p56_an_end.txt) gives us three words that would fit the start of either quotation. EVERY has five runes, PILGRIM has seven and TO has two.

We can get as far as EVERY PILGRIM T on either page if we test them separately. The O breaks it. On page 40 the reason goes all the way back to the sixth rune.

### Why the O fails

Keep the same prime table rules, with any of the first 12,956 primes as the starting point for the section. Let the one-rune words be anything at all. For now, each slot the phrase leaves blank can even take a different value every time it comes up.

On page 53 there’s no way to fit EVERY PILGRIM TO. On page 40 there’s one place in the prime list where it still looks possible. The quotation has to start at index 3,561, counting from zero. Fourteen letters fix twelve of the shifts.

Now pick a value for one of the empty slots, number 15, and keep it fixed.

![Only shift 23 works after EVERY PILGRIM TO. It fails at the sixth rune on page 40.](/images/cicada-3301/slot-fifteen.svg)

The 171 runes before the quotation allow 20 choices. The 3,131 after the phrase allow just one. Try that one, 23, and work backwards. By the sixth rune there’s only one prime index left, 3,396. Its prime has remainder 15 when divided by 29.

The page shows D, worth 23. Take away 23 and you get zero, or F. Under the rule we borrowed from page 56, an F in the message would have gone straight onto the page as F.

There’s an example in the download where the first 13 runes match and all 3,316 runes encrypt back to the page. The next rune is ING. We got EVERY PILGRIM TING.

### Could they share just the first two words?

We also finished the test we left open above. Put back the rule that all 15 one-rune words read A or I. Let the first two words of the quotations be anything, as long as they’re the same in both places. Two programs tried all 1,503,360 alignments. Neither found a fit.

What if the openings are different? We took the solved sections one at a time and found only two adjacent pairs with lengths five and seven. One is EVERY PILGRIM. The other crosses the break between WARNING and BELIEVE. We tried each pair at each quotation, leaving the other quotation free. With the A or I rule, all four attempts failed.

We still don’t know which cipher these pages use.

## December 15, 2026, a word called B

The master asks a man who he is. The man says he’s a professor. The master’s reply starts with THAT IS WHAT YOU DO NOT. Keep reading and you get WHO YOU ARE.

Could the unsolved pages repeat part of the professor’s story? We could make the last six words of [pages 3–7](https://raw.githubusercontent.com/relikd/LiberPrayground/719380ebee0523ad7f2fbf389c6f960d51bea5a4/pages/p3-7.txt) read THAT IS WHAT YOU DO NOT. We even got all 1,145 runes to encrypt back to the page.

The catch is 43 runes before THAT. There’s a word there that has to read B.

### Where the B comes from

We used the same prime table. Divide the current prime by 29 and use the remainder to pick a slot. Each slot holds a fixed shift. This time we could also multiply each letter by a number from 1 through 28 before adding the shift. We had to stick with that multiplier for the whole section. An F in the message still goes straight onto the page without using a prime. We tried every starting prime from index 0 through 12,955, counting 2 as prime number zero.

There are 29 pairs of six-word passages with matching word lengths, one passage solved and one unsolved. We kept the word breaks and section boundaries but ignored other punctuation. In relikd’s transcription there’s a blank line between the words we’re calling THAT and IS.

Of the 7,637,644 combinations left to check after accounting for the Fs, just one worked. The multiplier is 11 and THAT starts at prime index 4,033. That’s as long a passage as we can borrow under these rules. Seven words would give us two overlapping six-word matches.

![The O in DO forces a shift of 24. For the earlier one-rune word, only B prints the observed 8.](/images/cicada-3301/one-b.svg)

There’s no printed F between the lone word and the O in DO, so we know exactly how far to count back. The two primes land in the same slot. The O is worth 3. Eleven times 3 gives 33. Add 24 and we get 57, which leaves the 28 we see on the page. Now use that same 24 at the earlier word.

All 27 one-rune words in the solved pages read A or I. If that holds here, the six words are out. Even if we accept B, the word just before THAT has to fit `? ? W D ? AE ? AE O ? I EO`. None of the 48,500 twelve-rune spellings in our list fit.

### How far can we get with A or I?

Five words. On pages 0–2 we can put HERE THE MAN WAS GETTING into the text and get all 729 runes back. The next word comes out DD. DD is in the word list. Look two words before HERE, though, and we need `OE ? P IA ? C S ?`. None of the 84,602 eight-rune spellings work.

We tried every five-word match. Of 53,101,916 combinations, 25,317 got through the first checks with A or I. We gave each nearby word a separate chance to fit, even letting the guesses disagree with one another. Every combination failed on at least one word.

Change the dictionary and those results could change. The lone B follows from the six-word guess and the cipher rules alone. We still haven’t deciphered a new page.

## December 15, 2026, three letters at a time

What if the professor has nothing to do with it?

We dropped the six words and let each one-rune word stand for any letter the cipher allows. The last 43 words of pages 3–7 give us 180 runes without a single printed F. That means we can count straight through the primes, one per rune, with no pauses.

I wanted to see how little we could ask of the dictionary. Take two positions in a word. Can we find a spelling of the right length with those two letters in those two places? Do that for every pair. Each pair can use a different spelling.

There are 405 pairs to check. Here’s what happened at word 226, counting from one at the start of page 3.

![CSC, CUG and MSG supply all three pairs of CSG. No spelling in the list supplies the three letters together.](/images/cicada-3301/three-pairs.svg)

We got CSG with a table that passes all 405 checks. The C and the S can come from CSC. Keep the C and borrow the G from CUG. MSG gives us the last two letters. The list has no CSG.

We tried 363,496 combinations of starting point and multiplier. **313,042 passed the pair test.** Then we asked about every group of three positions in each word, still letting each group use a different spelling. Two-rune words still had to pass the pair test.

**None passed.** We didn’t have to ask for a single complete word longer than three runes.

So even if we throw out the professor’s story, this prime table can’t give us 43 words that all fit the list. A missing spelling could change that result. We don’t know how many exceptions it would take across the full range of starting points and multipliers.

### Could one missing word explain it?

We let the dictionary miss any one word. We still counted its runes when we stepped through the primes. The one-rune word was already free, so that left 42 places to try.

We divided the 42 words into 14 groups and let the program ignore a whole group at once. If it still couldn’t find a table, putting back all but one of the words in that group couldn’t help.

Every group failed at every setting. That covers all 15,266,832 ways to choose a word, a multiplier and a starting point.

So we’d need exceptions in at least two places for this cipher to work. Those could be two appearances of the same word. We haven’t shown that two would be enough.

## December 15, 2026, rune 64

Count the runes in `DIUINITY` and `FIRFUMFERENFE`. You get eight and thirteen. Those are consecutive Fibonacci numbers. [The number square on page 15](https://cicadanotebook.com/sessions/3.html) uses Fibonacci numbers to pick out primes. Could we get the keys back if we knew only their lengths?

Write eight numbers on one strip of paper and thirteen on another. Subtract one number per rune, wrapping around at 29. When you reach the end of a strip, pick either one and go back to its first number. You can start partway through the first strip.

We took 63 encrypted runes from *Welcome* and 61 from the second koan and stuck them together. We kept the word breaks. We gave the program the two lengths and a word list. It had to work out which numbers to put on each strip and when to switch. Every word of two or more runes had to match a spelling in the list. A one-rune word could be anything.

Of 86,653 ways to lay out the strips, two worked.

![Starting the second key at rune 64 gives A. Starting at 65 gives O. The other 123 runes agree.](/images/cicada-3301/rune-64.svg)

Both answers gave us the same two keys, starting partway through each word. Read `NITYDIUI` from the D and you get `DIUINITY`. Read `ERENFEFIRFUMF` from the F just before I and you get `FIRFUMFERENFE`.

We knew which reading was right because we’d made the cut just before `A UOICE INSIDE YOUR HEAD`.

Then we put each piece back in its original passage and repeated its key out to both ends. This time we left the dictionary out. Every original F has to print as F without using up a key letter. Other letters can also print as F, so we tried both possibilities wherever we could.

That left 3,840 ways to read *Welcome* and six for the koan. Of the 710 runes outside the two pieces, **484 came out the same every time**. All 484 matched the [published readings](https://github.com/Wulfic/Cicada3301-Liber_Primus/blob/521cb08a689d2159cf54e3c569fd59588601f875/MASTER_TRACKER.md). One stretch of 107 in a row included `WIDSOM`, just as the book spells it.

If we give the program the 13 places where the original solvers paused, it gets all 710. That includes the 13 Fs we just gave it.

We tried the same two lengths on eight stretches of the unsolved pages. We let each stretch have its own pair of keys. We even let the writer multiply every letter by a fixed number from 1 to 28 before adding the shift.

None of the 2,467,612 combinations of stretch, layout and multiplier gave us a full set of listed words. A spelling missing from the list could spoil a whole stretch.

## December 15, 2026, six places apart

I keep coming back to *circumference*. This time I’m interested in the two Rs.

[Other solvers noticed](https://raw.githubusercontent.com/pnotisdev/cicada3301/master/work/log/phase54_lag6_dissect.md) something odd about runes six places apart in the same word. Call the first rune’s number x. Subtract twice x from 24 and wrap around at 29. How often do you get the second rune?

We got 80 matches in 1,290 pairs. Guess uniformly and you’d expect about 44. When the two runes belonged to different words in the same section, we got 401 matches in 11,612 pairs. You’d expect about 400. [A follow-up](https://cicadanotebook.com/dec-14-2026.html) found the effect even after removing words with matching runes five places apart.

Suppose the two Rs in *circumference* printed as different runes. Imagine a key with six slots. Each slot has its own multiplier. Count from H, number 8, multiply that distance and count the result from H again, wrapping around at 29. When you come back to a slot, apply the rule above to what it would have printed last time for the same letter. If the first R printed as F, number 0, the second would print as A, number 24.

We let the writer scramble the alphabet all over again for each word before applying the key. Once we undo the key, both Rs in this word still have to match. So do all three Cs. We can count those pairs even if we have no idea which letter is R.

![The Rs in CIRCUMFERENCE sit at 3 and 9. The six-slot keys can give us at most 885 pairs of equal letters that don’t touch.](/images/cicada-3301/six-apart.svg)

We counted matching letters within each word, leaving out immediate neighbours because [identical neighbours are unusually scarce](https://github.com/Leo-Y-Zhang/LiberPrimusAnalysis). The printed text has 748 pairs. We let the key start over at each word, run right through the book or restart at section breaks. We also tried changing the arithmetic.

**The most we could get was 885.** Two programs using different transcriptions agreed. We got 885 by starting over at section breaks and using the original rule.

I wanted to know how many pairs to expect in 2,896 words. We took seven texts from earlier Cicada clues. For every word in the unsolved pages, draw a word of the same rune length from those texts. The average comes to 1,014 pairs. Out of a million books made up that way, we’d expect about 37 to have 885 pairs or fewer.

We tried five other ways to spell the words in runes. Each still gave us an average above 1,000. Real authors don’t pick each word independently. I’d take the gap as a reason to look for another explanation for those 80 matches.

We also tried to recover the six numbers in twelve passages we encrypted ourselves. We told the program how to count and which arithmetic to use. It got all six numbers right in eleven cases. In the twelfth, the real key gave us 1,020 pairs. A wrong key gave us 1,021.

## December 15, 2026, two pairs on page 27

Look at the second word on the fifth line of [page 27](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/27.jpg). Count the red line as the first.

![The fifth and sixth runes are both O. Six places later, the eleventh and twelfth are both E.](/images/cicada-3301/two-pairs.svg)

O is rune 3. Subtract twice 3 from 24 and you get 18, the rune for E. That one word accounts for two of the 80 matches we just counted. I’m using O and E to name the runes. I don’t know what the word says.

[One proposal, R3](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/log/phase57_mechanism.md), tries to explain why we see so few doubles in the book. Whenever the cipher would print the same rune twice in a row, change the second one. Where possible, use the rule from six places back to pick its replacement. After that, slip a spare rune into some words. That can put doubles back in.

R3 did well at predicting how many doubles we’d see. I wanted to know if it could put them in the right places.

[The program](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/phase57_mechanism.py#L74-L116) allows at most one spare per word. Try crossing out any rune in the diagram. You’ll have two Os together, two Es together, or both. **That one word rules out R3 as written.**

Two other places give us trouble. A word needs at least two runes before it can get a spare, so a word that ends up with two can’t have one. On line nine of [page 35](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/35.jpg), there’s a whole word spelled `ᚦᚦ`. On line five of [page 4](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/4.jpg) we get `ᛋᚷ · ᚷᚣ`. The Gs on either side of the dot count because R3 checks across spaces.

We wrote a [checker](/downloads/cicada-3301/two-pairs.txt) to try every legal place for a spare. The best it could do was get rid of 83 of the 86 doubles. If we allow a spare in a one-rune word too, we can get rid of 85. We still have one pair left on page 27.

[Other solvers had already counted](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/log/r4fix_s13_tsites.md) one match out of 80 that ends in a double. It’s the last E in the diagram. Two other proposed rules, R4 and R7, let some doubles through. In both, a spare can’t match its left neighbour, and neither can a replacement. That means the cipher produced the last E on its first try.

R7 only puts spares at the end of a word. The checker lists 18 words at least three runes long that end in a double. If we try R7, we can keep all 93 runes in those words.

### How we got PALEOBIOLOGY

I went back to the idea of using the solved pages as a circular key. What if we’d lost our place in the key because we were counting a spare rune?

I took all 25 words of 12 to 14 runes on the unsolved pages. For each word the program could pick a new key, start anywhere and either count the spare or skip it. With the six-place rule for breaking up doubles, we couldn’t find a spelling in the word list for any of the 25.

Then I let the program replace the second rune of a double with anything it liked. We got seven spellings for four words. My favourite was PALEOBIOLOGY.

On [page 9](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/9.jpg), look for a word that starts with `ᚪᛋᛡᚦ` at the end of a line. For the key, take the last four letters of INTELLIGENCE and keep going into IS HOLY FOR.

![PALEOBIOLOGY takes one spare and five changes. At position 7 the rule gives 5 and the page has 15.](/images/cicada-3301/paleobiology.svg)

Count EO as one rune and subtract the key from the guess, wrapping at 29. P minus E gives 13 minus 18, or 24. We put in a spare at 3 and pass over the C in the key. Then we get four 2s in a row.

Look at the last of those 2s. We just printed a 2, so we can change this one. The six-place rule looks back to the 24 at the start. Subtract twice 24 from 24 and wrap around. You get 5. We need 15. We also have to break the rule at 9 and 12.

Even if we allow all five changes, every key we found for PALEOBIOLOGY fails on the very next word.

The longest run started with DISRELATION on [page 22](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/22.jpg). We could find spellings for seven more words before the key failed. One way to read the eight was `DISRELATION WI LING GET TOETOE TLR CHIA WU`. The word list accepts TLR.

## December 15, 2026, five shifts and a spare

The word that spoiled this one starts with the last rune on the first line of [page 55](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/55.jpg). Read across the line break and stop at the first dot. You get `ᛒᛠᚠᛉᛁᛗᚢᚳᛈᚻᛝᛚᛇ`.

I’d been wondering why we sometimes see the same rune five places apart, and sometimes see [a particular bit of arithmetic](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/log/phase54_lag6_dissect.md) connect two runes six places apart. Other solvers have tried [a five-place cycle](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/log/phase10_skeleton5.md) and [a way to break up doubles using either distance](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/log/phase25_mechanisms.md).

Suppose we have five shifts and use them over and over. Two Rs five places apart get the same shift. Slip a spare rune between them and now they’re six places apart. What if that spare also tells us to change the alphabet for the rest of the word?

I tried all 812 ways to multiply a rune number by a nonzero number and add a constant, wrapping at 29. Only that change of alphabet had to stay the same from word to word. Each word could pick its own five shifts, and whenever the next rune would make a double we could print anything we liked.

The unsolved pages have just three words of 14 runes, on [13](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/13.jpg), [25](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/25.jpg) and [43](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/43.jpg). The familiar `24 − 2x` didn’t work for any of them. Two other formulas worked for all three.

![The four words leave 102, 13, 2 and finally zero formulas in common.](/images/cicada-3301/five-shifts.svg)

Even the cheaper of the two, `6 − 2x`, took 18 changes to break up doubles in 42 printed runes. Then we tried the four words of 13 runes. Three accepted every formula. The one on page 55 accepted 734 and rejected both of ours.

I tried letting each section choose its own formula. For the three long words on pages 43, [52](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/52.jpg) and 55, that left 104 choices. I couldn’t get any of them to reuse the same five shifts, even if I let each word rearrange the five numbers, multiply them all by the same amount and add a constant.

All of this depends on the dots marking words and on our word list having a spelling for each one. We still don’t know what the word on page 55 says.

### What if the key never repeats inside a word?

I wanted a check that didn’t depend on a dictionary. So I went back to counting pairs like the two Rs in *circumference*.

This time I gave every position its own setting. Fourteen is enough for the longest word. We start over at each word and count from either the beginning or the end, using the same direction throughout. Each word can still have its own scrambled alphabet. I left out the spare runes and the trick for breaking up doubles.

With H as the centre, we could get 914 matching pairs. Trying every centre and a separate version using addition gave us a maximum of **929**. A second program got the same answer from another transcription.

![The largest possible count is 929 pairs. Drawing words of matching lengths from the seven clue texts gives a mean of 1,014.](/images/cicada-3301/fourteen.svg)

There’s a catch in that curve. If a word occurs fifty times in the clue texts, I gave it fifty chances to get picked. Give each distinct rune spelling one chance and the share of draws with 929 pairs or fewer goes from 0.51% to 3.49%.

The ceiling of 929 comes from the runes on the page and the rules we tried. How surprised I should be by that number depends on what I think the writer would have written.

## December 15, 2026, moving the alphabet

If I move every rune in a section one place along the alphabet, every double stays a double. Every pair of matching runes five places apart still matches. What happens to the [rule other solvers found for six places apart](https://github.com/pnotisdev/cicada3301/blob/15200c67abee106913ba01ff504c5b6e88d16cc7/work/log/phase54_lag6_dissect.md)?

Take 0 and 24. They fit the rule because 24 minus twice 0 is 24. Move both along one place and you have 1 and 25. Now the rule gives you 22.

The arithmetic has a centre. Put your finger on H, rune 8. Take the distance from H to the first rune, go twice as far the other way and wrap around the alphabet. That’s `8 − 2(x − 8)`, or `24 − 2x`. When I move an entire section one place, all its matches move from centre 8 to centre 9.

![Centre 8 gives 6, 6, 10, 13, 5, 11, 9 and 20 matches in the eight long sections.](/images/cicada-3301/section-rotations.svg)

Imagine sliding each row of that chart sideways, wrapping the numbers around the ends. I wanted to know how often the rows would line up as well as they do in the book.

I’d already seen the result for H. It seemed a bit rich to ask what the chances were of picking that exact rune, that multiplier and that distance. So we tried all 29 centres, 27 multipliers and all 13 distances that fit inside a word. For each combination we counted how often independent shifts of the eight rows could give it at least as many matches as it got in the book.

**The six-place rule came first out of 10,179.** Of the 17,249,876,309 ways to line up the rows relative to one another, 44,363,952 gave a result at least that unusual somewhere in the search. That’s about one in 389.

When I left out section 13, a rule for runes ten places apart took first place. It got twelve matches in the other sections and zero in section 13. The six-place rule got eleven there. It won the other seven rounds.

That one in 389 covers this particular search. It can’t account for everything people tried before spotting the pattern. It gives me a reason to keep the sections on the same alphabet while we work on the next clue. I still can’t read them.

## December 15, 2026, astrolabical tea

One of the keys gave us `ASTROLABICAL TEA`. I’d asked if we could use the parts of the book we can read as a key to the rest of it. Apparently we can get as far as a drink.

We’re back at the [two pairs on page 27](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/27.jpg). Imagine a dial with all 29 runes around the edge. Each letter of your message tells you how far to turn the dial. Write down the rune you land on. If you stay put, you write the same rune twice.

[Leo Y. Zhang suggested](https://github.com/Leo-Y-Zhang/LiberPrimusAnalysis/blob/c0875c8df069245d83d576243696a8d2f0faacc4/docs/REPORT.md) that EA might mean stay put. Doubles in the unsolved pages are about as rare as EA in the pages we can read. Zhang also pointed out that they tend to turn up in different places in a word.

On page 27 we have two Os together, then two Es at the end of the same word. That puts EA in positions 6 and 12. **None of our 48,500 twelve-rune spellings has EA in both places.**

The Mac has a list of compound words in `/usr/share/dict/web2a`. Line 7,055 on this one says “book-leaf trachea”. Take out the hyphen and the space, let C stand for CH and you get `B O O C L EA F T R A C EA`. With that one addition we can put EA at every double in the book’s unsolved sections, provided we get to pick each word separately.

Can we get those words out of the same key?

We tried all 29 runes in the role of EA. We made a circle out of each solved section and another out of all nine together. We tried every place to start and every fixed jump around each circle, using both the printed runes and the decoded ones. Eight settings gave us a word that fit the whole run of twelve. “Book-leaf trachea” didn’t make it.

![Eight settings give six readings of the long word on page 27. All eight miss the word before it.](/images/cicada-3301/zero-step.svg)

In `ASTROLABICAL` the dial stops on both Ls. Carry on with the same key and you get `T EA`. Go back four letters and you get `TH EO OE J`.

That’s where all eight settings failed. **None could read the word before it** with the same list and the same key. An unusual spelling or a key that starts over at each word could get around that test. I wouldn’t count the tea.

I was giving the previous word a lot of say in this. So we let all eight keys run for another 1,431 runes. There are 126 words of five runes or more in that stretch. Each key missed all 126. For comparison, the original word list alone recognizes 225 of the 228 words that long in the parts we can read.

### What if the key starts over at every word?

Take two words of the same length. Suppose the key adds 17 to the second letter of each. Subtract one result from the other and the 17 disappears. Keep going down the two words and you can test a key without knowing a single letter of it.

We picked a pair in each of the eight long sections, leaving page 27 out. We even let each word have its own extra shift on top of the key. **In all eight sections the first pair failed.** We could put any numbers we liked in the key and still couldn’t get two words from our list.

That leaves room for a different spelling, a different way of numbering the moves or a key that starts at a different place each time.

## December 15, 2026, the three missing initials

What if we let each word start anywhere on the circle?

I tried it on three ten-rune words in section 12, the part of the book that runs from [page 23](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/23.jpg) to [page 26](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/26.jpg). I left the first rune of each word out of the search. That gave me nine moves of the dial to work with and one move to check afterwards.

A key with twelve places gave us the endings of *shockproof*, *hemangiomata* and *whiskified*. All three are in the [word list](https://raw.githubusercontent.com/dwyl/english-words/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt).

![Three word endings fit SHOCKPROOF, HEMANGIOMATA and WHISKIFIED. The key gives B, OE and U where we need S, H and W.](/images/cicada-3301/three-initials.svg)

Take *shockproof*. The last printed rune of the preceding word is G, number 6. The first rune of our word is F, number 0. On a dial with 29 places that’s a move of 23. Put that move through the key we just found and it gives us a B. We needed an S.

The twelve-place key got all three initials wrong. With thirteen places we got another 97 matches for the three endings. Four could supply a first letter that made a word in the first spot. Two could do it in the third. **All 98 missed the middle word.**

Maybe we should have started the dial over as well. That would make the move from G to F irrelevant. So we kept the initials out and tried three more words from the same section. Each could start anywhere on the key and have its own extra shift. None of the 98 settings could read even one of them.

Across the eight long sections we tried every key length from 1 through 13. Section 12 was the only one where three endings fit. The conclusion depends on how we number the moves, where we put the spaces and what we accept as a word. I still can’t read section 12.

## December 15, 2026, multiples of nine

For once I can leave the dictionary shut.

Take three runes in a row inside a word. They give us two moves of the dial. Suppose the first move is 2 and the next is 6. That’s a difference of 4. It’s also a ratio of 3. If we find another pair of moves, 3 and 7, the differences match. If we find 3 and 9, the ratios match.

I wanted to know how far apart those matches tend to be. Say the key goes round every 81 places. Look at pairs of results 81 places apart, 162 places apart and so on. Do they agree more often than we’d expect from the rest of the section?

We tried both tests in each of the eight long sections. For each test we kept the period that scored highest. Here’s what caught my eye.

![Eight of the sixteen leading periods divide evenly by nine. In section 11 the two tests pick 81 and 72.](/images/cicada-3301/multiples.svg)

**Eight of the sixteen numbers are divisible by nine.** Section 11 gave us 81 and 72. In section 12 the numbers were 180 and 162.

I picked nine after I saw the numbers. So I shuffled the moves, keeping each word’s internal sequence together and swapping it with one of the same length and the same pattern of stops. Then I let every number from 2 to 512 have a go at being nine.

At the original search limit, 44 of 8,192 shuffles produced a divisor that scored at least as well. But I’d also chosen how far to search. When I gave the shuffles three different limits to try, **131 of 8,192** did as well or better. That comparison covers the choices in this test. It can’t account for all the other patterns we’ve looked for.

I did get the dictionary back out. If the dial key repeats every 81 places in section 11, words 36 and 74 have to share eleven key positions. I couldn’t find a pair of spellings that agreed on all eleven, even with a separate extra shift for each word. At 72 places one setting survived the first pair of words and failed the next pair.

I can reproduce the row of numbers. I still don’t have a key.

### How many words could the dictionary have missed?

One bad pair is easy to explain. Maybe one of the words is a name. We’ve already seen BELEIUE on a solved page. How often would that have to happen?

I went back to section 11, pages 15 through 22. I kept the 78 words with at least seven runes and no identical neighbours. I let each word have its own extra shift and ignored what the key said about its first letter.

Take one of the settings that did best at 81 places. Words 36 and 74 can’t both work. Say I blame the dictionary for word 36. That leaves 74 and 210, and they can’t both work either.

![Only one word at most can fit in each group of three. That leaves at least four words unexplained.](/images/cicada-3301/six-words.svg)

Whichever word I keep, I have to let the other two go. The same thing happens with 360, 408 and 423. That’s four exceptions already.

We did the count across all 78 words, including groups where every pair works but the whole group fails. We tried 348 settings for each period. **Both the 81-place and the 72-place versions need at least 13 exceptions.** Adding the two word lists that came with my Mac brought those limits down to 11 and 12 respectively.

For comparison, the original list missed just one of the 106 words of seven runes or more on the pages we can read. The two samples could have different vocabularies. I’d need a good reason to expect that many unfamiliar words here before I’d bet on either key.

## December 15, 2026, the nine red runes

The warning at the front of the book tells us to leave the words and their numbers alone. Add up the four words THE MESSAGE CONTAINED WITHIN using [the primes assigned to the runes](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/decoded/DECODED-PAGES.md) and you get 72 + 425 + 421 + 115. That’s 1033, the sum of each row of the Wisdom square.

How easy is it to find a number that way? I could get all 13 distinct numbers in the square whose rows add up to 3301 by adding up consecutive words on the solved pages. Then I shuffled the words within each section. **20,627 of 32,768 shuffles** gave me all 13 numbers too.

There’s a shorter test on [page 15](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/15.jpg). Above the [number spiral](https://cicadanotebook.com/sessions/3.html) are nine red runes. The first four, ᚠᚢᛚᛗ, add up to 149. Subtract that from 3301 and there’s 3152 in the top row.

![The first word gives 149. The second gives 489, which becomes 463 if we subtract both groups of thirteen dots.](/images/cicada-3301/heading-sums.svg)

The second word, ᚪᛠᚣᛟᚪ, adds up to 489. That’s higher than any of the other 316 five-rune words on pages 0 through 55. The closest prime in the spiral is 463. I went back to the picture to see if I could account for the difference. There are thirteen dots at each end of the line.

I chose to subtract the dots **after** I saw the gap of 26. I left out the single dot between the words. And I only did it for the second word.

So I let either word add or subtract 1, 13, 26 or 27, or keep its sum. None of the 73 other printed pairs of four runes followed by five gave two matches. Ignore the spaces and 103 of the other 12,883 stretches of nine runes did. The next red word on the page adds up to 184 and misses even with that much leeway.

I still don’t know what the heading says.

## December 15, 2026, two answers for place 14

I tried ranking the red runes above the spiral. Give the four different runes in each word numbers from 0 to 3 in alphabet order. The first word goes 0, 1, 3, 2. The second goes 1, 3, 2, 0, 1. Draw the numbers in two rows, 0 and 1 above 2 and 3, and both words go clockwise around the square.

I wondered if that was how we were supposed to read the sixteen numbers below them. Then I realized I could leave all sixteen places blank and let the text fill them in.

Take the [section below the spiral](https://github.com/relikd/LiberPrayground/blob/main/pages/p15-22.txt). Count from the first red word under the ornament. Word 36 has thirteen runes. One guess from the dictionary, SCALLAWAGGERY, gave me a way to fill the first thirteen places.

![UNPOLITENESS needs 13 in place 14. CONGLOMERATION needs 6 in the same place.](/images/cicada-3301/sixteen-places.svg)

With that guess and one way of turning the runes into numbers, word 74 could read UNPOLITENESS. Word 77 could read CONGLOMERATION. Each reading works with SCALLAWAGGERY, but they disagree about the fourteenth number.

I let each word pick its own starting place and how far to jump each time, even backwards. I also let each word choose two multipliers, one for the rune and one for the key entry, and add a constant. The [checker](/downloads/cicada-3301/sixteen-places.txt) gives the exact rule.

With the two extra Mac dictionaries, 42 settings for word 36 worked with 74 and 77 separately. They gave 51 ways to put the guesses together. **All 51 disagreed somewhere.** The example above was the only one that missed by just one place.

Maybe word 36 is a name we don’t have. I took the five longest words without ᚠ, the letter that can pause the key, and tried every group of three. Six keys fit three words. None fit a fourth. All six missed both of the next longest words I’d set aside.

So this way of reading the spiral needs at least two exceptions in five words. The heading could still be telling us to do something else with the numbers.

## December 16, 2026, the two runes that trade places

Codex got DESTROY out of two different strings of runes, one on [page 40](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/40.jpg) and one on [page 53](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/original-onion7/53.jpg). It’s in [a passage we can already read](https://github.com/krisyotam/cicada3301/blob/main/liber-primus/decoded/DECODED-PAGES.md) about being prepared to destroy everything you own. The guess fell apart on a word one rune long.

I’d asked about reading in a circle. This time we put just one word on it. Pick an order that visits each position once and comes back to the start. Give each printed rune a number to add to the next letter of the message along that route. Wrap around at 29. Use the same table of numbers throughout.

Both pages have a quotation that starts with words of five, seven, two, three and four runes. Suppose the seven-rune words say the same thing. Look at the first two columns.

![The first two runes trade places. Only the changes in those two columns add up to zero.](/images/cicada-3301/swap-routes.svg)

Column 1 tells us to look up the shift for 13 on page 40 and the shift for 3 on page 53. Column 2 makes the opposite swap. If we take the same route on each page, the two places we land have to change by equal amounts in opposite directions. The original letters at those places are the same on both pages, so their contributions cancel when we subtract.

Only columns 1 and 2 do that. We’d go from 1 to 2 and straight back to 1. We could never get to 3.

So we let the pages take different routes. We tried all 34 distinct seven-rune spellings from the solved passages. We also let the cipher multiply each original letter by any fixed number from 1 to 28 before adding the shift.

**Only DESTROY worked among those 34 spellings.** It needed a multiplier of 26. Twelve pairs of routes gave us every printed rune back on both pages.

Now look at ᚩ, number 3. It occurs twice in the word on page 40. Both times it has to supply the same shift. Across the twelve answers that shift is either 8 or 28.

Further along in the same section, ᚩ stands alone. A one-rune circle goes straight back to itself. With a shift of 8, the original rune has to be ING. With 28, it has to be E. Every one-rune word we’ve read so far is A or I.

### What if the word is missing from our list?

We dropped the list and let each letter stand for any number. We asked only that the second, fourth and fifth words match their counterparts on the other page. The first and third could be entirely different. We gave every word its own route.

We checked the seven-rune word first, then the four-rune word, then the three-rune word. At each step the same table had to leave room for the 15 one-rune words in the section to have at most two readings, whatever they were.

| Words that have to match | Pairs of routes left across those words |
| --- | ---: |
| Second | 1,496 |
| Second and fifth | 162 |
| Second, fifth and fourth | 0 |

Both fifth words have ᚠ in the same place. Taking it out of both circles and copying it straight across leaves 91 instead of 162. Adding the fourth word still takes us to zero.

**Three different readings for the one-rune words are enough** to make the numbers work either way. The [checker](/downloads/cicada-3301/swap-routes.txt) prints both examples. Neither reads like English. We still don’t know whether those quotations start with the same words.

### Leaving both quotations out

I wanted to know how much of that result depended on my guess about the quotations. We took both of them out, all 28 words. We also dropped every one-rune word in the section and every word containing ᚠ.

That left 373 words of two, three or four runes on pages 40–55. A two-rune word gives us no choice at all about the route. Each rune has to supply the shift for the other. Three runes give us two routes and four give us six.

We went back to the arithmetic we’d used to get DESTROY. For each multiplier from 1 to 28, each of the 29 runes could supply any shift. We let every word pick its own route. The question was whether we could get a spelling from our list for every word.

The first 46 words we picked couldn’t agree on a table. We set them aside and found 32 others that couldn’t agree either. We kept going until we had six groups, with 46, 32, 35, 42, 43 and 40 words apiece. The [program](/downloads/cicada-3301/six-groups.txt) lists their positions.

Even giving each group a fresh table and multiplier didn’t help. Since no word position occurs in two groups, **at least six of those 238 words need spellings we don’t have** if this cipher is right. Six is a lower bound. We don’t know how many exceptions would actually make it work.

## December 23, 2026, where the dot falls

On the second line of [page 5](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/5.jpg), look for six runes followed by a dot and three more runes. On the sixth line of [page 47](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/47.jpg), it’s the other way around.

Line up the two pairs of words and the dot moves three places. The second and seventh runes stay put.

![Both rows have 15 in column 2 and 23 in column 7. The dot falls after rune 6 on page 5 and rune 3 on page 47.](/images/cicada-3301/printed-joins.svg)

Here’s why we were looking at those two runes. From the second rune it takes six steps to reach the seventh if you count the dot. Double 15 and add 23. You get 53, which leaves 24 when you divide by 29. That’s the same rule we tried inside long words.

[The earlier count by pnotisdev](https://github.com/pnotisdev/cicada3301/blob/main/STATUS.md) found 307 matches across a single word break. I wanted to know how many different breaks that bought us. A pair of long words gives the rule as many as five chances to work.

We got **301 different breaks**. At 295 of them the rule worked once. At six it worked twice. We checked all six against the scans. The other four are on [page 4](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/4.jpg), [page 9](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/9.jpg), [page 21](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/21.jpg) and [page 26](https://github.com/krisyotam/cicada3301/blob/ccb069b25cce2cf1aa590ce9bdc88a51715c6a0d/liber-primus/original-onion7/26.jpg).

There’s a wrinkle in “word break.” The count treats two consecutive rune words in the same section as neighbours even when a clause ends between them. Count only the ordinary single dots and you get 292 matches across 286 dots. All six doubles survive.

I picked the two examples in the diagram after seeing the results. They make the arithmetic easy to check. I still can’t tell you how to read any of the four words.

### A trip around Emerson

I went back to the two quotations on pages 40 and 53. Could we get either of them by going around [*Self-Reliance*](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2014/001-twitter/self-reliance.txt) in a circle, counting words this time?

That copy has 10,170 words if you split at anything outside A to Z. We tried every starting word and every step from 1 to 10,169. Even letting TH take up one rune in one word and two in another, **neither quotation matched all 14 lengths**.

Then we allowed up to one extra rune per word. Page 40 got 122 matches. Page 53 got exactly one.

Start at word 2,826 and advance 3,252 words at a time. You get HAND SHOULD NO WE WAY CONTINUAL TO OCCASION CREATED MY CARRIES WILL OWN THEM.

HAND needs an extra rune to fill five spaces. SHOULD needs one to fill seven. By the end we’ve had to add at least eight. And the route comes back to HAND after visiting just 1,695 of the 10,170 positions.

We shuffled the essay 512 times and repeated the search. **341 shuffles** gave us at least one way to fit page 53. I’d have been more impressed by that one match if we’d needed Emerson’s word order to get it.

## Run the checks

Save [Wulfic’s transcription](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) as `liber_primus_master.txt` alongside the [parable checker](/downloads/cicada-3301/parable-check.txt), [space checker](/downloads/cicada-3301/gap-period-verifier.txt), [fixed-jump checker](/downloads/cicada-3301/circle-verifier.txt), [line checker](/downloads/cicada-3301/line-permutation-check.txt), [jump checker](/downloads/cicada-3301/jump-check.txt), [prime wheel checker](/downloads/cicada-3301/prime-wheel-check.txt), [page 56 checker](/downloads/cicada-3301/page-56-check.txt), [last word checker](/downloads/cicada-3301/last-word-check.txt) and [one-rune word checker](/downloads/cicada-3301/thirty-check.txt). They’re plain text. Each checks the file’s fingerprint before it uses the data.

```sh
python3 -B parable-check.txt
python3 -B gap-period-verifier.txt
python3 -B circle-verifier.txt
python3 -B line-permutation-check.txt
python3 -B jump-check.txt
python3 -B prime-wheel-check.txt
python3 -B page-56-check.txt
python3 -B last-word-check.txt
python3 -B thirty-check.txt
```

Use Python 3.10 or newer. The first check re-encrypts 2,977 runes from the known readings before it tries the alternating jumps. The third checks the best fixed jump and an example with the fewest distinct one-rune symbols. To repeat the full count two ways, you’ll also need a C++17 compiler named `c++`.

```sh
python3 -B circle-verifier.txt --full
```

The one-rune word checker replays both examples and checks the pair on pages 27 and 55. To derive the 117 and 264 settings from scratch, use the same compiler and run the full search.

```sh
python3 -B thirty-check.txt --full
```

For the five words, save the [pinned word list](https://raw.githubusercontent.com/dwyl/english-words/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt) as `words_alpha.txt` beside `liber_primus_master.txt` and the [two-key checker](/downloads/cicada-3301/after-word-check.txt). It prints the possible multipliers for all ten pairs and tests all 16 ways to split the words between two keys.

```sh
python3 -B after-word-check.txt
```

Use the same two input files with the [missing shift checker](/downloads/cicada-3301/missing-shift-check.txt). It recovers the known key, tests the false lead on pages 34 and 35 and counts the 31 starts.

```sh
python3 -B missing-shift-check.txt
```

The [period checker](/downloads/cicada-3301/period-check.txt) uses those same two inputs. The first command checks the one-rune words and all five alignments for 377. The second also compiles a C++17 program with `c++` in a temporary folder. It checks the known periods of 8 and 13 before testing lengths 1 to 940.

```sh
python3 -B period-check.txt
python3 -B period-check.txt --full
```

The [continuous key checker](/downloads/cicada-3301/continuous-check.txt) uses the same transcription, word list and C++17 compiler. It checks the example on pages 0 and 13, keeps both known keys’ lengths and tries all lengths from 1 to 3,301. To test just one length, put it after the filename.

```sh
python3 -B continuous-check.txt
python3 -B continuous-check.txt 3301
```

The [heading checker](/downloads/cicada-3301/heading-check.txt) needs the same transcription and word list. It plants a key in three ordinary words, checks that it gets the key back and runs both tests. Python 3.10 or later is enough.

```sh
python3 -B heading-check.txt
```

The [starting position checker](/downloads/cicada-3301/offset-check.txt) needs the transcription, Python 3.10 or later and a C++17 compiler. It runs the planted test, compares the eight sections and checks the upper bound. The file includes the rune counts and instructions for checking them against the six source texts.

```sh
python3 -B offset-check.txt
```

The [shared key checker](/downloads/cicada-3301/shared-span-check.txt) needs the same transcription and word list, Python 3.10 or later and a C++17 compiler. It counts from zero at the first rune on page 0, including the nine-rune caption. It checks the longest matches, counts the exceptions needed at 3,301 and tries every place to interrupt the key. It builds and re-encrypts the examples, including two stretches long enough to cover all 32 cuts in the last test.

```sh
python3 -B shared-span-check.txt
```

The [instar checker](/downloads/cicada-3301/instar-check.txt) uses just the transcription and Python 3.10 or later. It searches the printed runes first, then uses the published solutions to check the key position and count the words that make a complete turn.

```sh
python3 -B instar-check.txt
```

The [copied F checker](/downloads/cicada-3301/copied-f-check.txt) needs Python 3.10 or later, a C++17 compiler called `c++`, the transcription and the word list. It reconstructs the 13-copy example, checks every conflict it uses and computes the upper bounds.

The [circumference checker](/downloads/cicada-3301/circumference-check.txt) uses the same two inputs and Python 3.10 or later. It checks the spellings, tries every starting letter of both keys and runs both ways of moving around a word.

```sh
python3 -B copied-f-check.txt
python3 -B circumference-check.txt
```

The [two-word checker](/downloads/cicada-3301/two-words-check.txt) uses the transcription, the word list, Python 3.10 or later and a C++17 compiler called `c++`. It recovers the keys, compares the possible readings, tests two messages with independently moving keys and checks the five longest words in each open section with long words. It prints the key positions for both examples in the table.

```sh
python3 -B two-words-check.txt
```

The [repeat checker](/downloads/cicada-3301/reject-check.txt) uses the same two files, Python 3.10 or later and a C++17 compiler called `c++`. Leave Python assertions on. It checks the two solved passages, the eight open pairs and two examples we made where the key skips twice in a row.

```sh
python3 -B reject-check.txt
```

The [two-lap checker](/downloads/cicada-3301/two-laps-check.txt) needs the same two files and Python 3.10 or later with assertions on. It adds up the square, checks that it catches two runs we deliberately put in the same place and verifies the lists of incompatible starts.

```sh
python3 -B two-laps-check.txt
```

The [four-key checker](/downloads/cicada-3301/four-keys-check.txt) is Rust. Save it beside the transcription and word list and run these commands in that directory. It uses only the standard library.

```sh
rustc --edition 2021 -O --crate-name four_keys four-keys-check.txt -o four-keys
./four-keys
```

It finds the four keys with ordinary advancement inside the two test words, allowing an F to pass through. It then permits retries when checking the readings and the gap in both directions. A separate search that also allowed retries while looking for the keys gave the same four.

For the spaces, save the [Rust checker](/downloads/cicada-3301/word-jumps-check.txt) beside `liber_primus_master.txt`. Make a folder called `books` there and save [Self-Reliance](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2014/001-twitter/self-reliance.txt) and [chapter I](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2013/001-232.jpg/book-of-the-law-I.txt), [chapter II](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2013/001-232.jpg/book-of-the-law-II.txt) and [chapter III](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2013/001-232.jpg/book-of-the-law-III.txt) of *The Book of the Law* in it. Keep the filenames.

```sh
rustc --edition 2021 -O --crate-name word_jumps word-jumps-check.txt -o word-jumps
./word-jumps
```

The checker groups lengths into 1, 2, 3, 4–5, 6–8 and 9 or more. It estimates rune lengths in the two English books by taking the longest listed spelling first. It counts actual runes in *Liber Primus*. The chart uses the `style` rows. Look for `ge_at_1` for the fixed jump and `ge_best` for the search. The `MI` rows measure how much one length tells us about the next without using Emerson. On the unsolved pages 800 shuffles matched or beat the best score on one circle and 939 did on eight.

For the dots, the [Rust checker for repeated runes](/downloads/cicada-3301/equal-joins-check.txt) needs only `liber_primus_master.txt`.

```sh
rustc --edition 2021 -O --crate-name equal_joins equal-joins-check.txt -o equal-joins
./equal-joins
```

It also checks the eight separate circles. With a free start in each one, the printed order still gives 23 matches. Of the other 6,435 jumps, going back 1,755 places on each circle comes closest with 57.

For the 86 pairs, save the [Rust checker for moving the dots](/downloads/cicada-3301/moved-dots-check.txt) beside `liber_primus_master.txt`. It counts offsets from zero. It also repeats the calculation separately on the eight longer sections.

```sh
rustc --edition 2021 -O --crate-name moved_dots moved-dots-check.txt -o moved-dots
./moved-dots
```

For the three solved passages, save the [Rust decoder](/downloads/cicada-3301/hidden-spaces-check.txt) in the same place. Add [Agrippa](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2012/006-two-book-codes/books/agrippa.txt), [the 2012 plaintext](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2012/003-subreddit/plaintext.txt) and [the Blake excerpt](https://raw.githubusercontent.com/neuroretransmit/cicada/ade9a02889ef8acbc8cde8edbfd0a785c369f4c3/2012/008-second-chance/the-marriage-of-heaven-and-hell-formatted.txt) to the four files in `books` from the circular jump test. Keep their filenames.

```sh
rustc --edition 2021 -O --crate-name hidden_spaces hidden-spaces-check.txt -o hidden-spaces
./hidden-spaces blind
./hidden-spaces check
./hidden-spaces open
./hidden-spaces open 3 retry
```

The first run prints the three readings without consulting the answers. The second compares them and tries the word counts. The last two test the open sections. The program first scores up to 112 runes, then takes up to three keys per rule and the viable prime settings into the longer comparison. The `hold` column gives the log likelihood of the later runes relative to a uniform guess. A negative number means the guess did better. This search can miss keys at the first cut.

For jumps that come home early, save the [Rust checker for the remaining jumps](/downloads/cicada-3301/early-return-check.txt) beside `liber_primus_master.txt`. It checks 64 possible positions for the first break at a time. Each number in `all-covered` counts how often every repeat in that group landed on a break.

```sh
rustc --edition 2021 -O --crate-name early_return early-return-check.txt -o early-return
./early-return
```

For the last chart, save the [Rust checker for the solved text](/downloads/cicada-3301/solved-keys-check.txt) beside the hidden space decoder. It uses the same files.

```sh
rustc --edition 2021 -O --crate-name solved_keys solved-keys-check.txt -o solved-keys
./solved-keys stream-six
./solved-keys stream-plant
```

Each run tries 20 rules per string. Advance one place per rune, take an extra step at a space, step back at a space, advance once per word or restart at each word. Try adding or subtracting the plaintext, with or without copying F unchanged. A copied F uses no shift. For the chart divide `best` by `later` and multiply by 100. The program computes `ln(upper bound / uniform likelihood)`.

Run `./solved-keys stream` to include Emerson in training on the unsolved pages. Run `./solved-keys open` for 813 shorter keys and the prime shifts from page 56. Both runs also came up empty.

For the title experiment save the [Rust heading checker](/downloads/cicada-3301/hidden-title-check.txt) and the [ERASER example](/downloads/cicada-3301/eraser-check.txt) beside `liber_primus_master.txt`. The optional `rank` run also needs the seven files in `books` used by the hidden space decoder.

```sh
rustc --edition 2021 -O --crate-name hidden_title hidden-title-check.txt -o hidden-title
./hidden-title
./hidden-title rank
rustc --edition 2021 -O --crate-name eraser eraser-check.txt -o eraser
./eraser
```

For the long words save the [Rust checker for prime remainders](/downloads/cicada-3301/prime-remainders-check.txt) with the same transcription and `words_alpha.txt` from the five-word test. The additional [divisor search](/downloads/cicada-3301/divisor-check.txt) uses the seven books. The `known` run shows where `IN END` came from. It chooses a key before comparing the answer. The `plant` run encrypts passages of Emerson held out of training. The `open` run tests the unsolved sections.

```sh
rustc --edition 2021 -O --crate-name prime_remainders prime-remainders-check.txt -o prime-remainders
./prime-remainders
rustc --edition 2021 -O --crate-name divisor divisor-check.txt -o divisor
./divisor known
./divisor plant
./divisor open
```

For the test with both ends hidden, save the [blank table solver](/downloads/cicada-3301/blank-table-check.txt) beside `liber_primus_master.txt` and `words_alpha.txt`. The first command after compilation hides both ends. The second tests the eight unsolved passages, allowing repeated shifts and all 28 multipliers.

```sh
rustc --edition 2021 -O --crate-name blank_table blank-table-check.txt -o blank-table
./blank-table title last
./blank-table open repeat all
```

For the [independent check](/downloads/cicada-3301/blank-audit-check.txt), save [the encrypted page](https://raw.githubusercontent.com/relikd/LiberPrayground/main/pages/p56_an_end.txt) as `p56_an_end.txt` and [the published reading](https://raw.githubusercontent.com/relikd/LiberPrayground/main/pages/solved_p56_an_end.txt) as `solved_p56_an_end.txt`. Keep `words_alpha.txt` in the same directory. The program opens the answer file after it finishes the search.

```sh
rustc --edition 2021 -O --crate-name blank_audit blank-audit-check.txt -o blank-audit
./blank-audit p56_an_end.txt solved_p56_an_end.txt
```

The [four-remainder search](/downloads/cicada-3301/four-slots-check.txt) uses `liber_primus_master.txt` and `words_alpha.txt`. Look for `REOCCURRING` in the output. The next line shows the eleven runes and their primes. The line after that gives the five runes that follow.

```sh
rustc --edition 2021 -O --crate-name four_slots four-slots-check.txt -o four-slots
./four-slots
```

For the four-word quotation test, save the [forward checker](/downloads/cicada-3301/four-openings-check.txt) beside `liber_primus_master.txt`. For the [reverse checker](/downloads/cicada-3301/quote-reverse-check.txt), save [pages 40–53](https://raw.githubusercontent.com/relikd/LiberPrayground/main/pages/p40-53.txt) and [pages 54–55](https://raw.githubusercontent.com/relikd/LiberPrayground/main/pages/p54-55.txt) as `p40-53.txt` and `p54-55.txt`.

```sh
rustc --edition 2021 -O --crate-name four_openings four-openings-check.txt -o four-openings
./four-openings 12956 17 controls
./four-openings 12956 17
rustc --edition 2021 -O --crate-name quote_reverse quote-reverse-check.txt -o quote-reverse
./quote-reverse 12956 17 p40-53.txt p54-55.txt
```

For the [five-word test](/downloads/cicada-3301/prime-quotes-check.txt), use the master transcription and `words_alpha.txt`. The two runs in the output treat the F in column 19 as an encrypted letter and as a copy, respectively.

```sh
rustc --edition 2021 -O --crate-name prime_quotes prime-quotes-check.txt -o prime-quotes
./prime-quotes 12956
```

For the [three-word example](/downloads/cicada-3301/three-words-check.txt), use `liber_primus_master.txt`. The checker tries five starting positions with the same table. It prints the copy positions, counting from zero, and checks all 3,316 runes for each working start.

```sh
rustc --edition 2021 -O --crate-name three_words three-words-check.txt -o three-words
./three-words
```

For a quick check of the 16-rune match, download the [33 tables](/downloads/cicada-3301/sixteen-tables.txt) and the [replay program](/downloads/cicada-3301/sixteen-replay.txt). Use the two page files above. The program checks a full round trip for each table and counts the ways through the section, including every possible choice at an F.

```sh
rustc --edition 2021 -O --crate-name sixteen_replay sixteen-replay.txt -o sixteen-replay
./sixteen-replay p40-53.txt p54-55.txt sixteen-tables.txt
```

To find the tables from scratch, use the [16-rune search](/downloads/cicada-3301/sixteen-search.txt), the reverse checker above and the [independent count](/downloads/cicada-3301/sixteen-tally.txt). Keep the master transcription in the same directory. The middle argument on the first search is a limit on calls at any one depth. This run finishes well below it. A run that prints `truncated` is incomplete.

```sh
rustc --edition 2021 -O --crate-name sixteen_search sixteen-search.txt -o sixteen-search
./sixteen-search 12956 20000000 16 > forward.log
./quote-reverse 12956 16 p40-53.txt p54-55.txt > reverse.log
rustc --edition 2021 -O --crate-name sixteen_tally sixteen-tally.txt -o sixteen-tally
./sixteen-tally forward.log reverse.log
```

The two searches write their results differently. The last program restores all 29 choices for the unused slot, checks that the tables agree exactly, then drops that slot and counts backwards from page 55. Look for `total=1996714368` and `patterns=176`.

For the three-word test with A and I, use the [forward program](/downloads/cicada-3301/short-words.txt) and the [reverse program](/downloads/cicada-3301/short-words-reverse.txt). The two runs with `plant` change only the one-rune words in memory. Both should find the table from the example at prime 11. Leave off `plant` to use the original text.

```sh
rustc --edition 2021 -O --crate-name short_words short-words.txt -o short-words
rustc --edition 2021 -O --crate-name short_reverse short-words-reverse.txt -o short-reverse
./short-words 5 20000000 14 plant
./short-reverse 5 14 p40-53.txt p54-55.txt plant
./short-words 12956 20000000 14
./short-reverse 12956 14 p40-53.txt p54-55.txt
```

For the short check of EVERY PILGRIM TO, save the [slot 15 program](/downloads/cicada-3301/slot-fifteen.txt) beside `liber_primus_master.txt`. It tries all 29 shifts at the one remaining prime index for the opening. In the line for shift 23, the program gets through 165 runes going backwards and all 3,131 going forwards.

```sh
rustc --edition 2021 -O --crate-name slot15 slot-fifteen.txt -o slot15
./slot15
```

The [phrase search](/downloads/cicada-3301/borrow.txt) recovers the 2,977 solved runes and checks each proposed opening against the whole section. The [independent replay](/downloads/cicada-3301/check-borrow.txt) uses the same two page files as the reverse checker. For a quicker run, save the [search output](/downloads/cicada-3301/borrow-log.txt) as `borrow.log` and skip the first two commands.

```sh
rustc --edition 2021 -O --crate-name borrow borrow.txt -o borrow
./borrow > borrow.log
rustc --edition 2021 -O --crate-name check_borrow check-borrow.txt -o check_borrow
./check_borrow p40-53.txt p54-55.txt borrow.log
```

Look for `test a=171 n=14`. Of 12,960 possible prime indices at the quotation, 2,363 agree with the proposed letters. Six can reach the start of the section, 384 can reach the end, and just one can do both before we fix slot 15. The section labelled `n=13` checks the shorter guess. In the replay at `h=3561`, the last number in the third word is 21, the rune for ING.

For the two matching words, use the [backward search](/downloads/cicada-3301/between.txt) and [forward search](/downloads/cicada-3301/confirm.txt). The first reads the master. The second reads the two page files. They cross the text between the quotations in opposite directions. The two short runs with `plant` should return the same 28 keys. In the full runs, 876,904 alignments have consistent shifts at the openings. The programs agree at each step down to zero.

```sh
rustc --edition 2021 -O --crate-name between between.txt -o between
rustc --edition 2021 -O --crate-name confirm confirm.txt -o confirm
./between 0 4 14 plant
./confirm 5 14 p40-53.txt p54-55.txt plant
./between 0 12955 12
./confirm 12956 12 p40-53.txt p54-55.txt
```

To check the B and the two Ds, save [pages 3–7](https://raw.githubusercontent.com/relikd/LiberPrayground/719380ebee0523ad7f2fbf389c6f960d51bea5a4/pages/p3-7.txt) and [pages 0–2](https://raw.githubusercontent.com/relikd/LiberPrayground/719380ebee0523ad7f2fbf389c6f960d51bea5a4/pages/p0-2.txt) beside the [Rust replay](/downloads/cicada-3301/one-b.txt). It uses an example table for each section. It also shows which letters the guessed words force on their own.

```sh
rustc --edition 2021 -O --crate-name one_b one-b.txt -o one-b
./one-b p3-7.txt p0-2.txt
```

For the [full search](/downloads/cicada-3301/echoes.txt) and the [three word patterns](/downloads/cicada-3301/word-mask.txt), use the same `liber_primus_master.txt` and `words_alpha.txt` as above. Each run of the search also checks 56 examples we made up, two for each multiplier.

```sh
rustc --edition 2021 -O --crate-name echoes echoes.txt -o echoes
./echoes 6 28
./echoes 5 28 words_alpha.txt
rustc --edition 2021 -O --crate-name word_mask word-mask.txt -o word-mask
./word-mask words_alpha.txt
```

The six counts on the last line give the pairs with matching lengths, the pairs still possible after checking Fs, the number of combinations tried, the ones that agree on all the shifts in the guess, the ones that can reach both ends of the section, and the ones that pass the last test. A combination counts the two word positions, the multiplier and the prime index at the guess. Different starts for the section can lead to the same combination.

For six words the last test requires A or I. For five we require A or I from the start and finish by checking words of two to twelve runes within five words on either side. Each trial fixes the shifts at the guess and at the word under test. An unassigned slot can take a different value each time we use it. A failure with that much freedom rules out every fixed table for that guess.

For the [pair and triple checker](/downloads/cicada-3301/position-check.txt), use `p3-7.txt` and `words_alpha.txt` from the previous test. The 965 earlier runes contain 26 printed Fs. That puts the first prime index for the last 43 words anywhere from 939 through 13,920, inclusive. Multiply those 12,982 possibilities by 28. The program counts a combination once if it finds any table that works.

```sh
rustc --edition 2021 -O --crate-name position_check position-check.txt -o position-check
./position-check pairs 12956 p3-7.txt words_alpha.txt
./position-check triples 12956 p3-7.txt words_alpha.txt
```

The pair run prints the first example. It starts at index 939 with multiplier 1. The offsets in that line are added to the printed values to read the letters. The checker looks up all 405 pairs again directly in the list of rune spellings. Both runs also check 28 passages made to fit the same word lengths.

The [missing word checker](/downloads/cicada-3301/one-skip.txt) uses the same two files. It first makes 42 passages, each with a spelling missing from the list in a different place. All 42 pass when we skip that word. They also pass when we skip its whole group. None pass with the full spelling check in place everywhere.

```sh
rustc --edition 2021 -O --crate-name one_skip one-skip.txt -o one-skip
./one-skip p3-7.txt words_alpha.txt
```

On the actual runes, `refined=0` means none of the groups needed to be split up to test the words individually.

For [the two strips](/downloads/cicada-3301/two-lengths.txt), use `liber_primus_master.txt` and `words_alpha.txt` in the working directory. We used the unmodified list. Each dictionary entry can have several rune spellings.

```sh
rustc --edition 2021 -O --crate-name two_lengths two-lengths.txt -o two-lengths
./two-lengths standard
./two-lengths extended
```

The first run checks 28 examples with deliberately mixed strips at their planted layouts. Section 100 is our splice. Counting words from zero, we used 62 through 74 of section 1 and 35 through 52 of section 5. The program starts at the right edge and tries all 21 slots. Going backwards, there’s only one previous slot unless you’ve reached the start of a strip. Then either strip could have come before it.

Look for `forced_correct=484/710`. The question marks in the outside readings show where the possible letters disagree. The program brings in the published keys and pause positions after calculating those possibilities.

For each long unsolved section we took the longest run of whole words up to twelve runes each with no printed F. We stopped at the first word boundary at or beyond 95 runes, or at the end of the run if it was shorter. We allowed F in the proposed spellings and advanced one slot at every rune. We left out the nine-rune caption. The standard run tries 88,129 layouts across the eight samples. The extended run tries those layouts with the other 27 multipliers.

For [six places apart](/downloads/cicada-3301/six-apart.txt), the first run needs only `liber_primus_master.txt`. The second also reads the seven files in `books` from the hidden spaces test.

```sh
rustc --edition 2021 -O --crate-name six_apart six-apart.txt -o six-apart
./six-apart bound
./six-apart
```

The program visits 20,221 pairs of positions. Modes 0 and 1 align the six slots at the start or end of each word. Modes 2 and 3 count through the whole text, 4 and 5 through each section. Modes 3 and 5 spend one extra step between words. All runes advance the key.

To see how the arithmetic works, number the alphabet from 0 to 28 and put your finger on H, number 8. Multiplying the distance from 8 by −2 gives `8 − 2(x − 8)`, or `24 − 2x`. The first six slots each get their own nonzero multiplier around that same centre. Every six steps we multiply the slot’s multiplier by −2. We also tried all 29 centres and every nonzero factor for the change. In a separate version the six slots add numbers instead, and after each turn we add the same increment to all six. A change common to all six starting slots can go into the word’s alphabet, so we can leave the first slot alone at the start.

That gives 87,417,852,822 settings, counting equivalent ones. For a given centre and change, a pair of letters only cares about the ratio of its two slot multipliers, or the difference in their additions. The search counts matches for each possible ratio or difference. When some slots are still unknown, it lets the remaining pairs take their best scores independently. If even that total can’t beat the best key so far, there’s no need to finish assigning the slots.

For the comparison, `style0` uses 20,279 word occurrences. The program counts how many pairs each one contributes and builds a distribution for each length. It adds those contributions one word at a time, drawing independently with replacement. A total above 885 can never come back down. Look for `le885=3.705877504e-5`. The other five spellings vary how we combine letters into runes. The `types` rows count each distinct rune spelling once. The controls use a different scrambled alphabet in every word.

For [two pairs on page 27](/downloads/cicada-3301/two-pairs.txt), put the file next to `liber_primus_master.txt` and run

```sh
rustc --edition 2021 -O --crate-name repair_sites two-pairs.txt -o two-pairs
./two-pairs
```

The checker tries keeping each word intact and removing one rune at every allowed position. For each possible last rune it keeps the lowest count of doubles so far, breaking ties in favour of fewer removals. That last rune is all the next word needs to know. It starts fresh at each section. It also runs the test with a fresh start at each word, which leaves two doubles. The program compares its answers with a direct count for every string of up to eight runes drawn from a two-rune alphabet, every way of placing spaces and all four versions of the rules.

For [the circular key with spare runes](/downloads/cicada-3301/circular-spares.txt), use the same `liber_primus_master.txt` and `words_alpha.txt` as above.

```sh
rustc --edition 2021 -O --crate-name filler_long circular-spares.txt -o circular-spares
./circular-spares
./circular-spares free
```

The program decodes the 2,977 known runes. Try each solved section alone and all nine together. Use the rune numbers, the corresponding primes, or the rune numbers with C changed to F. Read in either direction, adding or subtracting the key. That gives 120 streams and 71,448 places to start, counting duplicates. We also try both signs for the message and add any constant from 0 to 28. That’s 4,143,984 settings per word before choosing a spare.

A spare can go anywhere in a word of at least two original runes. It can’t equal the previous printed rune. It can advance the key or leave it alone. When a message rune would repeat the last printed rune, we can let it through or change it. The first run uses the six-place rule when the earlier rune is in the same printed word and the proposed replacement would break the double. Otherwise any different rune will do. The second run allows any different rune every time. Both runs check 156 examples with known answers.

Look for `h2 tick true start 3178` in the second run. The positions in the log start at zero, so h2 puts the spare in the third slot. The 42 matches include duplicates. For each one, `next` counts how many more words we could get with the same key, signs and constant. Each new word gets its own choice of spare. We accept any single rune as a word. The search allows several rune spellings per entry and adds the spellings in the solved text. An omitted word or a different spelling could change the result.

For [five shifts and a spare](/downloads/cicada-3301/five-shifts.txt), put the file beside the same `liber_primus_master.txt` and `words_alpha.txt`.

```sh
rustc --edition 2021 -O --crate-name spare_switch five-shifts.txt -o five-shifts
./five-shifts
```

Count from zero. Each word gets a multiplier a from 1 to 28 and five shifts. At position j calculate `y = a × plaintext[j] + shift[j mod 5]`. After the optional spare use `A × y + B` instead. Reduce everything modulo 29. A ranges from 1 to 28 and B from 0 to 28. A spare can go anywhere, even at either end, and doesn’t use a shift. A calculated rune can change only if it equals the last rune we printed, including across a word boundary.

The checker tries the rune spellings in the word list and the solved pages. For each possible spare position it works backwards. Each calculated rune had to be either the one on the page or its neighbour to the left. Compare positions five apart to cancel the shift, then check that every use of a given shift agrees.

Look for `S15 word 726`. The two formulas still in play before that word were `25x + 17` and `27x + 6`. The program also checks whether the shifts can repeat within a section. The last number in each `shared` array allows any permutation, nonzero scale and offset. It checks every matching set of shifts, including the ones that need extra changes to break up doubles.

The first lines compare the two distances on the same 1,290 positions. Leave out one long section at a time and rank the formulas on the other seven. At distance six, `24 − 2x` won outright all eight times. At five, copying the rune won outright three times and tied once. We already knew both patterns from this text. The last line checks 812 examples with known answers.

For [fourteen positions](/downloads/cicada-3301/fourteen.txt), the first command after compilation needs only `liber_primus_master.txt`. The other two use the seven files in `books` from the hidden spaces test.

```sh
rustc --edition 2021 -O --crate-name fourteen fourteen.txt -o fourteen
./fourteen
./fourteen books
./fourteen books plot
```

Pick one centre. Each position gets any nonzero multiplier on the distance from that centre, modulo 29. In the addition version each position gets any shift. Leave the first position alone because its setting can go into the word’s own alphabet. The two directions give us `2 × (29 × 28¹³ + 29¹³)` settings, including equivalents.

For each pair of positions that don’t touch, make a table of how many matches each relative setting gives. When we know some settings, give each remaining position its best score against the ones we know. For pairs with neither end fixed, take the best score separately for each pair. If even that total can’t beat the record, skip those settings.

The winner counts from the start, with centre 26. The program prints the multipliers and puts all 12,956 runes back. It doesn’t identify the scrambled alphabets. The chart uses `style0` and the next line labelled `types` gives the comparison. The last command prints the probability for each count through 1,250.

For [moving the alphabet](/downloads/cicada-3301/section-rotations.txt), put the file beside `liber_primus_master.txt`.

```sh
rustc --edition 2021 -O --crate-name section_alignment section-rotations.txt -o section-rotations
./section-rotations
```

Use the eight long unsolved sections. Section 10 is a caption with two short words. For a pair x and y in one word test `y = h + a(x − h)` modulo 29. The centre h runs from 0 to 28. The multiplier a runs from 2 to 28. Zero would erase the first letter’s contribution. With 1 the formula would simply copy it, and shifting the alphabet can’t change that count.

For a given multiplier, each pair has exactly one centre. Count them by section. Each section contributes one of its 29 counts under a random shift. Combine the eight rows to get the number of ways to reach or beat each total. The smaller that number, the higher the combination ranks. This lets us compare distances with different numbers of available pairs.

For six places, multiplier 27 and centre 8, the count is 80. Exactly 247,606 of the 29⁸ shifts reach 80 or more for that fixed rule. To repeat the whole search, keep the first row still because a common shift only renames the centres. For every distance and multiplier, find the first score whose count of shifts is at most 247,606. The checker marks every relative alignment that meets any of those thresholds, counting each alignment once even if several rules qualify.

Look for `mode 2` for the full comparison. Modes 0 and 1 keep the distance at six. Mode 0 also keeps the multiplier at 27. A second Rust program used another transcription, split the sections into groups and sorted the qualifying shifts. Both got the same three totals.

For [astrolabical tea](/downloads/cicada-3301/zero-step.txt), put the checker beside [liber_primus_master.txt](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) and [words_alpha.txt](https://raw.githubusercontent.com/dwyl/english-words/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt). The checker includes the one extra phrase so you can run it without the Mac dictionary.

```sh
rustc --edition 2021 -O --crate-name zero_step zero-step.txt -o zero-step
./zero-step
```

Keep the printed word breaks. Within each section subtract the preceding printed rune from the current one, modulo 29. The first rune has no predecessor. The 86 zeroes fall in 85 words. Give one plaintext rune the job of making a zero. Remove it and number the remaining runes from 0 to 27 in book order.

For a nonzero move d, try two ways of numbering the moves. Use d − 1 or the exponent e for which 2 to the power e gives d modulo 29. Set that number equal to `a × letter + b × key + c` modulo 28. Try all 12 invertible multipliers for each of a and b and all 28 constants for c. The key uses either the rune number or its Gematria prime, reduced modulo 28. Either advance the key on a zero or hold it still. Keep the same convention across spaces.

The search compares differences so that c drops out. Nine nonzero moves inside the word leave 174 matches across 83,900,000 walks, including duplicate streams. The move into the word cuts that to eight. Four pass on the right, zero on the left. The second Rust implementation used another transcription and checked all ten moves together. It got the same eight. The download also checks four examples with known words on either side.

The same download checks the later words and the eight pairs. For each long section take the longest length that occurs at least twice without a zero move into or inside the word. Skip the first word and, in section 13, the first 101 words to stay clear of page 27. Use the first two qualifying words in print order. Their lengths range from 10 to 13.

Ignore the first letter of each candidate spelling. For the rest, allow a separate key value at every position and an extra constant per word. Keep the move numbering, the special rune and the letter multiplier the same within a pair. Subtract across the two words to remove the key, then subtract the first remaining difference from all the others to remove the extra constant. Compare against the dictionary before adding the compound. The checker prints the selected word numbers and recovers a planted example in each section.

For [the three missing initials](/downloads/cicada-3301/three-initials.txt), use the same `liber_primus_master.txt` and `words_alpha.txt` as for the dial. Run without arguments for the twelve-place example. Add `all` for the full comparison.

```sh
rustc --edition 2021 -O --crate-name ring_trials three-initials.txt -o three-initials
./three-initials
./three-initials all
```

Keep the same eight pairs as in the previous test. For the third word, take the longest remaining eligible word no longer than the pair, breaking ties in print order. The first rune in each word is free. Count the second rune as the first key position used. With N as the zero move in the twelve-place example, remove N from the alphabet and number the remaining runes from 0 to 27. Multiply the sum of the letter number and key value by 27, add the word’s shift and reduce modulo 28. Raise 2 to that power modulo 29 to get the move.

The key is `12 22 15 3 0 27 20 20 19 2 24 20`. The starting positions are 0, 5 and 5. The shifts are 0, 22 and 16. Step back from 0 to 11 to check the first letter of *shockproof*. The key value there is 20. B has number 16 with N removed, so the exponent is 20 and the move is 23. S would give a move of 5.

The search tries all 29 choices for the zero move, both ways of numbering the other moves and every invertible letter multiplier modulo 28. Rotate the key so the first word starts at zero. That word supplies key values up to a constant. Require the second word to agree wherever the two overlap, allowing for its own constant. Try every value for any positions still empty. Each completed key gets a chance at every starting position on the third word.

The checker compares the search with direct counts on 54 small cases and recovers 208 planted examples. In section 12 it checks words 22, 64 and 109, then tries 124, 177 and 121. A separate Rust program checked all 98 matches on another transcription by trying every letter and shift. Counts refer to settings, so the same ending can occur more than once.

For [multiples of nine](/downloads/cicada-3301/multiples.txt), save the file beside `liber_primus_master.txt`. Run it once to get the sixteen periods. Add `all` to reproduce the shuffles.

```sh
rustc --edition 2021 -O --crate-name multiples multiples.txt -o multiples
./multiples
./multiples all
```

Use triples inside printed words. Discard any triple with a zero move. Take the difference of its two moves modulo 28 or their ratio modulo 29. For the latter the program subtracts base-two exponents modulo 28. A separate Rust calculation on another transcription compared ratios directly and got the same sixteen periods.

Try five ways to count positions. Advance at every rune, pause on zero moves, count an extra position after each word, skip the first rune of each word or skip its first two. Each test uses all five counts. For N usable triples the original range is 2 through the smaller of 512 and N/3, rounded down. The other limits use N/4 and N/2.

Let b be the fraction of all pairs of triples with equal results within that section and test. For a given period let T count pairs at a multiple of the period and M count the matches among them. Rank by `(M − bT) / sqrt(Tb(1 − b))`. The two tests can choose different ways of counting positions.

For each divisor d, count how many of the sixteen winners are divisible by d. Rank that count by the upper tail of a binomial distribution with 16 tries and probability 1/d. The shuffles tell us how often a score that good turns up anywhere in the search. The binomial calculation is just a way to order the scores.

Shuffle within sections. Keep the same zero positions within each word, including the move into the word. Score every divisor again after each shuffle. In a second run, also keep each word in its original quarter of the section by word count. That gave 17 of 4,096 at the original limit and 47 of 4,096 across all three.

For [the count of missing words](/downloads/cicada-3301/slot-cover.txt), use the same [transcription](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) and [word list](https://raw.githubusercontent.com/dwyl/english-words/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt). Save them as `liber_primus_master.txt` and `words_alpha.txt`. The program counts missing long words on the solved pages before it adds all the solved spellings to the list.

```sh
rustc --edition 2021 -O --crate-name slot_cover slot-cover.txt -o slot-cover
./slot-cover
```

Count every rune starting at the first word after the short caption on page 15. Use the difference test at 81 places and the ratio test at 72. For each nonzero move d the code is d − 1 in the first test and the exponent of 2 that gives d modulo 29 in the second.

Reserve one of 29 runes for a zero move. Number the others 0 through 27 in their usual order. Multiply that number by any of the twelve numbers from 1 to 27 coprime to 28. Add a shift for the key position and another for the word, all modulo 28. The result has to equal the move code. The diagram reserves TH and uses 11.

Look for groups of words that use the same six to eleven consecutive positions of the key. Subtracting one word’s codes from another’s cancels the key. Subtracting the first of those differences from each of the others cancels the word shifts. Check whether any choice of spellings gives the required differences for the whole group.

Each failed group needs at least one exception. The program finds the fewest words that touch all the failed groups, counting each word once. The remaining words might still disagree elsewhere, so the count gives a lower bound. The program also checks six examples made with known keys. A second Rust program checked every failed group against another transcription and repeated the count.

Add `proof` to print the failed groups as bit masks. Bit zero represents the first of the 78 words in reading order. To include the extra lists, run `./slot-cover extra` on a Mac with `/usr/share/dict/web2` and `/usr/share/dict/web2a`. Their SHA-256 hashes here were `be41ad97963bf8dabedd5871d5d691596175269d540956b0f9965a885c2bbab9` and `9313e251fee3e56204db2b284346d61c3a80ce613d7a077c5674f15f9cb33ab3`.

For [the nine red runes](/downloads/cicada-3301/heading-sums.txt), save the file next to [the transcription](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) named `liber_primus_master.txt`.

```sh
rustc --edition 2021 -O --crate-name heading_sums heading-sums.txt -o heading-sums
./heading-sums
```

For the first comparison, leave out the thirteen words written inside the Wisdom square. The remaining 726 solved words stay in their own sections. Start and stop at any word boundary, even if the phrase crosses punctuation.

For the second, start with Fibonacci indices 0, 1, 2, 3, 5, 8 and continue through 987. Count primes from zero, so index 0 gives 2. The numbers printed in the spiral are the absolute differences between 3301 and those sixteen primes. Start at the red 3299, go right and keep turning clockwise as the spiral grows.

The checker compares word sums with the primes used to build the spiral. The fixed test subtracts 26 from the second sum only. The flexible test allows the adjustments above, separately for each word. Exclude the caption itself and keep every comparison within one section. The program also tries all 126 ways to choose four of the nine positions for the first group. One passes the fixed test and three pass the flexible test. The dot counts come from the image. The transcription alone can’t tell you how many dots the artist drew.

For [two answers for place 14](/downloads/cicada-3301/sixteen-places.txt), save the Rust source alongside [liber_primus_master.txt](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) and [words_alpha.txt](https://raw.githubusercontent.com/dwyl/english-words/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt). The second run adds the same two macOS lists used for the count of missing words.

```sh
rustc --edition 2021 -O --crate-name sixteen_places sixteen-places.txt -o sixteen-places
./sixteen-places
./sixteen-places extra
```

Number the runes from 0 to 28. For position j in a word, starting at zero, the proposed reading is `(u*C[j] + h*K[(s+t*j) mod 16] + b) mod 29`. Every word chooses its own nonzero multipliers u and h, offset b, start s and step t. The sixteen numbers in K stay the same. With five words numbered 36, 74, 77, 418 and 423, even steps alone can’t fit three. An even step keeps you on one half of the key and no two of these words can share a half. For an odd step we can relabel the key so the first such word walks straight through it. The checker tests all the remaining choices.

To replay the figure, use (u, h, b, s, t) equal to (5, 1, 0, 0, 1) for word 36, (3, 7, 0, 6, 13) for 74 and (25, 5, 24, 1, 6) for 77. In CONGLOMERATION, use one rune for NG and one for IO. The figure counts places from 1. The program uses 99 for an unused place.

With the public list and solved spellings, 15 settings for word 36 give 23 combinations and one key fits three of the five words. Adding the Mac lists gives the 42 settings, 51 combinations and six keys in the article. The two words held back are 360 and 369. Another Rust program checked the expanded counts against the [second transcription](https://github.com/relikd/LiberPrayground/blob/main/pages/p15-22.txt).

For [the two runes that trade places](/downloads/cicada-3301/swap-routes.txt), save the Rust file beside [liber_primus_master.txt](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt).

```sh
rustc --edition 2021 -O --crate-name swap_routes swap-routes.txt -o swap-routes
./swap-routes
```

Count from the first word of page 40 as word 1. The quotations start at words 41 and 642. The single ᚩ is word 295. With a multiplier of 26, both 26 × 21 + 8 and 26 × 18 + 28 leave remainder 3 on division by 29. Rune 21 is ING and 18 is E.

The program numbers positions from zero. If position i leads to j, the printed value at j is the message value at j plus G of the printed rune at i, modulo 29. G can give two different runes the same shift. For the spelling test the message value is the original rune number times the multiplier.

For the test without spellings, subtract the equations at the same position on the two pages. The message value disappears. Each difference tells us how far apart two entries of G must be. Within a connected group of entries we can move all the numbers together. That leaves the distances between them unchanged.

At a one-rune word x, the message value is x − G(x). If a group needs three such values it fails the two-reading test. If it needs two, the distance between them around the shorter side of the circle must match every other group that needs two. We can then slide each group to put its values on the same pair of numbers.

Fixing the start of each seven-rune route leaves 720 orders on each page. Of the 518,400 pairs, 155,808 agree on the shifts before checking the one-rune words. We checked the counts independently against [a second transcription](https://github.com/relikd/LiberPrayground/blob/main/pages/p40-53.txt) and [the end of the section](https://github.com/relikd/LiberPrayground/blob/main/pages/p54-55.txt). The examples check the three pairs of words and the 15 one-rune words only.

For [the six groups](/downloads/cicada-3301/six-groups.txt), use the same [master text](https://raw.githubusercontent.com/Wulfic/Cicada3301-Liber_Primus/521cb08a689d2159cf54e3c569fd59588601f875/data/canonical/liber_primus_master.txt) and [word list](https://raw.githubusercontent.com/dwyl/english-words/20f5cc9b3f0ccc8ce45d814c532b7c2031bba31c/words_alpha.txt). The optional second run adds the Mac dictionaries.

```sh
rustc --edition 2021 -O --crate-name six_groups six-groups.txt -o six-groups
./six-groups
./six-groups extra
```

The first run includes spellings from the solved passages. It visits 20,243,765 partial assignments. With the two extra lists I got 20,659,616. Both runs accepted all 484 test words made by encrypting solved words with multiplier 11 and shift 2x + 5 for printed rune x.

Each group in the source starts with the order in which the program assigns shifts. The longer list gives the word positions, counting from 1 on page 40. If even one word has no spelling on any route, we can stop trying to fill in the rest of that table. A second program worked backwards from the spellings to the shifts and got the same counts with the extra lists.

Save the [word break checker](/downloads/cicada-3301/printed-joins.txt) beside the transcription.

```sh
rustc --edition=2021 -O --crate-name printed_joins printed-joins.txt -o printed-joins
./printed-joins
```

It prints the page, line and two pairs of rune positions for each double. It also asks how often two matches would land on the same break if we reassigned them. For example, among all six-rune words followed by three-rune words, keep the number of matches at each position in the second word. Deal out the matches for each position independently.

Across all word lengths that gives an average of 14.30 pairs of matches sharing a break. Keep the sections separate as well and it drops to 11.79. We counted six. This comparison moves marks on a tally sheet. It ignores which combinations of marks the runes can actually produce, and we chose what to count after seeing the pages.

For [the circular reading of Emerson](/downloads/cicada-3301/emerson-words.txt), save the linked essay as `self-reliance.txt`. The checker takes a few seconds to run.

```sh
rustc --edition=2021 -O --crate-name emerson_words emerson-words.txt -o emerson-words
./emerson-words self-reliance.txt
```

Each letter can stand alone. TH, EO, OE, AE, IA, EA, NG, IO, CK, CH, SH, PH, WH and ING can also take one place each. The checker starts with two neighbouring words in the quotation. Once you know where both came from in the essay, you know the step. The program checks the other twelve words and prints the source positions, counting from one.
