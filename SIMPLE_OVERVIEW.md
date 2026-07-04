# System 3 (The Guardian) — Plain-Language Overview

> The easy version. For the full technical design, see
> [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md).

## The one-sentence version

System 3 is the **cautious accountant** who stands between your trading brain and
your money, and whose only job is to say **"yes, no, or yes-but-smaller"** to every
single trade.

## The story

Think of the whole setup as three people running a trading business:

- **System 1 (the Brain)** is the researcher. It sits at home studying charts,
  testing ideas, and figuring out *which strategies work*. It's smart but it's not
  always around — sometimes its computer is off or offline. That's fine, because
  research doesn't need to happen live.
- **System 2 (the Hand)** is the trader on the phone with the broker. When told
  "buy this, sell that," it presses the buttons. It's fast and obedient — but it
  never decides *how much* to bet.
- **System 3 (the Guardian)** is the accountant with the checkbook. Before the
  Hand is allowed to place any trade, it must ask the Guardian: *"Can I do this?"*
  The Guardian checks the rules and either approves it, shrinks it, or blocks it.

## What the Guardian actually checks

When a trade idea comes in, it runs down a simple checklist — like a bouncer
checking IDs:

1. **Are we even allowed to trade right now?** (Not paused, not in timeout after
   big losses.)
2. **Have we already lost too much today or this week?** If yes → no more trades
   until tomorrow / next week.
3. **Are we betting on too many things at once?** Max 5 trades open, and not too
   much on any one currency.
4. **Are these bets secretly the same bet?** (EUR/USD and GBP/USD usually move
   together — two of those isn't diversification, it's double risk.)
5. **How much should we bet?** It does the math based on how well this strategy
   has *actually* been doing lately — not what the backtest promised. Bad recent
   record → smaller bet.
6. **Is this a dumb time to trade?** Right before the weekend, near big news
   events, on holidays → no.

If **anything** is unclear or broken — missing data, a glitch, whatever — the
answer is automatically **NO**. It never guesses. And if the Guardian itself goes
offline, the Hand stops trading entirely rather than trade unsupervised.

## Its other jobs

- **Emergency brakes:** if losses pile up (say, 5 losses in a row, or the account
  drops 20% from its peak), it slams the brakes on everything automatically — no
  human emotion involved.
- **The diary:** it writes down every trade, every decision, and every "no" with
  the reason — so you can always look back and see exactly what happened and why.
- **Texting you:** it sends you Telegram/email messages — "trade opened," "trade
  lost," and loudly, "EMERGENCY BRAKE PULLED."
- **Training wheels:** it only lets the system graduate from play money → tiny
  real money → more real money after it *proves* it's profitable at each stage.

## How the three talk to each other

They never talk directly — they leave messages in the cloud, like shared mailboxes:

- The **Brain** drops its research ("here are the good strategies") in the cloud
  whenever it's online.
- The **Hand** and the **Guardian** pass notes through the cloud constantly:
  "can I make this trade?" → "yes, but only $200 of risk" → "done, here's what
  happened."
- The **Guardian** drops its diary in the cloud, and the Brain reads it whenever
  it wakes up, to learn what's actually working.

This is why the Brain being offline doesn't matter: live trading only needs the
Hand and the Guardian, and both stay on 24/7. The Guardian also keeps **its own
notebook on its own computer** — it never depends on the Brain's computer being on.

## Why it exists at all

Because the #1 way trading accounts die isn't bad strategies — it's **one bad day
with no limits**: betting too big, revenge-trading after losses, stacking
correlated positions. The Guardian is a set of rules that can't be argued with,
running on a cheap little computer that never sleeps. Its motto is:

> **It's more important to not lose everything than to win more.**

Everything in the technical doc — the queues, the databases, the "Gate A–J" — is
just the engineering needed to build this accountant reliably.
