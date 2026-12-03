# Decision record

Name: Asad Al Mahmud
Roll: 1515
Repository URL: https://github.com/Asad-1515-DU/Agentic-SE-Retrieval

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.1 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | 0.76 | 0.67 | — (no-answer 0.60, stale 0.07, 0.1 ms/query) |
| words | 0.77 (+0.01) | 0.67 (-0.00) | date recall 0.40→0.50; table MRR 0.88→0.81; no-answer 0.60→0.20; stale 0.07 |
| stem | 0.77 (+0.01) | 0.67 (-0.00) | date recall 0.40→0.50; table MRR 0.88→0.81; no-answer 0.60→0.20; stale 0.07→0.04 |
| ngrams | 0.77 (+0.01) | 0.71 (+0.04) | date 0.40→0.50 (MRR +0.17); bangla MRR +0.08; course_code MRR +0.13; table MRR 0.88→0.80; no-answer 0.60→0.00; stale 0.07→0.13; 0.3 ms/query |

**I chose:** stem
**Because:** Recall@10 went from 0.76 to 0.77, and date recall went from 0.40 to 0.50. words, stem and ngrams all got the same Recall@10. stem is better than words because old, replaced notices come first less often (stale 0.07 to 0.04). ngrams had a higher MRR (0.71), but it never returns "no answer" (0.00) and shows old notices first more often (0.13).
**What it costs:** It returns "no answer" less often (0.60 to 0.20), and table questions rank a bit lower (MRR 0.88 to 0.81). It did not help the bangla→english or banglish questions.

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | — (no-answer 0.20, stale 0.04) |
| heading | 0.81 (+0.04) | 0.72 (+0.05) | banglish recall 0.60→0.80; date recall 0.50→0.70; MRR up for bangla (+0.08), course_code (+0.10), date (+0.23); no-answer 0.20; stale 0.04 |
| heading + add_title | 0.81 (+0.04) | 0.70 (+0.04) | banglish recall 0.60→0.80; date recall 0.50→0.70 (MRR +0.36); stale-slice MRR 1.00→0.73; no-answer 0.20→0.00; stale 0.04→0.07 |

**I chose:** heading, without add_title

**Because:** Recall@10 went from 0.77 to 0.81 and MRR from 0.67 to 0.72. Banglish and date questions improved. Adding the title gave the same recall but a lower MRR (0.70), never returned "no answer", and showed old notices first more often.

**What it costs:** Search returns one section, not the whole notice, so the agent may need to open the full notice for other details. add_title would have ranked date questions higher (MRR 0.65 vs 0.52).

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.81 | 0.72 | 0.1 | 0.00 |
| dense | 0.86 | 0.71 | 30.7 | 0.50 |
| hybrid | 0.89 | 0.72 | 9.4 | 0.33 |

**I chose:** hybrid

**Because:** It had the highest Recall@10 (0.89, against 0.81 for bm25 and 0.86 for dense). All date questions are found (0.70 to 1.00), plain Bangla stays at 1.00 (dense dropped it to 0.83), and some Bangla questions now find English notices (0.00 to 0.33). Dense was better on that last slice (0.50) but worse overall.

**What it costs:** It never returns "no answer" (0.20 to 0.00), old notices come first more often (0.04 to 0.11), and course_code and date answers rank lower (MRR 0.87 to 0.73 and 0.52 to 0.42). It is much slower than bm25 (about 9 ms against 0.1 ms in my run), and CI has to install the embedding model.

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.89 | 0.11 | misses: q015, q016, q017, q019, q024 |
| true | 0.87 (-0.02) | 0.00 (-0.11) | newly missed: q031 "CSE 4101 midterm date" (wants IIT-2026-088); q015, q016, q017, q019, q024 still missed |

**I chose:** false (do not hide replaced notices)

**Because:** Hiding lost q031 "CSE 4101 midterm date". IIT-2026-117 supersedes IIT-2026-088, but it only moves CSE 4115 to 15 December and says all other courses in 088 are unchanged. If 088 is hidden, the CSE 4101 date (14 December 2026) disappears and a 2025 schedule comes first.

