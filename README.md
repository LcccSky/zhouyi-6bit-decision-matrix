# Zhouyi 6-Bit Combinatorial State Matrix & True Solar Time Engine (`2^6 = 64`)

> **Live Tool:** Official open reference & computational engine behind [**HexSage**](https://hexsage.ai) — a free online **I Ching reading** website, **Six Lines (Liu Yao / Najia) calculator**, and **50-stalk yarrow simulator** (no login required).

An open, zero-dependency **Python & TypeScript** reference specification mapping the classical 64 hexagrams of the *Zhouyi* (*I Ching* / Book of Changes) onto a **6-bit binary hypercube** (`Q₆ = {0, 1}⁶`), paired with exact line-generation probability distributions (`1:3:3:1` vs `1:3:5:7`) and astronomical **Equation-of-Time True Solar Time** calibration.

## Installation (`PyPI` & `npm`)

Zero runtime dependencies across both Python (`>=3.8`) and Node.js / TypeScript (`ESM` + `CommonJS` + `.d.ts`):

```bash
# Python (PyPI)
pip install zhouyi-6bit

# CLI usage
zhouyi-6bit --method yarrow
zhouyi-6bit --shao-yong 16 85
zhouyi-6bit --hex 16

# Node.js / TypeScript (npm)
npm install zhouyi-6bit
```

## Live Interactive Workbenches & Reference Modules

- **Primary Research Workbench**: [Free Online I Ching Reading & 3-Coin Workbench (HexSage)](https://hexsage.ai/) — browser-based 6-line state-transition sandbox with True Solar Time calibration (no login required).
- **6-Line Multi-Mode Calculator**: [Free I Ching Generator & Hexagram Calculator](https://hexsage.ai/i-ching-generator) — unified 3-coin, 50-stalk, and two-number deterministic modulo engine.
- **Jing Fang Six-Line (Liu Yao) Calculator**: [Six Lines Liu Yao I Ching Calculator & Najia 8-Palace Matrix](https://hexsage.ai/six-lines-najia) — deterministic bitwise XOR palace evolution, `Shi-Ying` coordinates, and True Solar stem-branch compiler.
- **Astronomical & Mathematical Specification**: [SPEC-v2.5.0 Methodology Whitepaper](https://hexsage.ai/methodology) — Spencer (1971) Equation of Time formulas, solar-term anchors, and 8 cross-timezone diagnostic vectors ([`llms-full.txt`](https://hexsage.ai/llms-full.txt)).
- **Yes or No Timing Audit**: [Free Online Yes or No Oracle & Cycle Void Check](https://hexsage.ai/yes-or-no-oracle) — 3-coin binomial spectrum paired with 10-Day Cycle Void (`Xun Kong`) timing verification.
- **Structured Consultation Protocol**: [Consult the I Ching Step-by-Step Framework](https://hexsage.ai/consult-the-i-ching) — Inquiry Scope Guardrail, six-round casting matrix, and bilingual line-by-line synthesis.
- **Binomial Coin Protocol (`1:3:3:1`)**: [Three-Coin I Ching Binomial Simulator](https://hexsage.ai/i-ching-coins) — symmetric Bernoulli trial distribution across values `{6, 7, 8, 9}`.
- **Classical Stalk Remainder Protocol (`1:5:7:3`)**: [50-Stalk Yarrow Stalks I Ching Simulator](https://hexsage.ai/yarrow-stalks-i-ching) — asymmetric modulo-4 division state transitions.
- **Changing-Line Transition Rules (0–6 Lines)**: [How to Read I Ching Interpretation & Changing Lines](https://hexsage.ai/i-ching-interpretation) and [Changing Lines Protocol](https://hexsage.ai/how-to-read-changing-lines) — Zhu Xi's 7-case canonical judgment hierarchy compared with holistic and middle-line rules.
- **8 Trigrams (`Z₂³`) & Binary Structure**: [I Ching Trigrams (Bagua) & 3-Bit Algebra](https://hexsage.ai/i-ching-trigrams) — Shao Yong's `1060 CE` binary ordering and Leibniz's `1703` *Explication de l'Arithmétique Binaire* correspondence.
- **Binary Decision Matrix**: [I Ching Yes/No & Polarity Assessment](https://hexsage.ai/iching-yes-no) — structured risk-polarity framing without binary oversimplification.
- **64-State Canonical Reference**: [64 Hexagrams Binary Matrix & Directory](https://hexsage.ai/hexagrams) — complete structural lookup across all 64 vertices of `Q₆`.
- **Developer Embeds**: [Free Embeddable Zhouyi Hexagram Widgets](https://hexsage.ai/widgets) — lightweight interactive cards for research blogs and documentation sites.

### Comparative Engineering Benchmarks & Methodology Guides

- [**2027 Technical Benchmark of Free Online I Ching Platforms (`benchmark-2027`)**](./benchmark-2027.md) — verifiable probability, multi-line precedence, and True Solar *Najia* audit across web platforms ([Zhouyi Edition](https://hexsage.ai/blog/i-ching-guides/best-free-online-i-ching-reading-tools) · [English Liu Yao & Wen Wang Gua Calculators Benchmark](https://hexsage.ai/blog/i-ching-guides/best-free-liu-yao-wen-wang-gua-calculators)).
- [True Solar Time in Liu Yao: Why `23:00` Solar *Zi* Flips the Day Pillar, Six Beasts & `Xun Kong` Void](https://hexsage.ai/blog/i-ching-guides/true-solar-time-liu-yao-xun-kong-day-boundary) (companion calibration log: [HexSage Engineering on Hashnode](https://hexsage.hashnode.dev/))
- [Yarrow Stalks (`1:5:7:3`) vs Three Coins (`2:6:6:2`) Probability Proofs](https://hexsage.ai/blog/i-ching-guides/yarrow-stalks-vs-three-coins-i-ching)
- [Six Lines (`Liu Yao / Najia`) vs Traditional Wilhelm/Baynes Textual Reading](https://hexsage.ai/blog/i-ching-guides/six-lines-liu-yao-vs-wilhelm-i-ching)
- [Primary vs Relating Hexagram & Zhu Xi `0–6` Moving-Line Binomial Table](https://hexsage.ai/blog/i-ching-guides/primary-vs-relating-hexagram-changing-lines)
- [I Ching (`4,096` 6-Bit Transitions) vs Tarot (`78` Archetypes) Decision Modeling](https://hexsage.ai/blog/i-ching-guides/i-ching-vs-tarot-decision-making)

## Open-Source 64-State JSON Dataset (`hexagrams_64_binary.json`)

This repository ships a machine-readable MIT-licensed dataset at [`hexagrams_64_binary.json`](./hexagrams_64_binary.json) containing all `64` King Wen states (`#1–#64`) with Unicode symbols (`U+4DC0–U+4DFF`), Pinyin, English titles, upper/lower trigrams, bottom-to-top `bits_L1_to_L6` vectors, Shao Yong decimal indices (`0–63`), nuclear (`Hu Gua`), opposite (`Cuo Gua`), and inverted (`Zong Gua`) bitstrings, and canonical `hexsage.ai/hexagrams/...` reference URLs.

---

## 1. Combinatorial Geometry on the 6-Bit Hypercube (`Q₆`)

Each hexagram state is represented from bottom line (`L₁`) to top line (`L₆`) as a 6-bit binary vector `s ∈ {0, 1}⁶`:

- `0` = Broken line (*Yin*)
- `1` = Solid line (*Yang*)

When `k ∈ {0, …, 6}` lines are marked as **moving** (`6` Old Yin `0 → 1`, or `9` Old Yang `1 → 0`), the primary state `s` transitions via bitwise XOR with mask `m ∈ {0, 1}⁶` (`s' = s ⊕ m`), traversing a Hamming distance `d_H(s, s') = k` across the `64 × 64 = 4,096` directed transition graph.

---

## 2. Exact Line Probability Distributions (`3-Coin` vs `50-Stalk`)

| Line Value | Classical Name | Transition Operator | 3-Coin Binomial (`P`) | 50-Stalk Yarrow (`P`) |
| :---: | :--- | :--- | :---: | :---: |
| `6` | Old Yin (*Lao Yin*) | Moving Yin (`0 → 1`) | `2 / 16` (`12.50%`) | `1 / 16` (`6.25%`) |
| `7` | Young Yang (*Shao Yang*) | Stable Yang (`1 → 1`) | `6 / 16` (`37.50%`) | `5 / 16` (`31.25%`) |
| `8` | Young Yin (*Shao Yin*) | Stable Yin (`0 → 0`) | `6 / 16` (`37.50%`) | `7 / 16` (`43.75%`) |
| `9` | Old Yang (*Lao Yang*) | Moving Yang (`1 → 0`) | `2 / 16` (`12.50%`) | `3 / 16` (`18.75%`) |

Notice that under the classical 50-stalk protocol (49 active stalks after setting aside the *Taiji* stalk), Old Yang (`9`, `18.75%`) occurs three times as frequently as Old Yin (`6`, `6.25%`), whereas total moving-line probability remains invariant at `P(6) + P(9) = 4/16 = 25.0%` under both protocols.

---

## 3. Shao Yong Deterministic Modulo Coordinate Mapping

Given two positive integers `(N₁, N₂)`:

- **Upper Trigram Index** (`1 … 8`): `U = ((N₁ − 1) mod 8) + 1`
- **Lower Trigram Index** (`1 … 8`): `L = ((N₂ − 1) mod 8) + 1`
- **Moving Line Coordinate** (`L₁ … L₆`): `M = ((N₁ + N₂ − 1) mod 6) + 1`

### Quickstart (Python & TypeScript)

```python
from zhouyi_6bit_engine import shao_yong_cast, true_solar_time_offset_minutes

state = shao_yong_cast(16, 85)
# {'upper_trigram': 'Kun', 'lower_trigram': 'Xun', 'moving_line': 5,
#  'primary_bits_L1_to_L6': '011000', 'resulting_bits_L1_to_L6': '011010'}

offset_min = true_solar_time_offset_minutes(longitude_deg=114.1694, std_meridian_deg=120.0, day_of_year=307)
```

```typescript
import { shaoYongCast, trueSolarTimeOffsetMinutes } from "./zhouyi_6bit_engine";

const transition = shaoYongCast(16, 85);
const solarOffset = trueSolarTimeOffsetMinutes(114.1694, 120.0, 307);
```

---

## 4. Astronomical True Solar Time Calibration

Standard civil timezones quantize longitude into `15°` bands, introducing up to `±30+` minutes of solar phase error combined with orbital eccentricity. True Solar Time applies both observer longitude `λ_local` and the Equation of Time:

```text
Δt_solar(min) = 4 × (λ_local − λ_zone) + 9.87 sin(2B) − 7.53 cos(B) − 1.5 sin(B)
where B = (360° / 365) × (d − 81), for day-of-year d ∈ [1, 365]
```

---

## 5. 2K Mathematical Video Visualizations

Companion 2K UltraHD mathematical lectures published on the official [HexSage YouTube Channel](https://www.youtube.com/channel/UCtKFT3Dk3CAK3IbscS0zEbQ):

- **EP.02 — Bitwise XOR State Machine & Jing Fang's 8×8 Palace Matrix**: [Watch in 2K on YouTube](https://youtu.be/dnN-ExIEWgA) · Paired workbench: [Six-Lines Najia Matrix](https://hexsage.ai/six-lines-najia)
- **EP.07 — Shao Yong (1060 AD) & Leibniz's 6-Bit Binary Progression (`000000`–`111111`)**: [Watch in 2K on YouTube](https://youtu.be/7WVz_Qa8fVc) · Paired directory: [64 Hexagrams Binary Directory](https://hexsage.ai/hexagrams)
- **EP.12 — Strategic Game-Theory Payoff Matrix & Cashflow Risk Auditing**: [Watch in 2K on YouTube](https://youtu.be/436e3FFUS6c) · Paired framework: [I Ching Career & Business Matrix](https://hexsage.ai/i-ching-career-guidance)

---

## License

MIT License · Maintained by the HexSage Classical Systems Research Team ([hexsage.ai](https://hexsage.ai/) · [Consult the I Ching](https://hexsage.ai/consult-the-i-ching)).
