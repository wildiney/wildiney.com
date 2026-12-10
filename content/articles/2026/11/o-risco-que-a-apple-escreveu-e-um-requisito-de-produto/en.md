---
title: "The risk Apple wrote down is a product requirement"
date: "2026-11-12"
description: "In its annual report, Apple warns that AI agents may act in unpredictable and irreversible ways. For product designers, those are design requirements written in legal language."
tags: ["AI agents", "Apple", "Nielsen's heuristics", "reversibility", "acceptance criteria"]
thumbnail: "/images/articles/o-risco-que-a-apple-escreveu-e-um-requisito-de-produto/cover.webp"
---

Apple wrote in its annual report (the 10-K), released on November 3, that AI agents may act in unintended or unpredictable ways. The AI risk factor speaks of reputational, competitive and financial harm. Anyone designing products will also find there design requirements written in legal language.

The paragraph describes agents that access systems, change code, send communications and complete transactions. On the consequences, the text notes that deleting data or completing transactions may be difficult or impossible to reverse. On testing, it states that many of these technologies are not deterministic, that their behavior may be difficult to anticipate, control, test and audit, and that errors can compound across multi-step workflows.

We can read irreversibility as a criterion for autonomy. Nielsen's heuristic 3 (user control and freedom) asks for an emergency exit to leave the unwanted action without going through an extended process. On a screen, the emergency exit comes after a click by the user. With an agent, it comes after an action the user may not even have seen, so it has to exist beforehand. Heuristic 5 (error prevention) gives one form of that "beforehand": a confirmation option presented to users before they commit to the action.

In a multi-step workflow, the small error in step two becomes the premise of step three, and the agent carries on from there. If only the final result is checked, nobody knows where the error began. And when the technology is not deterministic, repeating the same request may produce a different path, which makes testing the final result even less informative.

These readings can be turned into steps:
1. List every action the agent can execute and mark whether it can be undone.
2. Ask the user to confirm actions that cannot be undone (deleting, paying and, depending on the product, sending) and let reversible ones run with a notice and an undo button.
3. Log every step of the workflow, with what the agent read and what it decided.
4. Write acceptance criteria for each step, in addition to the final result.

From this comes a design rule: the harder an action is to test, the earlier the user needs to be able to stop it. Confirmation before, when there is no way back; undo after, when there is.

---

Sources: [CNBC](https://www.cnbc.com/2026/11/03/apple-warns-of-ai-agents-behave-in-unintended-or-unpredictable-ways.html) · [SEC (Apple 10-K FY2026)](https://www.sec.gov/Archives/edgar/data/0000320193/000032019326000026/aapl-20260926.htm) · [Nielsen Norman Group](https://www.nngroup.com/articles/ten-usability-heuristics/)
