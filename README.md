# OSRS Grand Exchange Arbitrage Scanner

A command-line tool that pulls live Old School RuneScape Grand Exchange prices and
ranks the best money-making trades right now across four different strategies. It
reads public market data only. It never touches your account or the game client,
so there is nothing here that can get you banned.

The whole project started from one idea: the Grand Exchange is a real market, so
the same things that make money in real trading (spreads, margins, liquidity, and
mispricings) make money here too. Each scanner below is a different way of turning
a structural price gap into profit.

## What it does

The tool runs four independent scanners and prints them as ranked tables. By
default it runs all four and auto-refreshes every 10 minutes.

1. **Decant arbitrage (potions).** Potions come in 1 to 4 dose sizes, and decanting
   between sizes is free at Bob Barter or Zahur. Doses are the conserved unit, so
   the real value is price per dose. The scanner buys the dose size that is cheapest
   per dose, decants to the size that sells highest per dose after tax, and counts
   the value of the empty vials you free up.

2. **Item-set arbitrage (armour and weapon sets).** A Grand Exchange clerk can pack
   loose armour pieces into a boxed set or unpack a box into pieces, free and
   instant. The box and the sum of the pieces rarely trade at the same price. The
   scanner ranks whichever direction (pack or unpack) is profitable after tax.

3. **High Alchemy arbitrage.** Every item has a fixed high-alch value set by Jagex.
   Any item whose Grand Exchange price is below that value, minus one nature rune,
   is guaranteed profit per cast. High Alchemy pays no Grand Exchange tax because
   you are not selling on the market. Assumes a fire staff so the fire runes are free.

4. **High-value flips.** Classic buy-low, sell-high on expensive items (5 million gp
   and up by default). Not arbitrage. You place a buy offer at the bid and a sell
   offer at the ask and keep the spread after tax. This is how you scale past the
   ceiling that buy limits put on the other three strategies.

There is also a standalone spreadsheet, `osrs_decant_calculator.xlsx`, which is a
manual version of the decant math for when you want to work a single flip by hand.

## Setup

You need Python 3. There are no third-party dependencies, so there is nothing to
install.

1. Open `osrs_potion_arbitrage.py` and set `USER_AGENT` near the top to something
   that identifies you, such as your RuneScape name or an email. The OSRS Wiki API
   asks for this and will block requests that use a generic agent. This field ships
   as a placeholder on purpose.

2. Run it:

```
python osrs_potion_arbitrage.py
```

## Usage

```
python osrs_potion_arbitrage.py            # all four scanners, auto-refresh every 10 min
python osrs_potion_arbitrage.py --potions  # only the decant scanner
python osrs_potion_arbitrage.py --sets     # only the item-set scanner
python osrs_potion_arbitrage.py --alch     # only the high alch scanner
python osrs_potion_arbitrage.py --flips    # only the high-value flip scanner
python osrs_potion_arbitrage.py --once     # run a single scan and exit (no loop)
python osrs_potion_arbitrage.py --csv      # also write each table to a .csv file
python osrs_potion_arbitrage.py --sort per_limit     # rank by total profit, not ROI
python osrs_potion_arbitrage.py --interval 300       # refresh every 5 minutes
python osrs_potion_arbitrage.py --min-price 20000000 # raise the flip floor to 20m
python osrs_potion_arbitrage.py --why "Saradomin brew"  # explain one item in detail
python osrs_potion_arbitrage.py --selftest # run on baked-in data, no network needed
```

Press Ctrl+C to stop the auto-refresh loop.

## Reading the tables

Across every table, two numbers mean the same thing:

- **gp/unit** (or **margin** on the flip table) is the net profit on one single trade,
  after the 2 percent Grand Exchange tax.
- **gp/limit** is that per-unit profit multiplied by the item's 4-hour buy limit. It
  is the most you could make in one buy-limit window, so treat it as a ceiling.
- **ROI** is profit divided by the capital you put in. Use it to see where your gold
  works hardest.

Liquidity columns tell you whether you can actually fill the trade:

- **24h vol** is how many units traded in the last day. Higher means faster fills.
- **min vol** (sets) is the thinnest leg you have to trade through.
- **age** (flips) is how many hours since the staler side of the spread last traded.
  A fat margin on a price that last moved 20 hours ago is usually a mirage.

## How it works

Data comes from the official OSRS Wiki real-time prices API
(`https://prices.runescape.wiki/api/v1/osrs`), the same source behind osrs.exchange
and the other trackers. It is a community project run by the Wiki and RuneLite that
records real player transactions.

A few facts the tool bakes in:

- The Grand Exchange sell tax is 2 percent, it rounds down per item, items under 50 gp
  are exempt, and it is capped at 5 million gp per item. Buying is never taxed.
- The API's volume figure only counts RuneLite-client trades and is measured over the
  previous Grand Exchange update period, so it can lag or read low right after the
  weekly Wednesday update. Trust the price feed more than the volume feed, and use
  osrs.exchange or your own order book to confirm liquidity on thin items.

## Honest limitations

- **Volume data is unreliable.** See above. The scanner shows it, but do not trust a
  zero blindly, especially right after an update.
- **Decanting and sets do not scale forever.** Buy limits and thin high-dose volume
  cap how much you can move. This is why the flip scanner exists.
- **High Alchemy is click-intensive.** The profit is real but the true cost is your
  time, since you press a button per cast, up to about 1,200 per hour.
- **Expensive flips carry real risk.** A wide spread on a thin item often reflects
  illiquidity, not free money. Your gold can get stuck. The age and volume columns
  are your guard.
- **The scanner sees the present, not the future.** It finds spreads that exist now.
  It cannot predict that an update will drive demand for a particular item. That kind
  of directional bet is your own read on the game, not something any tool can hand you.

## Files

```
osrs_potion_arbitrage.py       the scanner (latest version, the one you run)
osrs_decant_calculator.xlsx    standalone manual decant calculator
versions/                      milestone snapshots of the code as it grew
CHANGELOG.md                   the full development history
```

## Disclaimer

This tool reads public market data through a public API. It does not automate
gameplay, does not interact with the game client, and is not a bot. It is a research
and analysis aid, the same category as looking at a price chart. Use your own
judgment on every trade.

Not affiliated with Jagex or the OSRS Wiki.
