---
name: solana-memecoin-launch
description: Complete playbook for launching, operating and exiting a Solana memecoin on pump.fun. Covers wallet infrastructure (100+ wallets), volume bots (overnight/scheduled/market-maker), anti-pattern trading (randomized cycles), Telegram shill automation via Telethon, and smart exit strategies. Use when: creating a new pump.fun token, setting up multi-wallet volume operations, building sell/buy bots on Solana, automating Telegram marketing for crypto, or planning a gradual exit from a memecoin position.
---

# Solana Memecoin Launch — Full Playbook

## Overview

This skill covers the entire lifecycle of a pump.fun memecoin operation:
1. Token creation + wallet infrastructure
2. Volume bots (anti-pattern, scheduled, overnight)
3. Shill automation (Telegram)
4. Smart exit (gradual sell without crashing MC)

All scripts use `solana-py` + `solders` + pump.fun v2 protocol. See `references/` for deep technical details.

---

## Stack

| Layer | Tool |
|-------|------|
| Language | Python 3.12 |
| Solana SDK | solana-py + solders |
| RPC | Helius Mainnet (`https://mainnet.helius-rpc.com/?api-key=...`) |
| Token Program | Token-2022 |
| Protocol | pump.fun v2 (bonding curve) |
| Priority Fee | 500.000 microlamports |
| Compute Limit | 250.000 units/tx |
| Telegram | Telethon (MTProto) |

---

## 1. Wallet Infrastructure

### Structure
```
Main Wallet (receives all SOL)
└── 165 Sub-wallets (6 batches)
    ├── vorc_wallets.json       W1–W10    (10 wallets, 0.01 SOL each)
    ├── vorc_wallets_extra.json W11–W30   (20 wallets, 0.06 SOL each)
    ├── vorc_wallets_b.json     W31–W45   (15 wallets, 0.01 SOL each)
    ├── vorc_wallets_c.json     W46–W85   (40 wallets, 0.08 SOL each) ← main batch
    ├── vorc_wallets_new20.json W86–W105  (20 wallets)
    └── vorc_wallets_60new.json W106–W165 (60 wallets)
```

### Wallet JSON format
```json
[{"priv": "BASE58_PRIVATE_KEY"}, ...]
```

### Load wallets in Python
```python
from solders.keypair import Keypair
import json

wallets = []
files = [("vorc_wallets.json",1), ("vorc_wallets_extra.json",11), ...]
for fname, offset in files:
    with open(fname) as f:
        for i, w in enumerate(json.load(f)):
            wallets.append({"num": offset+i, "kp": Keypair.from_base58_string(w["priv"])})
```

### Check wallets with gas
```bash
python check_wallets_gas.py   # lists wallets with SOL >= 0.008
```

### Cost to fund wallets
- Min (just gas): 0.001 SOL × N wallets
- Operational: 0.01–0.08 SOL × N wallets
- 40 wallets × 0.08 SOL = 3.2 SOL (~$416 at $130/SOL)

---

## 2. pump.fun v2 — Core Constants

```python
PUMP_PROGRAM         = "6EF8rrecthR5Dkzon8Nwu78hRvfCKubJ14M5uBEwF6P"
PUMP_GLOBAL          = "4wTV1YmiEkRvAtNtsSGPtUrqRYQMe5SKy2uB4Jjaxnjf"
PUMP_EVENT_AUTHORITY = "Ce6TQqeHC9p8KetsN6JsjHK7UTZk7nasjjnr7XxXp9F1"
PUMP_FEE             = "CebN5WGQ4jvEPvsVU4EoHEpgzq1VV7AbicfhtW4xC9iM"
PUMP_FEE_PROGRAM     = "pfeeUxB6jkeY1Hxd7CsFCAjcbHA9rWtchMGdZ6VojVZ"
TOKEN_2022_PROGRAM   = "TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb"

SELL_DISCRIMINATOR = struct.pack("<Q", 12502976635542562355)
BUY_DISCRIMINATOR  = struct.pack("<Q", 16927863322537952870)
```

### PDAs needed per transaction
```python
def bc(mint):  return Pubkey.find_program_address([b"bonding-curve", bytes(mint)], PUMP_PROGRAM)[0]
def bc2(mint): return Pubkey.find_program_address([b"bonding-curve-v2", bytes(mint)], PUMP_PROGRAM)[0]
def cv(creator): return Pubkey.find_program_address([b"creator-vault", bytes(creator)], PUMP_PROGRAM)[0]
def gva():     return Pubkey.find_program_address([b"global_volume_accumulator"], PUMP_PROGRAM)[0]
def uva(user): return Pubkey.find_program_address([b"user_volume_accumulator", bytes(user)], PUMP_PROGRAM)[0]
def fc():      return Pubkey.find_program_address([b"fee_config", bytes(PUMP_PROGRAM)], PUMP_FEE_PROGRAM)[0]
```

