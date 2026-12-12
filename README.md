# SIG Predictions Cup Trading System

Python trading system built for Susquehanna's Predictions Cup. It prices baskets of election contracts using their settlement rules, checks available liquidity, and manages multi-leg execution under exposure and cash limits.

## How it works

1. **Verify the payoff.** A matched basket of NO contracts on mutually exclusive winners has a normal-settlement floor of `n - 1` per matched share across `n` legs. The engine verifies that contracts refer to the same race, stage and settlement rules, and handles cancellations and refunds separately.
2. **Size against the order book.** The planner evaluates executable depth at each price breakpoint, then reduces size when liquidity, cash reserves or basket limits bind. It weighs exits against the value of keeping capital committed until settlement.
3. **Reconcile execution.** The runner records each order intent and its idempotency key before submission. It reconciles ambiguous responses against the venue, cancels resting remainders and handles partial fills within a repair budget.

## Explore the code

| Component | What to inspect |
| --- | --- |
| [Decision engine](decision_engine.py) | Settlement checks, executable depth and forecast sensitivity. |
| [Basket planner](arb_engine.py) | Depth-aware sizing and entry and exit decisions. |
| [Hosted runner](hosted_runner.py) | Durable checkpointing and order recovery. |
| [Execution tests](tests/) | Examples of partial-fill recovery, cash reconciliation and duplicate prevention. |
| [Cross-venue research](CROSS_VENUE_RESEARCH.md) | Research comparing prediction-market contracts across venues. |

## Run the tests

Use Python 3.10 or later. The core suite uses the standard library and runs without an exchange account.

```bash
python -m unittest discover -s tests -v
```

These tests cover implementation behaviour with fixtures, including failed checkpoint writes and recovery after an unknown order response. Profitability depends on settlement assumptions, available liquidity and actual fills.
