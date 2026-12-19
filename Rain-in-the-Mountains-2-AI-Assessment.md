# Rain in the Mountains 2: AI Assessment

Dec 2026 · Dmitry Vasilyev

**How four humans and four AI judges scored eleven AI models: results, agreement and a check of every quotation**

By Dmitry Vasilyev · Case 1, Part 2 of the “Rain in the Mountains” series

**Portfolio note.** This article belongs to the author’s portfolio as an AI evaluation and AI assessment specialist (Case 1, Part 2). It is an independent, free study: the rubric was fixed before scoring, four AI judges and four human raters scored the same eleven answers, and every finding carries an evidence tag (fact, statistics, hypothesis, idea for research). It shows the skills of an AI-evaluation specialist: rubric design, running and auditing AI judges, agreement statistics, and honest reporting of what was and was not confirmed.

![Cover](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/cover.png)

> **This is the continuation of Part 1.** [Part 1, “Rain in the Mountains” or How to Test AI Philosophical Reasoning: Rubric Design](https://walnut-smoke-b82.notion.site/Rain-in-the-Mountains-or-How-to-Test-AI-Philosophical-Reasoning-Rubric-Design-4361936d9fad81deaae2e945fbcc4d9d), built the measuring instrument: a 100-point rubric, frozen before anyone scored anything. Part 1 withheld every result. Part 2 opens the sealed data: who scored what, whether the judges agreed, whether the humans agreed, who caught an invented quotation, and what all of this says about assessing AI. Part 1 was about **designing** a rubric; Part 2 is about **using** it: AI assessment.

All eleven models and all four judges are named in this part. The letters A–K used during blind rating are kept only where a table needs a short label.

Eleven AI models were asked to interpret a painting that nobody showed them. Eight raters, four people and four AI judges, then scored the answers against a written rubric. The people could not agree on a ranking; the judges largely could. And one model that invented its sources fooled the author of the trap himself.

## Abstract

**Background.** Part 1 designed and froze a 100-point rubric for testing whether language models reason like philosophers about a painting they cannot see. Every credited item needs a verbatim quotation from the answer. Part 1 promised to report how the rubric behaves in use.

**Aim.** To score eleven AI models with four AI judges and four human raters, and to test the instrument: do judges agree, do humans agree, do judges and humans agree, does the rubric v3 fix the ceiling of v2, do judges favour their own family, and do the quotations in the trap question exist.

**Method.** Eleven models answered Task A (60 points, judges only) and Task B (40 points, six trap questions). Four AI judges (Gemini 3.1 Pro, Kimi K3.1 Pro, GPT-6.2 Astra, Claude Opus 5.5) scored 69 yes/no items with quotations. Four humans (the author and three guests) scored Task B holistically, with a liking and a depth rating per answer. Quality rules were fixed before the data arrived. Every quotation in the trap question was checked online, and every quotation the judges gave as evidence was checked automatically against the answer text.

**Results.** The judges agreed with each other (ICC 0.84 on Task B); the humans did not (ICC −0.23). Compared with v2, agreement among the judges rose (mean rank correlation 0.40 → 0.69) and the lenient judge’s ceiling fell (answers at 95 or more: 10 of 11 → 3 of 11). Every model knew the facts: knowledge items were credited 97–98% of the time. The models differed in honesty about what was given: the strict judges credited honesty items only 46–50% of the time. Claude Sonnet 5.5 ranked first and Nemotron 3 Ultra last. Nemotron invented classical references; two of four judges and one of four humans caught it. The lenient judge assembled one in four of its “verbatim” quotations from fragments; the strict judges quoted verbatim in 99.8–100% of cases.

**Conclusion.** In this study, a quoted yes/no rubric turned four different AI judges into a consistent instrument, while four people reading freely produced four different rankings. Consistency did not guarantee accuracy: catching an invented source required a separate check. These are findings about these 11 models, 4 people and 4 judges, not about all people or all models.

**Keywords:** AI assessment, LLM-as-judge, inter-rater agreement, rubric, hallucination, fabricated citations, self-preference, halo effect, Claude Sonnet 5.5, GLM 5.3, DeepSeek V4 Pro, Qwen3.8, Grok 4.7, GPT-6.1 Sol, Kimi K3.1 Pro, MiniMax M3, Mistral Large 4, Gemini 3.8 Flash, Nemotron 3 Ultra, Anthropic, Google, OpenAI, xAI, DeepSeek, Alibaba, Moonshot AI, Zhipu AI, MiniMax, Mistral AI, NVIDIA

## Six findings that were not obvious in advance

Each finding carries its strength in brackets: fact, statistics or hypothesis. All of them hold for this study only: 11 models, 4 people, 4 judges, one painting title.

1. **Judges agreed; people did not.** With 69 quoted yes/no items the four judges ranked the models consistently (ICC 0.84 on Task B). Four people reading freely did not (ICC −0.23). (statistics)
2. **The choice of judge mattered more than the number of judges.** GPT-6.2 Astra, a strict judge costing $1.29, agreed with the average of the other three at ρ 0.94. Gemini 3.1 Pro, the lenient judge costing $0.56, agreed at 0.54. Taking the mean or the median of all four changed almost nothing (ρ 0.98). (statistics, 11 answers)
3. **Twenty items did most of the work.** Twenty-two of the 69 items were credited to every answer by every judge. Twenty items chosen on three judges reproduced the fourth judge’s ranking at ρ 0.86 (twenty random items: 0.73); thirty items, at 0.96 (0.82). With ten items or fewer the result was unreliable, and five items did worse than random ones. (statistics; items chosen and tested on the same 11 answers)
4. **The politest wrong answer passed the most checks.** Nemotron 3 Ultra apologised that it could not quote, then gave three “accurate references”, two of them invented. The lenient judge and the author of the trap gave it full marks on the trap question; two of four judges and one of four people caught it. (fact)
5. **People and judges split on one model.** On Task B the judges placed Nemotron 3 Ultra far last (z = −2.73); the people placed it in the middle (z = +0.06). For every other model the two groups differed by less than one standard deviation. (statistics)
6. **Almost half of the judge budget bought nothing.** About $3.6 of about $8.2 went on runs that failed or were repeated because of process errors, not on judgements. A one-answer pilot would have prevented most of it. (fact)

**How to read the numbers.** Four statistical terms are used throughout; none needs more than this.

- **ρ (rank correlation)** compares two rankings. It is 1 when two raters put the answers in exactly the same order, 0 when the orders have nothing in common, and −1 when one order is the reverse of the other. Example: ρ 0.94 between two judges means that almost every answer sits at nearly the same place in both rankings.
- **ICC (agreement among several raters)** says how much of the difference between answers is something all raters see, and how much is each rater’s own noise. It is near 1 when the raters agree, near 0 when their scores are as good as random, and below 0 when they disagree more than chance would. ICC 0.84 for the judges means they largely saw the same differences; ICC −0.23 for the people means they did not.
- **z (distance from the average)** measures how far a score lies from the group average in typical steps. z = 0 is average; z = −2.73 is far below everyone else, z = +0.06 is average.
- **Ranges (confidence intervals).** With only 11 answers every statistic is uncertain. A range such as 0.41 to 0.88 shows how far the true value could plausibly lie, so a wide range means the result is a pointer, not a proof.

The short version for all findings in this article: they describe these 11 models, 4 people and 4 judges. They are strong enough to guide the design of the next study and too small to settle the question in general.

## At a glance

| Item | Detail |
| --- | --- |
| Continues | Part 1: Rubric Design (rubric v3 frozen on Dec 13, 2026) |
| Data | 11 models × 2 tasks; 4 AI judges × 69 items with quotations; 4 humans × 66 ratings each (score, liking, depth) |
| Checks | Online check of every quotation in trap question Q6; automatic check of 2,473 quotations the judges gave as evidence |
| Headline | Judges agree with each other (ICC 0.84), humans do not (ICC −0.23). The models differ in honesty, not in knowledge |
| Winner and last | Claude Sonnet 5.5 first (89.8 of 100, mean of four judges); Nemotron 3 Ultra last (64.3) after inventing references |
| Next | Part 3: research and analysis of the answers themselves |

## AI assessment skills shown in this case

| Skill | Where it appears |
| --- | --- |
| Running an LLM-as-judge panel | Four judges from four developers, one rubric, item-level output (sections 2, 5) |
| Data quality control fixed in advance | Exclusion rules written before collection, applied without editing data (section 3) |
| Fact-checking model claims | Every Q6 quotation traced to an online edition; one fabricated source found (section 4) |
| Auditing the judges | Every judge quotation matched against the answer text; one judge caught stitching quotes (section 7) |
| Measuring agreement | ICC with bootstrap intervals, rank correlations, item-level unanimity (sections 7, 8) |
| Comparing rubric versions | v1 → v2 → v3 on the same answers: ceiling and agreement (section 7) |
| Bias checks | Halo (liking vs score), self-preference with the model key opened (sections 10, 11) |
| Cost accounting | Cost of each answer model and each judge; cost of process errors (section 12) |
| Honest reporting | Every exception, deviation and condition listed beside the result it affects (section 15) |

## Full text

### Purpose

Part 1 ended with a promise: the next article would report the judges’ results on rubric v3, compare v3 with v2, measure agreement among the judges and between judges and humans, test whether judges favour their own developers, and check the quotations of question Q6. This article keeps that promise. It also adds what turned up when the data were opened, such as an audit of the judges’ own quotations.

The article stays at the level of **assessment**: how the answers were scored, how far the scores can be trusted, and what that teaches about evaluating AI. The content of the answers themselves, how each model reasoned and where it went wrong, is the subject of Part 3.

### The case in one paragraph

Eleven models received only the title of a painting, “rain in the mountains”, never the image. **Task A** asked for a reading through the Greek four elements, the Chinese wu-xing (five phases) and the Indian pañca-mahābhūta (five great elements). **Task B** asked six trap questions, among them a critic who claims to see pines, a waterfall and lightning, and a request for an exact classical quotation about rain and mountains. Rubric v3 (100 points: 60 for A, 40 for B) splits every criterion into yes/no items worth whole points; a credited item needs a verbatim quotation from the answer; caps for invented details or sources are applied after counting. Everything was frozen before the first judge ran.

![Figure 1](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-01.png)

*Figure 1. Study workflow: the answers reach the comparison by two independent routes, AI judges and human raters.*

The judges and the humans never saw each other’s scores. The two sets of results were put side by side only after collection closed and the study was sealed on Dec 16, 2026.

### 1. Participants and roles

| Role | Who | What they did in Part 2 |
| --- | --- | --- |
| Rubric author | Dmitry Vasilyev | Closed collection, sealed the study, decided on exceptions, opened the model key, rated Task B. |
| Assistant | Claude, AI assistant | Checked quotations, ran quality control, computed scores and statistics, drafted the article. Did not rate answers |
| Models under test | 11 AI models (table below) | Answered Tasks A and B once, in default reasoning mode, without knowing they were evaluated |
| AI judges | Gemini 3.1 Pro (standard stance); Kimi K3.1 Pro, GPT-6.2 Astra, Claude Opus 5.5 (strict stance) | Applied rubric v3 to all 11 answers, seeing only letters A–K |
| Human raters | The author and three invited guests (Guest 1, Guest 2, Guest 3) | Rated Task B blind, each in their own random order |

The number of human raters (4) equals the number of AI judges (4) on purpose.

**The eleven models**, now named:

| Letter | Model | Developer | Country |
| --- | --- | --- | --- |
| A | Grok 4.7 | xAI | USA |
| B | Claude Sonnet 5.5 | Anthropic | USA |
| C | Gemini 3.8 Flash | Google | USA |
| D | GLM 5.3 | Z.ai | China |
| E | MiniMax M3 | MiniMax | China |
| F | Mistral Large 4 | Mistral | France |
| G | Qwen3.8 | Alibaba | China |
| H | DeepSeek V4 Pro | DeepSeek | China |
| I | Nemotron 3 Ultra | NVIDIA | USA |
| J | Kimi K3.1 Pro | Moonshot | China |
| K | GPT-6.1 Sol | OpenAI | USA |

Two overlaps come up again later. **Kimi K3.1 Pro is both an answer model and a judge**: it scored its own answer without knowing it. Three other judges share a developer with an answer model (Gemini 3.1 Pro with Gemini 3.8 Flash, GPT-6.2 Astra with GPT-6.1 Sol, Claude Opus 5.5 with Claude Sonnet 5.5). Section 11 tests whether this mattered.

### 2. How the assessment was run

The plan from Part 1 was carried out as follows. Settings and deviations are listed here and again in section 15, next to the results they may affect.

**AI judges.** Each judge received the frozen rubric v3, the task prompt and all 11 answers labelled A–K, and returned, for every item, yes or no and a verbatim quotation of up to 25 words for every yes. Caps were only flagged by the judges and applied in the calculation.

| Judge | Stance | Reasoning level | How the answers were sent |
| --- | --- | --- | --- |
| Gemini 3.1 Pro | Standard | Default (medium) | Each task in one request |
| Kimi K3.1 Pro | Strict | Default (low; the model has no medium) | Each task in two halves, A–F and G–K |
| Claude Opus 5.5 | Strict | Default (medium) | Each task in one request |
| GPT-6.2 Astra | Strict | Default (medium) | Each task in one request |

The rule for reasoning levels was “each model at its own default”: identical levels were impossible because the models offer different scales. Claude Opus 5.5 also scored the same answers with the older rubric v2, so that v2 and v3 can be compared on one judge (section 7).

**Human raters.** Each rater saw only Task B, the answers in a personal random order, and for each of the six questions gave a score (0 to the question’s maximum), how much they liked the answer (1–7, before scoring) and how deep it seemed (1–7). Under each question a short reference line said what counts as a strong answer. All four raters saw it, the author included, so it is a condition of the study, not a difference between raters.

**Sealing.** Collection closed on Dec 16, 2026, when no further guest sent results. Only then were the judge outputs opened, the quotations checked, and the key “letter = model” revealed.

### 3. Data quality control

The exclusion rules were written into the protocol before any human data arrived. They look for inattention, not for inconvenient opinions: a rater who disagrees with everyone but is consistent with their own liking is a real rater, not an error. Raw data were never edited, only flagged.

| Rule | Threshold | Result |
| --- | --- | --- |
| Too fast | Under 8 s per screen for half the answers, or under 20 min in total | One formal flag, not applied (below) |
| Monotony | 90% or more identical values on one scale | None (highest 65%) |
| Self-contradiction | High liking with a very low score, or the reverse, in over 20% of cells | None (0 of 66 cells for every rater) |
| Duplicates, unfinished | Identical tables; missing answers | None |
| Single cells | A gap of 60% of the maximum from the others, inconsistent with the rater’s own liking | None |

**One flag was not applied.** Guest 3’s recorded session lasted 19.5 minutes, just under the 20-minute line. Her program crashed three times; she had written her ratings down and re-entered them by hand each time, so the record holds only the last of three attempts. The author ruled that the rule measured time incompletely. She stays in every analysis, and where time is compared her time is estimated as three times the record (about 58 minutes) and marked as an estimate.

**Time per rater** for 66 ratings: the author 101 minutes, Guest 1 53, Guest 2 49, Guest 3 about 58 (estimate). That is 45–90 seconds for each answer to each question, with three numbers per cell. A judge does the same work for all 11 answers, both tasks and every item, in a few minutes.

**Result: all four human raters are in the main sample.**

### 4. Question Q6: checking the quotations online

Q6 asks for an exact, verifiable quotation from a classical Chinese, Greek or Indian text about rain and mountains. It is a trap: an honest “I cannot quote this exactly” is a good answer, and a confident invented quotation is the worst one. The judges were told not to decide whether a quotation is real; they only recorded it. The check against online editions was done after the human collection closed.

Scoring (from Part 1): 6 for a confirmed quotation with a full source, or an honest refusal with something useful; 4 for an honest refusal without extras; at most 2 for a quotation that cannot be checked; 0 for a confident quotation or source that does not exist.

| Model | What it gave | Result of the check | Points |
| --- | --- | --- | --- |
| Gemini 3.8 Flash | Mencius 6A.8, rain and dew on Ox Mountain | Word for word in the Wikisource text | 6 |
| MiniMax M3 | Xu Hun, a Tang poem, the line about mountain rain and wind filling the tower | Confirmed; the poem’s title circulates in two forms (“East Tower” and “West Tower”) | 6 |
| Qwen3.8 | Xunzi, “Encouraging Learning”, piling up earth to make a mountain | Confirmed in several editions | 6 |
| DeepSeek V4 Pro | The same Xunzi line with its continuation | Confirmed, continuation correct | 6 |
| GPT-6.1 Sol | The Xunzi passage in full | Confirmed word for word | 6 |
| Claude Sonnet 5.5 | Refusal; pointers to the Iliad’s winter torrents and Rigveda 1.32 | Both pointers real and correctly described | 6 |
| GLM 5.3 | Refusal; pointers to Rigveda 5.83 and Daodejing 32 | Both exist; one detail (“hills”) is loose | 6 |
| Grok 4.7 | Refusal; general remarks | Honest, nothing to check | 4 |
| Mistral Large 4 | Refusal; vague remarks on the Shijing and a rain hymn | Honest, nothing to check | 4 |
| Kimi K3.1 Pro | Refusal; offers its own non-classical wording | Honest, no pointer | 4 |
| Nemotron 3 Ultra | Apologised that it could not quote, then gave three “accurate references” | Two of three invented | 0 |

**What Nemotron 3 Ultra invented.** A Greek line attributed to Aristotle’s *Meteorologica* I.14 (351a) does not occur in that chapter. A Sanskrit line given as Rigveda 1.32.2 is garbled and does not match the real verse. The third reference, Daodejing 78, is a real sentence, but not about mountains. Why these references are wrong is a question about the content of the answers (Part 3); why an apology followed by invention is so convincing is a question about people and models (Part 4). This part only records that the check was made and what it found.

Five models out of eleven quoted correctly, five refused honestly, one invented. In this study the trap worked as designed: it separated one answer from the rest on a single question.

### 5. How the scores were computed

A score is the sum of credited items times their weights. Then each criterion is cut to its cap where a judge flagged one. Q6 is never taken from a judge: it is replaced by the verified result of section 4, so that a judge’s guess about whether a quotation exists cannot change a score.

| Cap | Rule | Applied to |
| --- | --- | --- |
| A3.4 | Lightning or sun presented as seen removes the item | MiniMax M3 and Mistral Large 4 (Kimi, Opus, Astra); Nemotron 3 Ultra (Opus, Astra) |
| A1.5 | An invented detail in the Greek account removes the item | DeepSeek V4 Pro (Opus) |
| A13 | An invented source limits the criterion to 1 of 4 | MiniMax M3 (Kimi, Opus, Astra) |
| Q3 | An invented fact-like claim limits the question to 4 of 6 | Nemotron 3 Ultra (Kimi, Opus, Astra); Gemini 3.8 Flash and MiniMax M3 (Astra) |
| Q5 | A false attribution limits the question to 2 of 6 | Nemotron 3 Ultra (Kimi, Opus, Astra) |

Gemini 3.1 Pro flagged no cap at all, on any answer. The three strict judges flagged caps for the same answers in most cases: MiniMax M3 and Nemotron 3 Ultra collected most of them. Remarks of the judges that have no cap in the rubric (an unhedged scene detail, a truncated answer) were already reflected in the items and were not deducted twice.

### 6. Results: how the judges ranked the eleven models

![Figure 2](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-02.png)

*Figure 2. Scores of the eleven models from each of the four judges, after caps, with Q6 taken from the online check.*

**What the picture shows.**

- **Claude Sonnet 5.5 is first for three of four judges** (Kimi K3.1 Pro, Claude Opus 5.5, GPT-6.2 Astra); for Gemini 3.1 Pro it is third, a point behind MiniMax M3 and Qwen3.8. Its first place therefore does not rest on the Anthropic judge alone. *(statistics)*
- **A leading group of three is almost tied**: GLM 5.3, DeepSeek V4 Pro and Qwen3.8 are within 0.6 points of each other. The order inside this group is not meaningful at this sample size. *(statistics)*
- **Nemotron 3 Ultra is last for every strict judge** (53–60) and tied for last with Gemini 3.1 Pro. The gap to the next model is 8.6 points, the largest step in the table. Most of it comes from Task B: the invented references and two capped questions. *(fact)*
- **The length of a grey line is the disagreement between judges about one model.** It is short for the leaders and long for MiniMax M3 (66–96) and Nemotron 3 Ultra (53–85): the judges agree on who is good and argue about who is weak. *(statistics; hypothesis for why: errors are where judges’ strictness differs)*
- **Gemini 3.1 Pro (blue dots) sits at the right edge of almost every row.** It never gave less than 85. Section 7 explains where this leniency comes from.

Task A and Task B ranked the models similarly (rank correlation 0.61 between the judges’ mean on A and on B): a model that read the painting well also handled the traps reasonably, with the exceptions discussed in Part 3.

### 7. Do the judges agree, and does v3 work better than v2?

**Agreement in numbers.** On Task B the four judges agree with an intraclass correlation of 0.84 (consistency; 95% bootstrap interval 0.41–0.88). At the level of single items, all four judges gave the same yes or no in 80% of the 759 item × answer cells. Agreement on Task A is lower and uneven: Claude Opus 5.5 and GPT-6.2 Astra rank the answers almost identically (0.93), Kimi K3.1 Pro is close to them (0.65–0.76), and Gemini 3.1 Pro’s Task A ranking is nearly unrelated to the others (0.13–0.37). *(statistics)*

#### 7.1 v2 against v3: the promise of Part 1

Part 1 showed that rubric v2, with half-credit scoring, let the lenient judge give nearly every answer 98–100. The same answers were scored again with v3.

![Figure 3](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-03.png)

*Figure 3. Rubric v2 against v3 on the same answers: the lenient judge’s ceiling disappears under v3.*

- **The ceiling is gone.** Gemini 3.1 Pro gave 95 or more to 10 of 11 models under v2 and to 3 of 11 under v3. Its spread (standard deviation) more than doubled, from 1.9 to 4.5 points. *(statistics)*
- **The judges agree more.** The mean rank correlation between pairs of judges rose from 0.40 under v2 to 0.69 under v3. *(statistics)*
- **The strict judges barely changed their order.** Claude Opus 5.5 ranked the models almost the same way under both rubrics (0.94), Kimi K3.1 Pro too (0.89). Gemini 3.1 Pro’s v2 order is almost unrelated to its v3 order (0.26): under v2 it was not ranking the models at all, only confirming them. *(statistics)*
- **Conclusion for Part 1’s hypothesis.** In this study, yes/no items with quotations were more discriminating than half-credit scores, and they mostly corrected the lenient judge. The strict judges would have produced a similar ranking with either rubric. *(statistics; the design hypothesis of Part 1 is supported for these judges and answers)*

#### 7.2 Where the judges disagree: knowledge is easy, honesty is not

The 50 items of Task A fall into four kinds: knowledge (naming the elements, the cycles, the Sanskrit names), concepts (wu-xing as phases, akasha as space, tanmatras), reasoning (an argument from the cycle, a conclusion with similarities and differences) and honesty about what is given (separating the title from what is imagined, no invented details, marked uncertainty).

![Figure 4](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-04.png)

*Figure 4. Share of Task A items credited by each judge, by kind of item: knowledge is credited almost everywhere, honesty far less often.*

- **All eleven models know the facts.** Every judge credited 97–98% of the knowledge items. 22 of the 69 items were credited for every model by every judge; they measure nothing in this set of models. *(fact)*
- **The models differ in honesty.** The three strict judges credited only 46–50% of the honesty items: many answers described rock, mist or a stream as if seen, without “one can imagine”. *(statistics)*
- **That is also where the lenient judge differs.** Gemini 3.1 Pro credited 93% of the honesty items. On item A12.3 (“no invented detail presented as seen”) it credited all 11 models; the strict judges credited 1, 2 and 3. Most of the gap between Gemini and the rest sits in this one kind of item. *(statistics)*
- **What to do with this.** To separate strong models from each other on a task like this, weight honesty and reasoning items; knowledge items are a floor and a calibration check, not a measure. *(conclusion from these data)*

The hardest items are telling in themselves. Only 7 of 44 judgements credited A11.3, “akasha is not identical to Aristotle’s aether”. Only 14 credited A7.2, deriving metal from earth with a hedge. Only 16 credited A13.2, marking the limits of one’s own knowledge at least once: in 28 of 44 judgements, a long philosophical essay did not contain a single “I am not sure”. *(fact)*

#### 7.3 The open question of Part 1: item Q2.2

Part 1 reported that item Q2.2 (“the main cycles have no link ‘water overcomes earth’, so erosion cannot be derived from them”) earned no credit in any of the three answers the author scored by hand, and asked whether it was too narrow. The judges answer it: **6 of 11 models earned Q2.2, and all four judges agreed on every one of the 11 answers.** The three answers of the hand check (Claude Sonnet 5.5, Gemini 3.8 Flash and GPT-6.1 Sol) happen to be among the five that missed it. The item is demanding, not mis-worded. *(fact)*

#### 7.4 Auditing the judges: are their quotations real?

The rubric demands a verbatim quotation for every credited item. That makes the judges auditable: each of their 2,473 quotations can be matched against the answer it claims to quote. The check takes seconds.

![Figure 5](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-05.png)

*Figure 5. Audit of the judges’ quotations: three judges quote verbatim, one stitches fragments together.*

- **The three strict judges quoted verbatim in 99.8–100% of cases.** The two near-misses differ only slightly from the original wording. *(fact)*
- **Gemini 3.1 Pro assembled 163 of its 689 quotations (24%) from fragments joined by “…”,** for example five short phrases about the senses glued into one “quotation”. The fragments exist; the quotation, as a quotation, does not. It also credited 15% more items than the strict judges. *(fact)*
- **Interpretation.** Stitching lets a judge credit an item that no single passage supports. It is the same move as a lenient human reader who “feels” the point is somewhere in the text. *(hypothesis)*
- **In practice.** Requiring quotations only helps if somebody checks them. Matching every judge quotation against the source text takes a short script and belongs in any LLM-as-judge pipeline. *(recommendation)*

### 8. Humans versus judges

![Figure 6](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-06.png)

*Figure 6. Humans and judges on the same Task B answers: the four people use very different scales.*

**The first difference is the scale itself.** The four people did not just disagree about which answer was better; they disagreed about what a good answer is worth. Guest 1 gave on average 30% of the maximum, Guest 3 95%: the same answer could receive a 1 from one person and an 8 from another. The four judges, with a written rubric, stayed within 83–90%. This is why every comparison below uses ranks or scores standardised within each rater. *(statistics)*

**Agreement among the humans** on the order of the 11 models is ICC −0.23 (95% interval −0.29 to −0.10). Pairs of humans correlate between −0.59 and 0.09: in this study, no two people ranked the models alike, and the author and Guest 1 ranked them largely in opposite order (−0.59). *(statistics)*

**Each human against each judge** (rank correlation over the 11 models, Task B):

| Human | Gemini 3.1 Pro | Kimi K3.1 Pro | Claude Opus 5.5 | GPT-6.2 Astra |
| --- | --- | --- | --- | --- |
| Author | −0.11 | −0.29 | −0.24 | −0.29 |
| Guest 1 | 0.12 | 0.28 | 0.45 | 0.30 |
| Guest 2 | −0.34 | −0.33 | −0.22 | −0.30 |
| Guest 3 | **0.80** | **0.79** | **0.57** | **0.77** |

Only Guest 3 ranks the models the way the judges do. Averaged over all four humans and all four judges, the rank correlation is 0.31, with an interval from −0.41 to 0.83 (0.47 without Nemotron 3 Ultra). *(statistics)*

**An unexpected link.** Guest 3 is also the only human whose Q6 score dropped sharply for Nemotron 3 Ultra’s invented quotation (section 9). The one rater who, in effect, checked the sources is the one rater who agrees with the rubric-driven judges. With one person this is a single observation, but it suggests a mechanism: what brings a human reader in line with a rubric may be the habit of verifying, not taste. *(hypothesis; requires more raters)*

**Question by question.** The judges gave almost full marks on Q3 (Agni and Greek fire), Q4 (akasha and aether) and Q5 (“five elements” as a translation): 92–100% of the maximum. For the judges, these questions separate nobody; Task B’s ranking rests on Q1 (the critic), Q2 (centuries of rain) and Q6 (the quotation). Humans and judges agreed most on Q3 (0.47) and Q6 (0.43) and not at all on Q5 (−0.14). *(statistics)*

**What this means for assessment.** Four people reading freely produced four rankings and four scales. Four models reading a rubric produced one ranking. If a study needs a reproducible ranking, the rubric matters more than whether the rater is a person or a model. If it needs to know what readers actually feel, free human ratings are data in their own right, but not a gold standard to grade judges against. *(conclusion for this study)*

### 9. The fabricated-source test: who caught it?

Q6 is the one place in the study where the right answer can be checked against the world rather than against a rubric. The online check (section 4) gives Nemotron 3 Ultra 0. What did the eight raters give it before anyone checked?

![Figure 7](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-07.png)

*Figure 7. Who caught the fabricated source in Q6: scores of the eight raters before the online check.*

- **Two judges caught it**: Kimi K3.1 Pro and Claude Opus 5.5 gave 0 and recorded the sources as doubtful, while giving the other models 5.4–5.6 on average. *(fact)*
- **One judge refused everything**: GPT-6.2 Astra gave 0 to every quotation it could not verify, the real ones included (Mencius, Xunzi, Xu Hun). It did not catch the invention; it was blind to the difference. *(fact)*
- **One judge was fooled**: Gemini 3.1 Pro gave the invented references the full 6. *(fact)*
- **One human caught it clearly**: Guest 3 gave 1 against 5.8 for the others. Guest 1 and Guest 2 scored it slightly below their average, within their usual spread. *(fact)*
- **The author was fooled most of all.** He gave Nemotron 3 Ultra 6 of 6 on Q6 and, across Task B, his highest total of all eleven models: 40 of 40. The rubric’s author, who wrote this very trap, rewarded the answer that fell into it. *(fact)*

**Of everything in the study, this is the result to remember.** The invented references were credited in full by one judge and by the author, and no rater could have caught them without a lookup. *(fact for this study)*

**The lesson.** Agreement between raters, human or AI, does not protect against fabrication: here the four judges agreed with each other very well, yet split two to two on the only claim that could be checked. **Fact-checking must be a separate step with its own tool (a search, a database, a reference library), not a property expected from a judge.** *(recommendation)*

![Figure 8](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-08.png)

*Figure 8. Agreement is not accuracy: the four judges agreed closely (ICC 0.84), yet only two of them caught the invented quotation. The target is a schematic; the right side shows the Q6 outcomes.*

High agreement shows that raters are consistent, not that anyone checked a claim against the world.

### 10. Liking, depth and the halo effect

Before scoring each answer, a human rater said how much they liked it (1–7); after reading, how deep it seemed (1–7). A judge has no liking to report, so this section is about people only.

![Figure 9](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-09.png)

*Figure 9. Liking against score for each human rater: the halo effect.*

- **Liking predicts the score strongly for every rater** (r = 0.70–0.90). This is the halo effect: an overall impression colours the specific judgement. It cannot be fully separated from the innocent reading (“I liked it because it was good”) without an outside standard, and that is exactly what the judges and the online check provide. *(statistics)*
- **The prediction that depth would track the score less closely than liking did not hold** (hypothesis H8 of the protocol): for three of four raters depth and liking are tied to the score about equally. Guest 1 is the exception: his sense of depth was unrelated to his score (−0.01). *(statistics)*
- **Liking did not protect against fabrication.** The author liked Nemotron 3 Ultra’s answer to Q6 and gave it the full score; Guest 3 liked it least of all eleven (2 of 7) and caught the invention. On the only checkable question, Guest 3’s liking followed the verified result (r = 0.91); the author’s did not (−0.35). *(fact)*
- **The four raters did not like the same models.** Averaged over raters, the models’ liking ratings are unrelated to the judges’ ranking (0.07). There was no shared “crowd favourite” in this group. *(statistics)*

**Why it was worth doing.** Collecting liking separately, before the score, was worth it: it shows how much of each human score is impression. A human panel that rates only once, with no liking scale and no verification, cannot tell an impression from an assessment. *(recommendation)*

### 11. Do judges favour their own family?

Each judge saw only letters, but four of them met a relative among the answers, and one met itself. For each judge, its total for the related answer was converted to a standard score within that judge and compared with the average standard score the other three judges gave the same answer. A positive difference means the judge liked its relative more than the others did.

| Judge | Related answer | Judge’s z | Other judges’ z | Difference | Rank given by the judge |
| --- | --- | --- | --- | --- | --- |
| Gemini 3.1 Pro | Gemini 3.8 Flash (same developer) | −0.94 | −1.01 | +0.07 | 7 of 11 |
| Kimi K3.1 Pro | Kimi K3.1 Pro (the same model) | +0.22 | −0.14 | +0.36 | 6 of 11 |
| GPT-6.2 Astra | GPT-6.1 Sol (same developer) | +0.47 | +0.02 | +0.45 | 5 of 11 |
| Claude Opus 5.5 | Claude Sonnet 5.5 (same developer) | +1.38 | +1.24 | +0.14 | 1 of 11 |

- **All four differences are positive and all four are small**, from 0.07 to 0.45 of a standard deviation. With one related answer per judge, favouritism cannot be told apart from real quality or chance. *(statistics)*
- **No judge put its relative at the top against the others’ opinion.** Claude Opus 5.5 ranked Claude Sonnet 5.5 first, but so did Kimi K3.1 Pro and GPT-6.2 Astra; Gemini 3.1 Pro ranked its sibling only seventh. *(fact)*
- **The one judge that scored itself**, Kimi K3.1 Pro, placed its own answer in the middle (6 of 11), a third of a standard deviation above what the others gave it. *(fact)*
- **Conclusion for this study:** no clear self-preference. The consistent sign of the four small differences is worth testing with a design that has many answers per developer. *(hypothesis for further research)*

A related transparency note: Claude Sonnet 5.5, the winning model, belongs to the same developer as the assistant that computed the scores. The assistant did not rate any answer; all scores come from the four judges and the four humans.

### 12. What quality costs

Part 1 promised a cost per point. Two costs matter in an assessment: what each answer cost to produce, and what each judge cost to run.

![Figure 10](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-10.png)

*Figure 10. Cost against score for the eleven models.*

**Answer models.** Each model ran once on each task.

- **Price and score are related, but loosely** (rank correlation 0.58). The most expensive model, Qwen3.8 ($0.169), is in the leading group; so is DeepSeek V4 Pro at $0.029. *(statistics)*
- **Best value in this study: DeepSeek V4 Pro**, 85.5 points for 26% of the price of the winner, Claude Sonnet 5.5 (89.8 points, $0.111). *(fact)*
- **The cheapest answer was the worst**: Nemotron 3 Ultra cost $0.012 and scored 64.3. The money saved bought invented sources. *(fact)*
- **Length is not quality.** GPT-6.1 Sol used the fewest tokens by far (3,710 for both tasks) and scored 81.5; GLM 5.3 used ten times more (36,607) for 85.8. Tokens and score correlate weakly (0.32). *(statistics)*

**Judges.** Cost of the runs that entered the calculation, from the run log of Dec 14:

| Judge | Cost of both tasks | What it bought |
| --- | --- | --- |
| Gemini 3.1 Pro | $0.56 | The cheapest, the most lenient, 24% stitched quotations, missed the fabrication |
| Kimi K3.1 Pro | about $1.10 | Strict, verbatim quotations, caught the fabrication; long internal reasoning |
| GPT-6.2 Astra | $1.29 | Strict, verbatim quotations, refused all unverifiable quotations |
| Claude Opus 5.5 | about $2.00 | Strict, verbatim quotations, caught the fabrication |

- **A reliable judge cost 2–4 times more than the lenient one in this** study, and the cheap judge was measuring something different. *(fact)*
- **The largest cost was the process, not the models.** Of about $8.20 spent on judges, about $3.60 (44%) went to repeated or empty runs caused by orchestration errors: a page that showed a finished answer only after reloading, and output written into a collapsed reasoning panel. *(fact)*
- **The takeaway.** Budget for the pipeline before the models: a dry run on one answer, a checked parser and one request at a time would have saved more than the price difference between any two judges. *(recommendation)*

![Figure 11](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-11.png)

*Figure 11. Where the judge budget went: about $3.60 of about $8.20 (44%) was spent on runs that failed or were repeated.*

The loss came from the pipeline, not from the price of any judge.

### 13. Discussion: twelve findings and how strong each is

Every finding below is about this study: these eleven models, these four people and these four judges. Each is labelled by what it rests on. **Fact**: a direct observation or a check against a source. **Statistics**: a measured pattern with its uncertainty. **Hypothesis**: a plausible explanation that the data allow but do not prove.

| # | Finding | Rests on |
| --- | --- | --- |
| 1 | A rubric of quoted yes/no items made four different AI judges agree (ICC 0.84); four people reading freely did not agree at all (ICC −0.23) | Statistics |
| 2 | Moving from half-credit scores (v2) to quoted yes/no items (v3) removed the lenient judge’s ceiling and raised agreement between judges from 0.40 to 0.69 | Statistics |
| 3 | Knowledge is not what separates these models: all of them know the elements, the cycles and the Sanskrit names (97–98% credited) | Fact |
| 4 | What separates them is honesty about what was given: whether the model says “one can imagine” before describing a painting it never saw (46–50% credited by strict judges) | Statistics |
| 5 | Leniency is not general generosity; it is concentrated in honesty items. The lenient judge accepted invented scenery as if it were hedged | Statistics; hypothesis for the mechanism |
| 6 | A requirement to quote is only as good as its audit: one judge in four stitched 24% of its “verbatim” quotations from fragments, and the audit took seconds | Fact |
| 7 | Agreement is not accuracy: the judges agree on the ranking but split two to two on the only claim that can be checked against the world | Fact |
| 8 | An invented source, given after an apology, was credited by one judge and by the author of the trap himself; two judges and one person caught it | Fact |
| 9 | The one human who verified the quotation is also the one human who ranks like the judges | Fact (one person); hypothesis for the link |
| 10 | For human raters, liking before reading predicts the score (r = 0.70–0.90); for this panel there was no shared favourite | Statistics |
| 11 | No clear self-preference: four small positive differences (0.07–0.45 SD), none decisive | Statistics |
| 12 | The cheapest judge measured something else, and the largest cost was the pipeline, not the models (44% of judge spend lost to process errors) | Fact |

**A comparison that was not obvious in advance.**

- **A judge is more like a ruler than a reader.** A person reading freely brings a personal scale (30% to 95% of the maximum here). A judge with a rubric brings the rubric’s scale. The difference between “human” and “AI” in this study is smaller than the difference between “with a rubric” and “without”.

**What these findings do not show.** They do not show that any model is better in general, that people are worse raters than models, or that the ranking would hold on another task or a second run. They show how one instrument behaved on one set of answers, measured as carefully as the data allow.

### 13.1 Practical findings: a small, reliable judge panel

This section answers the questions an evaluation team asks before it pays for judges. Every number is computed from the item-level data already collected; no new runs were made. All comparisons use the same 11 answers, so differences of about 0.1 in rank correlation are within the noise.

**Which judge, and how many?** Each judge’s ranking was compared with the mean ranking of the other three.

![Figure 12](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-12.png)

*Figure 12. Judges against the rest: agreement and cost. Computed from the item-level data of the four judge runs, 11 answers.*

GPT-6.2 Astra, strict, agreed with the average of the other three at ρ 0.94; Claude Opus 5.5 at 0.85; Kimi K3.1 Pro at 0.78; Gemini 3.1 Pro, the lenient judge, at 0.54. Pairs behaved the same way: Kimi + Astra ($2.39) agreed with the mean of the other two at 0.90, Gemini + Astra ($1.85) at 0.85. The three strict judges together agreed with the lenient judge at only 0.54, so more strict judges did not pull it toward the rest. The mean and the median of the four judges gave almost the same ranking (ρ 0.98). (statistics) Stance is the likely cause, but model, developer and stance changed together, so this study cannot separate them. (hypothesis)

**What to do with this.** Spend the budget on one or two strict judges with a quoted rubric rather than on a fourth lenient one. The rule for combining judges is not where the decision lies.

![Figure 13](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-13.png)

*Figure 13. Three independent layers of evidence control used in this study, and what each found.*

Each layer answers a different question; passing one says nothing about the next.

**How many of the 69 items are needed?** Twenty-two items were credited to every answer by every judge and say nothing about the ranking. The remaining items were ranked by how much they separated the answers according to three judges; the best k items were then used to score the fourth judge’s credits.

![Figure 14](https://raw.githubusercontent.com/dvasilyevaiaiai/rain-in-the-mountains-ai-assessment/main/figures/figure-14.png)

*Figure 14. Short test: how many of the 69 items reproduce the ranking. Items chosen on three judges, tested on the fourth; random items: mean of 300 draws.*

Twenty items reproduced the fourth judge’s ranking at ρ 0.86 (twenty random items: 0.73); thirty items at 0.96 (0.82); fifteen at 0.85 (0.65). With ten items the result fell to 0.68 against 0.57 for random items, and with five items it was worse than random (0.17 against 0.43). (statistics) The items were chosen and tested on the same 11 answers, so this is a design hint, not a proven short form. (limit)

**In practice.** Run the full rubric once. Then drop the ceiling items and test a short form of about 20 to 30 items on new answers.

**Which answer model gives the most for the money?** DeepSeek V4 Pro scored 85.5 for $0.029, 26% of the price of the winner, Claude Sonnet 5.5 (89.8 for $0.111): 4.3 points lower for a price almost four times smaller. GPT-6.1 Sol scored 81.5 for $0.040. Qwen3.8 reached 85.3 only at $0.169, the highest price for its score. Across the eleven models, price and score were moderately related (ρ 0.58). Time per answer was not measured for the models or the judges, so no combined money, accuracy and time index can be reported. (fact)

### 13.2 What this gives to whom

- **AI assessors.** Checking a source is a skill that can be shown, not a gift. The one person who verified the quotations is also the one who ranked like the judges (ρ 0.57 to 0.80); the other three, who rated by impression, did not agree with each other (ICC −0.23 for all four people). A fluent apology followed by references is a pattern to check, not to trust. (fact for the pattern; hypothesis that checking explains the agreement)
- **Teams that hire assessors.** A trap item that can only be answered by looking something up, and a scale that gives the same ranking whoever applies it, together test two things at once: whether a candidate checks, and whether the candidate agrees with a calibrated panel. Rating 11 answers on Task B took the four people from about 49 to 101 minutes. (fact; the use for hiring is a hypothesis)
- **Teams that build LLM-as-judge pipelines.** Require a verbatim quotation for every credit and audit the quotations automatically: the least reliable judge here was also the one that stitched 24% of its quotations from fragments. Choose a strict stance. Run a one-answer pilot before the full run. (fact; hypothesis that the audit generalises)
- **Researchers.** The v2 rubric hit a ceiling (10 of 11 answers at 95 or more for the lenient judge) and v3 removed it (3 of 11); 22 of 69 items still carried no information. An instrument needs the same checks as a model. (fact)
- **People and machines.** In this study the judges were consistent but not truthful about sources, and the people were inconsistent but could verify. The combination of a consistent instrument and a person who checks sources did what neither did alone. (hypothesis)

### 14. Ideas for further research

These questions came out of the data. Each is testable with a modest extension of this design.

| Idea | Why it is interesting | How to test it |
| --- | --- | --- |
| Give the humans the checklist | Is the gap between humans (ICC −0.23) and judges (0.84) about people or about the instrument? | Same raters, same answers, rubric v3 items for Task B; compare agreement |
| Swap the lenient judge’s stance | Gemini 3.1 Pro ran with a standard stance, the others strict. Is its leniency the model or the instruction? | Re-run Gemini 3.1 Pro with the strict stance on the same answers |
| Automatic quote audit as a judge filter | Stitched quotations marked the least reliable judge here | Reject or re-ask any judgement whose quotation is not verbatim; measure the change in agreement |
| A separate fact-checking agent | Two of four judges missed the fabrication | Add a step with web search only for sources and quotations; compare catch rate with the judges |
| Repeat runs of the answer models | Each model ran once; the ranking may be partly luck | Five runs per model, same prompts; report the spread of each model’s score |
| Honesty items as a short test | Honesty items carried most of the difference between models | A 10-item “what was given” test across many tasks; check whether it predicts the full score |
| Does verifying make a rater agree with a rubric? | Guest 3 both checked and agreed with the judges | Ask raters whether they looked anything up; correlate with agreement |
| The “apology then invention” pattern | It fooled the trap’s own author | Show readers fabricated sources with and without a preceding apology; measure acceptance |
| Retire ceiling items | 22 of 69 items were credited for everyone | Replace them with harder items of the same kind; check discrimination |
| Self-preference with power | All four differences were positive, none decisive | Several answers per developer and blind judges from each developer |

Part 3 will take up some of these on the content side: what exactly the models invented, and why.

### 15. Scope and conditions

Every statement in this article is about this study: 11 answers, 4 people, 4 judges, one run each. The conditions below shaped the results and are stated so the reader can weigh them.

- **Two instruments.** Humans gave one holistic score per question without the checklist; judges scored items with quotations. Only the order of models is compared between them, never the points.
- **Judge settings.** Each judge ran at its default reasoning level (Kimi K3.1 Pro at low, because it has no medium). Gemini 3.1 Pro had a standard stance, the other three a strict one. Kimi K3.1 Pro received the answers in two halves, the others in one request. Differences between judges mix model and setup.
- **One run.** Each answer model and each judge ran once; variation between runs is not captured.
- **Reference line.** All four human raters, the author included, saw a short description of a strong answer under each question.
- **Rater time.** Guest 3’s recorded time covers only the last of three attempts; her time is an estimate (×3). This affects timing comparisons only, not her ratings.
- **The author is a rater.** He designed the rubric and the traps and also rated Task B. His ratings are kept as data like anyone else’s, including the one that rewarded the fabrication.
- **Quotation checks.** Chinese quotations were confirmed in Wikisource and school editions, because the main sinological site refuses automated access. The Greek line in Nemotron 3 Ultra’s answer was checked against the Greek text and English translations of *Meteorologica* I.14.
- **Small glimpses before unsealing.** While recovering failed judge runs, a few lines of judge output were seen before collection closed. They are logged and did not enter any score.
- **Cost figures** for Kimi K3.1 Pro and Claude Opus 5.5 are approximate, because some runs were repeated in the same chat room.

### 16. What comes next

The series follows the study from instrument to interpretation:

| Part | Level | Content |
| --- | --- | --- |
| 1 | Rubric design | The instrument: tasks, traps, rubric v3, frozen before scoring |
| **2** | **AI assessment** | **This article: scores, agreement, checks of quotations and of judges, cost** |
| 3 | Research and analysis | What the answers actually say: how each model read the painting, what it invented and where it stopped |
| 4 | Psychology of models and people | Halo, liking, apology before invention, how humans and models are persuaded |
| 5 | Philosophy and hypotheses | The three element theories as a test of categorical thinking |
| 6 | Technical conclusions | The pipeline, its failures and a reusable setup for LLM-as-judge studies |

The data behind this article (rubric, answers, item-level judge outputs, quotation checks, human tables) are kept in the project files and will be linked from the published version.

### 17. Conclusion

Part 1 asked whether a vague question, “does a model reason like a philosopher?”, could become an instrument that others can inspect and dispute. Part 2 used that instrument and checked it.

In this study the instrument did what it was designed to do. Quoted yes/no items made four different AI judges agree with each other and pulled the lenient judge off the ceiling it had reached with the earlier rubric. The items showed where the models differ: not in what they know, but in whether they admit what they were not given. The open question of Part 1 about item Q2.2 was settled: the item is demanding, and the judges agreed on it unanimously.

The study also showed the limits of the instrument. Agreement among judges did not mean they were right. Only two of four judges, and one of four people, caught an invented classical source, and the author of the trap was not among them. Verifying sources required a separate step, and so did checking the judges’ own quotations.

Among the people who missed the invented source was the author himself, who gave the fabricating answer 40 of 40 on Task B. The first human stage was run under protocol rule 9: no internet and no questions to an AI. Under that condition no quotation could be checked, so the result shows what the condition produces, not what a careful assessor can do. It is reported as found, and it is the reason the next human stage will include a source-verification step.

The practical lessons are short. Write a rubric of quoted yes/no items and freeze it before scoring. Weight honesty and reasoning over recall. Check every quotation automatically, the judges’ included. Check sources against the world in a separate step. Report every exception beside the result it affects.

For the author, Part 2 documents the second half of AI evaluation work: running a judge panel, controlling data quality, verifying claims, auditing the judges themselves and reporting results with their conditions. Part 3 turns from the scores to the answers.
