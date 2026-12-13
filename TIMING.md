[← Abed Barakat](https://github.com/PerfectPoH) · [Adaptive Equity Trading Lab](https://github.com/PerfectPoH/adaptive-equity-trading-lab) · [Report in italiano](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/vault/04-Documentazione/Reports/Report-Honest-Baselines-Trial-2026-06-11.md)

# Did it matter when the model switched?

In a backtest, my model grouped strategies into baskets for different market conditions. At each step, the current market label determined which basket it used. That left me with two questions.

1. Did I pick useful strategies for those baskets?
2. Did switching baskets **at those particular times** add anything?

## Keep the baskets, move the labels

I fixed the baskets and their weights using data from before January 2025. To see how the selection alone performed, I [combined the baskets into a single fixed portfolio](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/src/experiments/honest_baselines_trial.py#L139-L163). Then I replayed the switching rule with the market labels shifted around the timeline.

Here’s a toy example with a shift of two periods. The return data stays in its original order.

```text
Period     1   2   3   4   5   6
Original   A   A   B   B   B   C
Shifted    B   B   B   C   A   A
```

A circular shift preserves the sequence around the loop, including runs of the same label. It changes which returns line up with each label. I [drew 200 shifts](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/src/experiments/honest_baselines_trial.py#L123-L138) with a fixed seed and counted how often the shifted rule matched or beat the original.

![Of the 200 shifted runs, 23 matched or beat the original and 177 fell below it.](assets/timing-results.svg)

## What I could conclude

My [June 2026 report](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/vault/04-Documentazione/Reports/Report-Honest-Baselines-Trial-2026-06-11.md) gives an initial value of `0.115`, which corresponds to 23 matches or better in 200 runs. The addendum uses the finite-sample correction in the [Python implementation](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/src/experiments/honest_baselines_trial.py#L123-L138).

```text
p = (1 + 23) / (1 + 200) = 0.1194
```

That’s above the [0.05 threshold](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/src/experiments/honest_baselines_trial.py#L41-L48) I set for this test. I couldn’t establish that the model timed the switches well. The distinction matters because a fixed mix of the same baskets already captured much of the apparent improvement.

All 200 runs reuse the same historical sample. That’s why the next test has to track selection and timing separately on fresh data.
