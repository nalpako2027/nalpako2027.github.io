---
title: "Causal Inference: The Simpson Paradox"
categories:
  - Blog
tags:
  - Data Science
  - Causal Inference
  - Simpson's Paradox
  - Statistics
  - Experiment
  - Alternative Explanations
header:
  teaser: "assets/images/ab_test_simpson_single.gif"
---
In an A/B test, a new feature wins on Friday.
It wins again on Saturday.
Combine the two days together… and it loses. 🤯

This isn't a math trick. It comes from a real Microsoft experiment, and it's one of the clearest lessons I know on what it takes to claim causation.
In their KDD 2009 paper, Crook, Frasca, Kohavi and Longbotham describe an A/B test run with a traffic ramp-up:
• Friday: the new version (Treatment) got only 1% of traffic
• Saturday: it was ramped up to 50%
The results (conversion rate):
• Friday: Treatment 2.30% vs Control 2.02% → Treatment wins
• Saturday: Treatment 1.20% vs Control 1.00% → Treatment wins
• Pooled: Treatment 1.22% vs Control 1.68% → Treatment "loses"

<div style="text-align: center;">
  <img src="/assets/images/ab_test_simpson_single.gif" style="width: 100%; max-width: 100%; height: auto; margin: 20px 0; border-radius: 4px;" alt="experimental_vs_psm">
</div>

That's Simpson's paradox: a pattern in every subgroup reverses when the groups are combined.
The key idea behind causal claims is eliminating alternative explanations (in addition to correlation and temporal precedence). Seeing a difference isn't enough. You have to rule out the other things that could have produced it.
Here, the pooled result has an alternative explanation: the day.
The day affects:
1- who gets the treatment (1% on Friday, 50% on Saturday)
2- who converts (everyone converts less on Saturday)
That makes the day a confounder. In the pooled data, "being in Treatment" mostly means "visiting on Saturday". 98% of Treatment's visitors came on the weak day, compared with only 34% of Control's. So the pooled "loss" may not be about the feature at all. It may just be about the calendar.
Randomization is the usual tool for ruling out alternative explanations, but here it only held within each day, because the traffic split changed. Comparing Friday with Friday and Saturday with Saturday removes the day as an explanation. What remains is the feature's effect, and it's positive: about +0.24 points.
The takeaways I keep coming back to:
🔹 A causal claim is only as strong as the alternative explanations you've ruled out
🔹 An aggregate number is a weighted average, so always ask "weighted by what?" 
🔹 In A/B testing, a changing traffic split can quietly bring back the confounding that randomization was supposed to remove. The theory matters.

I built a small animation from the paper's published numbers to make the Simpson Paradox visible 👇
📄 Paper: Crook, T., Frasca, B., Kohavi, R., & Longbotham, R. (2009). Seven pitfalls to avoid when running controlled experiments on the web. KDD '09.

