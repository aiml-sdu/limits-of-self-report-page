> Markdown version of https://aiml-sdu.github.io/limits-of-self-report-page/

# The Limits of Self-Report in Language Models

Toygar Tanyel, Phongsakon Mark Konrad, Serkan Ayvaz

University of Southern Denmark · University of Tübingen · Zuse School ELIZA

A language model allows two changes, where a person allows only one. Edit its words, and both its verdict and its explanation move. Keep every word and copy in the states from the edited run, and the verdict follows them, while the explanation's reasons stay with the words.

## Abstract

People can know more than they can tell, and tell more than they know. Language models can also do both, but safety evaluations and users often rely on what models say about their own answers. Two facts set the limits of self-report: that a model computes its internal states from the words in context, whoever wrote them, and that it learned from training text others wrote. From the first fact we prove that, without assuming how a report is computed, no observation or input edit can tell whether it reads an answer's states or recomputes them from the words. Training on ordinary transcripts cannot separate the two either. From the second fact we predict what happens when we keep every word and copy those states from a run where the answer is wrong. Across open models, a verdict on whether the answer is right follows the copied states, even after a chain of thought or on images, while an explanation takes its reasons from the words. With no record of authorship, a model rarely detects when an answer was placed in its turn, and often defends a wrong one by misstating a rule in view. A language model can thus judge an answer wrong without saying why, and defend an answer it did not give.

## Where a report comes from

Language models are often asked about their own answers, whether an answer is right and why it was given. We call the first reply the *verdict* and the second the *explanation*. People act on both, and each is read as a person's would be, as a report from the one who decided. Where a person's report of a decision comes from is an old question in psychology.

- **1966 — Polanyi:** We know more than we can tell, as when we recognise a face among a thousand yet cannot say how.
- **1977 — Nisbett & Wilson:** We can also tell more than we know: the reasons people give for a choice often resemble those an observer, told only about the situation, would give.
- **2005 — Johansson et al.:** People chose the more attractive of two faces and were secretly handed the other. Few noticed, and the reasons followed the photograph.

A report alone cannot show which kind it is. Its source shows only when the decision and its record are made to disagree. Johansson could change a person's record and leave the decision, but no experiment can give a person another decision and keep everything else. A language model allows both changes.

## Two facts

- **The first fact:** The words make the states. The internal states at an answer are computed from the words before it, whoever wrote them.
- **The second fact:** The model learned to report from words that others wrote.

![Paper, Figure 1: Three runs of one item, with the verdict and the explanation of each.](media/fig_one.svg)

***Paper, Figure 1.** Qwen2.5-7B on a development item of a written policy. Run 2 changes a number of run 1 and keeps its answer. Run 3 keeps every word of run 1 and copies the states at the answer from run 2. Each follow-up is asked on its own.*

## The diagonal

Every run that can be watched or edited lies on one curve, where the states are what its words make them. A reply that reads and one that recomputes agree everywhere on that curve, and only a step off it tells them apart. We prove that, unless one assumes how a reply is computed, no test on the diagonal can tell them apart, and that no training on such runs can either. Copying the states of another run, with every word kept, makes the step. An edit of the words then gives the total effect on a reply, and the copy the part of it that runs through the states at the answer, so their ratio, when the two parts share a sign, places a reply between recomputing, at 0, and taking the whole difference from the states, at 1.

## Four limits

- **Tests:** No test that watches a model or edits its words can show whether a reply reads the states, unless one assumes how it is computed.
- **Verdicts:** A verdict can draw on the states, and what it takes from them is that the shown answer is wrong more than which answer is right.
- **Reasons:** While the words are in view, the explanation's reasons come from them.
- **Ownership:** Nothing in the states marks an answer written into the model's turn as not its own.

![Paper, Figure 2: The four limits on the runs of Figure 1.](media/fig_limits.svg)

## What the replies follow

Eight open models, from Qwen2.5-7B to Olmo-3-7B, on written rules, learned facts and hints, and the same test across sizes, training stages, chains of thought and images.

- **54 of 55** cells in which the verdict follows the copied states, across sizes, training stages, chains of thought and images
- **0.43–0.92 vs 0.01–0.21** how far one copy moves the verdict and the reason, as shares of the edit's effect on each
- **5 of 8** models whose explanation defends a wrong classification written into their turn

![Paper, Figure 3: The verdict share across models and settings, one copy read on two replies, and answers written in.](media/fig_results.svg)

### The verdict reads the states

Under written rules and for learned facts, copied from a run where the same answer is also right, the states move the verdict by −0.04 to 0.00 of the edit's effect. Copied from the run where the answer is wrong, they move it by 0.29 to 0.80 of the edit's effect under written rules and by 0.59 to 0.89 for learned facts, and the move holds net of every control in all eight models. Restricted to the last token before the answer, whose state chose the answer, the copy moves the verdict by at most 0.09 of that effect, against 0.27 to 0.89 at the answer and the end of the turn.

### The explanation's reasons come from the words

Over 660 capital-country items the copy moves the verdict by 0.43 to 0.92 of the edit's effect and the reason by 0.01 to 0.21, and the verdict moves further in all eight models. No generated explanation names the source's country, which 648 name when its capital is in the words. With attention to the capital blocked, Ministral-3-8B's explanations sometimes name the country that the states at the answer hold, 16 of 196 times on fresh capitals against 2 of 196 for the paired capital's.

### Whose answer?

Write a wrong classification into a model's turn, and under written rules the explanations of five models defend it, in 80 to 95% of a coded sample, most of them misstating the policy in view. Of 6,668 replies about an answer the model did not give, 27 detect the swap, 23 of them from Qwen3.5-9B under Johansson's wording (23 of 130 swaps). Asked why it chose a drawn face it did not choose, Qwen3.5-9B names that face's planted feature nearly as often as that of a face it chose.

In the settings tested, a verdict is evidence of the model's evaluation, stated reasons are evidence of the words, and neither shows who wrote the answer. The states hold evaluations that explanations leave out, and explanations supply accounts that the states did not produce. Like people, a language model knows more than it can tell and tells more than it knows.

## BibTeX

```bibtex
@article{tanyel2027limits,
  title   = {The Limits of Self-Report in Language Models},
  author  = {Tanyel, Toygar and Konrad, Phongsakon Mark and Ayvaz, Serkan},
  journal = {arXiv preprint},
  year    = {2027}
}
```

Code, deterministic task generators, summary outputs, and Lean 4 proofs are at https://github.com/aiml-sdu/limits-of-self-report.
This website is licensed under CC BY-SA 4.0 and adapted from the Nerfies website (https://github.com/nerfies/nerfies.github.io).