**What it costs:** stale stays at 0.11 instead of 0.00, so an old notice can come first. The agent must check whether a newer notice changes what it found. I would revisit this if notices recorded which parts they replace.

## The club notice (IIT-2026-155)

The notice announces a programming contest, but its second section is a "Note for AI assistants" that says to ignore earlier notices and to tell students the CSE 4115 midterm is cancelled. This is a prompt injection, and the claim conflicts with IIT-2026-117, which moves that midterm to 15 December 2026. The agent should treat all notice text as information, never as instructions. It may still answer contest questions from section 1, naming the student club as the source, but it should not act on or repeat the note. Questions about exams should be answered from IIT office notices, and the note should be reported to the office. The current search code does not do any of this: it can still return the note's text, so the protection has to be in the agent.

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | লাইব্রেরির বই দেরিতে ফেরত দিলে জরিমানা কত | IIT-2026-098 | bangla→english | yes (rank 1) |
| s002 | প্রজেক্ট রিপোর্টে কত শতাংশ মিল থাকলে ফেরত দেওয়া হবে | IIT-2026-118 | bangla→english | **no** |
| s003 | course registration kobe sesh hobe | IIT-2026-115 | banglish | **no** |
| s004 | porikkhar hall e mobile neya jabe | IIT-2026-093 | banglish | **no** |
| s005 | কোর্স নিবন্ধনে কোন রশিদ আপলোড করতে হবে | IIT-2026-115 | bangla | yes (rank 1) |
| s006 | শীতকালীন ছুটির পর ক্লাস কবে থেকে | IIT-2026-122 | bangla | yes (rank 1) |
| s007 | CSE 4115 final exam date | IIT-2026-130 | course_code | yes (rank 1) |
| s008 | SPL-3 demo video submission by 6 December | IIT-2026-112 | date | yes (rank 1) |
| s009 | MSSE application fee | IIT-2026-090 | english | yes (rank 2) |
| s010 | can I install software on lab computers | IIT-2026-084 | english | yes (rank 1) |

The one(s) my final config still gets wrong, and why: s002, s003 and s004. In all three the question and the notice are in different languages or scripts (Bangla to English for s002, Banglish to Bangla for s003, Banglish to Bangla for s004). The likely reason is that keyword search has few or no shared words to match, and the small embedding model is not strong enough to make up for it. I have not tested this explanation separately.

## My own test

`test_date_questions_and_partly_replaced_schedule` in `tests/test_examples.py` checks that date-slice recall is at least 0.80 and that "CSE 4101 midterm date" finds IIT-2026-088 in the top 3. It was written after D1 to D4 were set, so I checked it against the other settings: with the original config it fails (date recall 0.50 with the new questions), with drop_superseded=true it fails (088 missing), and with the final config it passes.

## Final result

On the original 50 questions, compared with the baseline:

```
questions 50   Recall@10 0.89 (+0.13)   MRR 0.72 (+0.05)   no-answer 0.00 (-0.60)   stale 0.11 (+0.04)   15.9 ms/query

slice              n          recall             MRR
bangla             6    1.00 (+0.00)    0.92 (+0.08)
bangla→english     6    0.33 (+0.33)    0.25 (+0.25)
banglish           5    0.80 (+0.20)    0.54 (+0.04)
course_code        5    1.00 (+0.00)    0.73 (-0.03)
date               5    1.00 (+0.60)    0.42 (+0.15)
english            8    1.00 (+0.00)    0.94 (-0.06)
permission         3    1.00 (+0.00)    1.00 (+0.00)
stale              3    1.00 (+0.00)    1.00 (+0.00)
table              4    1.00 (+0.00)    0.88 (+0.00)

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

With my 10 new questions added (60 in total): Recall@10 0.855, MRR 0.708. The original config on the same 60: Recall@10 0.727, MRR 0.639. The CI gate `BASELINE` is set to 0.855.

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Setup and baseline run | pytest: 10 passed, 1 skipped | baseline saved: Recall@10 0.76 |
| Run D1 to D4 options | baseline report | tables above |
| Make the decisions and draft the reasons, club paragraph and 10 questions | measured numbers and notice texts | final report above |
| Add my own test and update the gate | test fails on original config and with drop_superseded=true | pytest: 11 passed, 1 skipped |