See `references/pump-fun-v2.md` for full account list and bonding curve math.

---

## 3. Volume Bots

### 3.1 Anti-Pattern Cycles (overnight/continuous)

4 cycle types chosen randomly each iteration:

| Cycle | Description | Effect on chart |
|-------|-------------|----------------|
| `sell_buy` | Sells first → pause 8-15s → buys | Dip then recovery |
| `buy_sell` | Buys first → pause → sells | Green candle then correction |
| `micro_burst` | 6-10 rapid small trades | Organic activity spike |
| `big_sell_big_buy` | 1 large sell + 1 large buy | Dramatic volatility candle |

**Anti-pattern parameters (randomized every cycle):**
- Cycle pause: 3–7 minutes
- Sell %: 3–8% of wallet balance
- Wallets: shuffled every cycle
- Holders cache: refreshed every 10 cycles
- Slippage: 35–40%

```bash
python vorc_overnight.py     # runs until STOP_HOUR (configurable)
```

### 3.2 Scheduled Pumps

Sessions at fixed times with 4 rounds each (sells → buys → micro sells → final buys):

```python
SCHEDULE = [(21,50),(22,30),(23,40),(0,25),(1,50),(2,20),(3,40),(4,40),(5,50),(7,0)]
```

```bash
python vorc_scheduled_pumps.py   # waits for each slot, executes, repeats
```

### 3.3 Market Maker

Monitors MC and alternates between accumulate/distribute modes based on thresholds.

```bash
python vorc_market_maker.py
```

---

## 4. Telegram Shill

Uses Telethon with a saved session (no phone code needed after first login).

```python
API_ID   = 37849800
API_HASH = "b9843730b78532556dfbe5564e8666e6"
SESSION  = "brancabet_session"   # .session file — never delete this
```

### Target groups (pump/shill communities)
```python
GROUPS = [
    "Crypto_Moon_Shillers",   # 39K members
    "shillgrow",               # 633 members
    "cryptoprodsshills",
    "mememecoins",             # 4K members (private — need to join first)
    "PumpFunBrasilCommunity",
]
```

### Run shill
```bash
cd poly-trader
python vorc_shill_v3.py
```

**Timing:** 50–110s random delay between groups to avoid rate limiting.

---

## 5. Smart Exit

**Rule: NEVER sell all at once.** Bonding curve liquidity is fixed — dumping everything crashes MC to zero.

### Exit parameters
```python
MC_MINIMO_USD    = 1500   # stop selling if MC drops below this
PCT_VENDA_LOTE   = 0.12   # sell 12% of each wallet per round
PAUSA_ENTRE_LOTES = 90    # seconds between rounds
```

### Run exit
```bash
python vorc_exit_smart.py
```

### Expected recovery (363M tokens, ~45 SOL curve liquidity)
- Wallets with gas (46): ~5–8 SOL
- After refunding no-gas wallets (0.12 SOL cost → ~4–6 SOL extra)
- **Total realistic: 10–15 SOL** depending on MC stability

### Refund no-gas wallets
If ~119 wallets have no gas:
- Cost: ~0.12 SOL (~$15) → unlocks ~4–6 SOL in VORC
- Send SOL to main wallet, then: `python vorc_refill_and_buy.py`

---

## 6. Bonding Curve Math

```python
# Price = virtual_sol_reserves / virtual_token_reserves
price_sol = (vsr / LAMPORTS) / (vtr / 10**DECIMALS)

# Constant product: k = vtr × vsr
# After selling X tokens:
new_vtr = vtr + X
new_vsr = k / new_vtr
sol_received = (vsr - new_vsr) / LAMPORTS
```

**Key insight:** Total extractable SOL = ~total SOL in curve (not MC × your %). With 45 SOL in curve and 52% supply, you can extract ~22 SOL max (with 100% slippage). Realistically 10–15 SOL with gradual exit.

---

## 7. Useful Commands

```bash
python check_main.py              # main wallet SOL + token balance
python check_wallets_gas.py       # list wallets with enough SOL to operate
python vorc_pnl.py                # full portfolio P&L
python simula_venda.py            # simulate how much SOL selling X tokens returns
python check_wallets_vorc.py      # VORC balance per wallet
```

---

## 8. Narrative / Marketing

**Core narrative (political memecoin):**
> Moraes banned Elon → Elon launched $VORC → on-chain resistance

**Key metrics to highlight:** buys vs sells ratio (147 buys × 3 sells = credibility)

**X (Twitter):** API costs $100/month. Posts done manually. Templates focus on ratio + narrative + CA at end.

**KOL approach:** Offer token allocation in exchange for community/reach. Pitch: low MC = early entry, strong narrative, strong holder ratio.

---

## References

- `references/pump-fun-v2.md` — full account structure, discriminators, bonding curve formulas
- `references/wallet-management.md` — batch funding, gas management, distribution patterns
- `references/exit-strategies.md` — gradual exit math, slippage management, MC floor tactics
