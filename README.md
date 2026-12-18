<p align="center">
  <a href="https://khang99kl.github.io/dow-jones/">
    <img src="docs/assets/banner.svg" alt="Dow Jones" width="840">
  </a>
</p>

<a href="https://khang99kl.github.io/dow-jones/">⬆️ Open the Dow Jones website</a>

<h1 align="center">Dow Jones</h1>

<p align="center"><em>Dow Jones Industrial Average toolkit: index level, 30 components, breadth and momentum from one bundled CSV.</em></p>

---

## What it does

- 30 DJIA components with daily snapshot
- Index level, 1d/30d change, breadth (advancers vs decliners)
- Momentum score per component

## Quick start

```bash
git clone https://github.com/khang99kl/dow-jones
cd dow-jones
pip install -r requirements.txt
python -m dow_jones scan
```

## Sample output

```text
DJIA 43,512.18  +0.41%  |  18 up / 12 down  |  30d +3.2%  |  top: AAPL +1.9%
```

## Markets & indices

Covers the Dow Jones Industrial Average (DJIA) and the 30 US large caps; S&P 500, Nasdaq and global indices (Hang Seng Index, Nikkei 225) are referenced for breadth context.

## FAQ

**What is the Dow Jones Industrial Average?** — A price-weighted index of 30 large US companies — this CLI reads a bundled snapshot of its components.
**Do I need an API key?** — No — bundled daily CSV works offline.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{dow_jones,
  title = {Dow Jones},
  author = {khang99kl},
  year = {2026},
  url = {https://github.com/khang99kl/dow-jones}
}
```

Code: https://github.com/khang99kl/dow-jones

## Disclaimer

Educational and informational use only. Not investment advice.
