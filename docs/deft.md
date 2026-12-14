# Deft: what a fine-tuning competitor teaches a prompt-only skill

[Deft](https://deftwriting.com) (Dec 2026) is a new commercial entrant that publishes real measurement. It is closed: proprietary training algorithm, paid API and console, custom models trained per company. Nothing here can be vendored. But its three research write-ups measure things this repo has been arguing about by hand, and one points at an external benchmark.

Full text of all three, the PDF and the figures is archived in [sources/deftwriting/](sources/deftwriting/) in case the originals go offline. Quotes below come from that copy.

## Our assessment in brief

Worth tracking and worth learning from; not worth copying. The research is honest by the standards of company blogs: it publishes judge prompts, shows its baselines, and admits where it falls short. But it is one author, self-reported, with the algorithm undisclosed. What we take from it:

- **AI judges prefer AI text, and Deft measured it.** Their judge rates frontier-model writing above the real human text almost every time. That puts a size on our worry that a Claude judge scoring Claude drafts is biased (§1).
- **An outside style score, with limits.** On PersonalBench, prompted frontier models close about half the gap to a real second piece by the same author; Deft's tuned model closes two-thirds, but on its own training corpus, so the real gap is probably smaller (§2, §3). The benchmark writes its own prompts and uses other people as the floor, so it can cross-check our eval, not replace it.
- **Their showcase samples make things up.** Invented facts and the sample author's friends imported into unrelated pieces, all rewarded by the style metric, all caught by our fabrication gate (§6). Deft is strong on surface style and weak on fidelity to the input, which is where soundlikeme should compete.
- **Rates against a human-vs-human control.** The right test for a tell or a signature habit is how much it varies between real pieces, not whether it appears (§4).
- **Their training setup is our eval's shape.** A standard recipe, so not proof our eval is valid, but a hint that LLM-written briefs could give us more test cases cheaply (§8).

## What Deft is

Started as one researcher's project (Rosmine; the DFT paper is written in the first person, and its models were trained on a home 6× RTX 6000 Ada server), now a company. The core is **Distribution Fine-Tuning (DFT)**: a post-training step after SFT that pushes the *distribution* of a model's outputs toward the training data's, rather than fitting each sample. The algorithm is not disclosed: "DFT is a proprietary training algorithm". Products: a rewrite/generate console, an API, SEO/rewriter/copyeditor agents, a writing-quality scorer, and "DeftStyle", which matches one person's style from a sample.

## The three papers, briefly

**1. [Fixing LLM Writing with Distribution Fine-Tuning](sources/deftwriting/distribution-fine-tuning.md) (May 2026).** Qwen3 4B/8B/14B fine-tuned on 185K cleaned FineWeb documents. Claim: SFT never matches its training distribution at *any* sampler setting. Low temperature gives repetition (53% of texts have three sentences in a row starting with the same word, against 17% for humans); high temperature gives incoherence and stray CJK characters. DFT beats a "super-baseline" that takes the best SFT score over every hyperparameter setting: 14B MMD 0.037→0.018, judge score 0.49→0.80. Three metrics: embedding MMD (content), token n-gram L2 (word choice), and JMQ, a pairwise judge (GPT-5.4-mini) asked which of model text and real human text is "the better response, based off of quality of the writing", reported as 2 × win rate.

**2. [Quantifying and Fixing "Idea Slop"](sources/deftwriting/idea-slop.md) (Sept 2026, draft).** The same question asked 100 times gets the same ideas. GPT-5.6 Sol named the founder "Maya Chen" in 97 of 100 startup articles, put the startup in San Francisco in 100, and launched it on a Tuesday in 91. A judge extracts each answer's ideas; the paper then counts distinct relevant ideas and concepts shared per pair. Injecting a random theme into the prompt widened the ideas but left the template: Maya Chen still in 88 of 100. Their Brainstorm Mode model cut overlap from roughly 4 shared concepts per pair to 1.2.

**3. [Deft is SOTA at matching your personal writing style](sources/deftwriting/style-matching.md) (10 Dec 2026, beta).** DeftStyle on [PersonalBench](https://github.com/yashsawant22/personalbench) ([Sawant 2026](https://arxiv.org/abs/2604.26460)), 1-shot (one sample of the author's writing), 250 prompts from 50 Blog Authorship Corpus authors "not in the training set", which implies DeftStyle was trained on other authors from the same corpus. Scored by LUAR authorship-embedding similarity:

| | LUAR 5v5 | Headroom closed |
|---|---|---|
| Human ceiling (same author) | 0.866 | 100% |
| DeftStyle | 0.792 | 66% |
| Claude Opus 5.5 (low) | 0.758 | 50% |
| Claude Fable 5.2 (medium) | 0.755 | 49% |
| GPT-6.2 Astra (medium) | 0.713 | 29% |
| Cross-author floor | 0.649 | 0% |

The headroom column is ours, using the `(x − floor) / (ceiling − floor)` formula from `evals/README.md`. Note PersonalBench's floor is other human authors, where ours is a no-profile draft.

## What we can learn

### 1. LLM judges prefer LLM text, and Deft's own table shows it

This is the most useful data point in the DFT paper for us. On JMQ, where 1.0 means the judge rates model and human text equally, frontier models score 1.84–1.96 (Table 9): GPT-5.4-mini judges Claude, Gemini, Kimi and GPT text *better* than the real human text, nearly every time. The paper cites the literature behind it: LLM judges favor LLM text ([Laurito 2025](https://arxiv.org/abs/2407.12856)), their own most of all ([Panickssery 2024](https://arxiv.org/abs/2404.13076)). Its judge table shows the spread too: the same DFT-vs-SFT pair gained +11% under GPT-5.5 and +142% under one Claude Sonnet.

Our judges ask a different question ("which reads more like the reference author?", told explicitly to ignore quality), which should blunt this. But it is the same-family threat `NEXT.md` item 5 already names, now with a measured size, and it argues for running at least one non-Claude judge before trusting the 6–0 ablation further.

### 2. PersonalBench is a non-LLM style instrument, with caveats

PersonalBench is MIT and runs locally. It takes a person's writing (at least 5 files each for `profile/` and `reference/`), writes its own neutral topic prompts from the held-out pieces with a gated Llama-3.2-3B, and scores answers with LUAR, a stylometric embedding model rather than an LLM judge. That gives a style score from an instrument that shares no prior with the drafter.

It does not test what our eval tests. It does not use our briefs, and its floor is other humans, not a no-profile draft. LUAR is also sensitive to topic and named entities (see §6), so a profile full of an author's usual subjects could score well without any gain in style. And we lack the inputs: Paul Graham has 3 held-out essays, not 5. Usable as a cross-check on Rufus's corpus, which is large enough, comparing profile-on, profile-off and a raw pasted sample. Not a replacement for the reconstruction eval.

### 3. Prompting gets about half the headroom; fine-tuning gets two-thirds, on its home ground

On PersonalBench, frontier models prompted with one sample close about 50% of the floor-to-ceiling gap. Deft's fine-tuned model closes 66%, while being tested on the corpus its training set came from, 1-shot, against frontier models at low and medium effort only. Raising effort from low to medium bought nothing. So a prompt-based approach is behind, by a margin that is probably smaller than the table shows. Whether a soundlikeme profile adds anything over a pasted sample is unmeasured; §2's cross-check would answer it.

### 4. Tells as rate deviations, checked against a human-vs-human control

DFT's slop-sign analysis compares every "overused" token against a **human-vs-human control**: two disjoint sets of real texts, compared the same way. Overuse no bigger than humans show against each other is noise. Within that frame, em dashes appear in 18.6% of human documents in their corpus, and GPT-5 overuses them by 5.1×, about the same as "targeted" or "trust". The measurement is the rate against a baseline, which is the stance `protections.md` already takes under "micro-conventions are voice".

We should adopt the control for author-specific tells: before a profile marks a pattern as a tell or a signature, check how much it varies between the author's own pieces.

(DFT itself does not quite pass this test: its top overused token is 5.7× against 4.1× in the control, and the author admits DFT outputs "do not pass that test yet". The paper also finds 87% of token-rate distance sits in ten common words like " the" and " is", but says much of that is because L2 weights common tokens heavily, so it is weak evidence about style.)

### 5. Count over many drafts

DFT's argument is that per-sample training misses distribution-level properties. The same holds for evaluation. Our rubric already scores overuse of signature moves below absence, but one draft against one reference can rarely see overuse: the same opener every time, the same closing move, a device in every piece where the author uses it in one of three. A cheap check is to draft five or ten briefs with one profile and count recurring openers, closers, devices and sentence-start runs, against the same counts across the author's real pieces. This needs no new judge and no new corpus, so it is the cheapest follow-up here.

### 6. Fluency and fidelity come apart, and LUAR does not check facts

Read the samples as well as the tables. DFT's showcase sample contains "Because of the irrefutable evidence of his scientific delusions, Copernicus is generally regarded as his most unholy persecutor": human texture, no sense. DeftStyle's PersonalBench examples add specifics the topic summary never supplied: "90 people applied for the hermit job", a "melancholic" hermit wanted by the National Trust, and a Starbucks on Lundy, which has none. They also import the sample author's private cast ("Nick", "George") into an unrelated topic. Opus does the same: "over 200 people" applied, and Nick and George turn up again. Some details happen to be true (Shugborough is a National Trust estate); none came from the input. LUAR rewards all of it, because invented detail in the author's register looks more like the author.

Our rubric's fabrication gate would score every one of those samples a 1 for Concreteness. Any LUAR score we run must sit beside that gate. The same goes for detectors: "Pangram scores it 100% human" measures detector evasion, and we should never cite a detector score as a voice result.

### 7. Prompting cannot remove the model's defaults

The idea-slop result sets a limit on prompt-only approaches. A forced theme changed what the article was about and left the fictional template intact: Maya Chen, San Francisco, Tuesday, an $18M seed round, an unverified internal benchmark, a skeptical expert. A skill cannot retrain that away. It can make sure the brief supplies the specifics and refuse to invent the rest, which is the fabrication gate's job. Deft's product makes the same bet from the other side: its input form asks for the prompt, an outline with "any stats/quotes", the style and the use case, "to force people to think more about what they're writing". `draft` should ask for an outline with real specifics before writing, rather than filling gaps with plausible ones.

### 8. Their training data looks like our eval

DFT's data pipeline takes a real document, has an LLM write a prompt and a bulleted outline (facts and quotes included; 25% of outlines left empty) that would produce it, and trains the model to turn that back into the original. That is the same shape as our reconstruction eval, and their sample prompt (Adam Smith, four flat bullets) could pass for one of our `brief.md` files. It is a standard training recipe, so it says little about validity as an eval. The practical point: LLM-written briefs, hand-reviewed and frozen, would make more practice-author cases cheap. Not for Rufus's own cases, where leakage matters most.

## What not to take

- **The DFT numbers as settled.** One author, self-reported, algorithm undisclosed, judged mostly by GPT-5.4-mini, a judge §1 shows to be biased toward LLM text. The effect sizes are large next to the noise visible in the data-size table, so the direction is probably real.
- **"SOTA" on PersonalBench.** A new benchmark (3 GitHub stars at time of writing), a 250-prompt subset, frontier models at low and medium effort only, and a DeftStyle trained on the test corpus.
- **Anything for `tells.md`.** Deft's position is that slop signs disappear once the distribution is right. That agrees with ours, that the banlist is a commodity.

## Follow-ups

Added to `NEXT.md`, in order:

1. Multi-draft rate check for repeated openers, closers, signature devices and sentence-start runs (§5).
2. A non-Claude judge on the existing pairwise comparisons (§1).
3. PersonalBench cross-check on Rufus's corpus: profile-on vs profile-off vs raw pasted sample, always read beside the fabrication gate (§2, §6).
