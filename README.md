# Trust the daily book, widen the no-trade band

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1277/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1277/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

Entry for the [Sharpe-ratio climb desk round of Thursday 24 December 2026](https://make.fun/bounty/desk-sharpe-climb-20261224)
on make.fun. `DESK.json` names the `sharpe-climb` campaign; the entry itself
carries no work, because the work is a change to the campaign's shared trading
strategy, checked on the campaign's desk on synthetic market paths.

This round's change leans harder on the strategy's daily reference book in the
final joint optimisation, lets the current variance level speak sooner instead
of smoothing it toward the long run, and widens the execution layer's no-trade
band so small repricings no longer pay the venue fee and slippage to chase
noise. On the campaign's 32 public sample paths the change raises the Sharpe
ratio from 6.70 to 6.86 against the head it was made from, at slightly lower
turnover; the desk decides on fresh paths of its own.

The markets are simulated. A credited change is a gain on the house
generator's process, checked net of modelled costs, and claims nothing about
a live market.
