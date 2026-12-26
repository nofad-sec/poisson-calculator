# Football Poisson calculator

**Open it here: https://nofad-sec.github.io/poisson-calculator**

Type average goals for two teams and get the chance of a win, a draw, over 2.5, both teams to score and every exact score. Add a market price to see the gap after the fee.

No install, no signup. It works in the browser, on a phone too.

## How to use it

1. Put in how many goals each team scores and concedes per game: home games for the home team, away games for the away team.
2. Open "League averages" and put in the averages of your league.
3. Read the chances and the fair price.
4. Type the market price in cents to see the gap.
5. Press "Copy link" to share the match with your numbers inside the link.

## The maths

```text
home goals = home scored x away conceded / league home average
away goals = away scored x home conceded / league away average
chance of k goals = e^-m x m^k / k!
```

Plain Poisson gives too few low draws, so the page adds the Dixon-Coles fix (rho = -0.10 by default, 0 turns it off).

```text
gap = model chance - price - 0.05 x price x (1 - price)
```

The last part is the taker fee Polymarket charges on sports (December 2026).

## What it does not know

Injuries, line-ups, red cards, motivation, tired legs. A big gap often means the market knows something the averages do not. This is maths practice, not betting advice.

Made by [@nofadsec](https://x.com/nofadsec)
