# 1. Plan

<sub>[Home](../README.md) / [Guide](README.md) / Step 1 of 6</sub>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="../assets/dark/step-1.svg"><img src="../assets/light/step-1.svg" alt="Step 1 of 6" width="100%"></picture>
</p>

**Turn a topic into a question you can answer.**

Do not start with the title or the introduction. Start with the question.

## 1.1 From problem to question

| Step | Ask yourself | Example |
|---|---|---|
| Problem | What is not working well? | OFDM signals have high peaks, which is bad for the power amplifier. |
| Gap | What is still missing in the literature? | Many methods reduce the peaks, but they require a lot of processing. |
| Question | What do I want to find out? | Can we reduce the peaks at a lower computational cost? |

A good question already tells you what to measure. Here: the peaks and the cost.

**To find the gap,** complete this sentence: *"Many people have studied this. However, ..."*

## 1.2 Objectives you can prove

You need **one general objective** (one sentence) and **three to five specific objectives** (the steps to get there).

| Hard to prove | Easy to check |
|---|---|
| Study 6G networks | Implement method A in simulator B |
| Understand machine learning | Compare A with two baselines in terms of BER |
| Improve the system | Measure the running time of A |

**Useful verbs:** implement, compare, measure, model, evaluate, validate.

**Test:** at the end, can someone open your results chapter and check whether the objective was met? If not, rewrite it.

## 1.3 Scope

Write down what you will **not** do. For example: "This work considers only a single user" or "Hardware tests are not included". This protects you in the defense and keeps the work possible.

## 1.4 The one-page map

Fill in the [one-page map](../toolkit/one-page-map.md). For each objective, write the method and the figure or table that will prove it. **Empty cells are your to-do list.**

> [!TIP]
> Send this page to your supervisor before you write the first chapter. Changing a page is easy. Changing a chapter is not.

See a [complete example](../toolkit/worked-example.md), from the topic to the abstract.

## Common mistakes

- Choosing the method first and looking for a problem later
- A question that needs five years to answer
- Objectives with "study" or "understand"
- An objective without any figure, table or proof

## You are done when

- [ ] You can say your question in one sentence
- [ ] Every objective has a method and a figure or table
- [ ] Your supervisor has seen the one-page map

---

[← Guide](README.md) &nbsp;&nbsp;·&nbsp;&nbsp; [Write the chapters →](02-chapters.md)
