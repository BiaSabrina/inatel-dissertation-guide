# 2. Write the chapters

<sub>[Home](../README.md) / [Guide](README.md) / Step 2 of 6</sub>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="../assets/dark/step-2.svg"><img src="../assets/light/step-2.svg" alt="Step 2 of 6" width="100%"></picture>
</p>

**Give each chapter one job, and connect them all.**

## The map

| Chapter | It answers |
|---|---|
| 1. Introduction | Why this question? |
| 2. Background and Related Work | What must we know? |
| 3. Proposal and Method | What did I do? |
| 4. Results and Discussion | What did I find? |
| 5. Conclusion | What is the answer? |

This is a common structure in engineering, not a rule. You can have two method chapters or one chapter per paper, if the thread is still there.

## The order you write is not the order we read

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="../assets/dark/writing-order.svg"><img src="../assets/light/writing-order.svg" alt="Write in this order: method, results, background, conclusion, introduction, abstract" width="100%"></picture>
</p>

Start with what you already know. Finish with what depends on everything else. Write the question and the objectives before all of this.

---

## Chapter 1: Introduction

Include, in this order:

1. Context and problem
2. Gap and research question
3. General objective
4. Specific objectives
5. Contributions, and your publications if you have any
6. Organization of the text

**Sentence starters**

- "In recent years, ... has become important because ..."
- "However, existing methods ..."
- "This work proposes ..."
- "The main contributions are ..."
- "The remainder of this work is organized as follows."

**Avoid** suspense. Say clearly what you did.

## Chapter 2: Background and Related Work

This chapter has two jobs:

- **Background teaches.** Concepts, models and notation that *your* next chapters use.
- **Related work positions.** What others did, what is missing and where you enter.

Group papers by **idea**, not one paragraph per paper.

| Shopping list (avoid) | Grouped by idea (do this) |
|---|---|
| "Silva did A. Souza did B. Santos did C." | "Some methods use coding [1], [2]. They are simple, but they reduce the data rate. Others ..." |

End with a comparison table. The last row is your work.

**Cut it:** if the next chapters never use a concept, it does not belong here.

## Chapter 3: Proposal and Method

1. **System model:** assumptions, variables and notation
2. **Proposal:** a block diagram first, then the details
3. **Setup:** tools with versions, parameters, datasets and random seeds
4. **Baselines and metrics:** compared with whom and measured how

A paper says *what* you chose. A dissertation also says **why**. For example: "We tested three values, and this one was the most stable."

**Test:** could another student repeat your work using only this chapter?

**Verb tense:** past for what you did ("we ran 1000 simulations"), present for models and equations ("the signal is given by").

## Chapter 4: Results and Discussion

For **each** figure or table, write four moves:

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="../assets/dark/four-moves.svg"><img src="../assets/light/four-moves.svg" alt="Four moves for each figure: point, read, explain, connect" width="100%"></picture>
</p>

1. **Point:** what does this figure compare?
2. **Read:** what is the main number or trend?
3. **Explain:** why does it happen?
4. **Connect:** which objective does it answer?

**Example with invented numbers:** "Figure 4.2 compares the running time of both methods. The proposed method takes 2 ms, and the baseline takes 9 ms. This happens because the proposal avoids the matrix inversion. This result meets the third specific objective."

- Use neutral words: *showed, reached, indicated*. The number does not need "incredible".
- If you are not sure about the cause, say so: "One possible reason is ..."
- Negative results count. If something did not work, explain what you learned.

See the four moves in a [worked example](../toolkit/worked-example.md#4-one-figure-four-moves).

**Good figures:** readable axes with units, a caption that explains the figure, and nothing that can be removed.

## Chapter 5: Conclusion

1. **Answer:** return to the question and to each objective, one by one
2. **Limitations:** where is the answer valid, and where is it not?
3. **Future work:** what would you do with six more months?

Do not add new results here.

**Mirror test:** read only Chapters 1 and 5. Do they tell the same story?

## Abstract

Write it last, in five steps: context, gap or objective, method, results, conclusion. Tell the ending and include your main **number**.

The Inatel guidelines ask for both a *Resumo* in Portuguese and an *Abstract* in English, each with keywords. Write the Resumo in one paragraph, without formulas or abbreviations.

## You are done when

- [ ] Every chapter answers its own question
- [ ] Every figure has its four moves
- [ ] Chapters 1 and 5 tell the same story

---

[← Plan](01-plan.md) &nbsp;&nbsp;·&nbsp;&nbsp; [Use the LaTeX template →](03-template.md)
