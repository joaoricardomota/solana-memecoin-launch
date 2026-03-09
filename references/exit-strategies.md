# Exit Strategies — Gradual Sell Playbook

## The Core Problem

Bonding curve liquidity is FIXED. If you hold 52% of supply, you cannot extract 52% of MC in SOL.

**Why:** Constant product formula means each token sold moves the price down. Selling large amounts hits exponential slippage.

**Example:**
- Curve: 45 SOL liquidity, 703M tokens
- You have: 363M tokens (52%)
- Realistic extraction: ~10–15 SOL (not ~23 SOL at face value)

## Gradual Exit Parameters

| Parameter | Conservative | Balanced | Aggressive |
|-----------|-------------|---------|-----------|
| % per round | 8% | 12% | 20% |
| Pause between rounds | 120s | 90s | 45s |
| MC floor | $2000 | $1500 | $1000 |
| Wallets per round | 8 | 12 | 20 |

## vorc_exit_smart.py — Key Config

```python
MC_MINIMO_USD     = 1500   # stop if MC drops below this
PCT_VENDA_LOTE    = 0.12   # 12% of each wallet's VORC per round
PAUSA_ENTRE_LOTES = 90     # seconds between rounds
PAUSA_ENTRE_WALLETS = 8    # seconds between wallets in same round
SLIPPAGE          = 0.35   # 35% slippage tolerance
```

## No-Gas Wallets

If wallets have VORC but no SOL for fees:
1. Cost to refund: ~0.001 SOL per wallet
2. 119 wallets × 0.001 = 0.119 SOL (~$15)
3. Expected recovery from those wallets: ~4–6 SOL
4. **ROI: 30–50x on the refund cost → always worth it**

```bash
# Send SOL to main wallet first, then:
python vorc_refill_and_buy.py   # or custom refill script
python vorc_exit_smart.py       # will pick up newly funded wallets
```

## Simulation Before Selling

```bash
python simula_venda.py   # shows SOL received per lote size
```

Output:
```
Vende | SOL recebe | USD recebe | Acum SOL | MC apos
  30M |  X.XXXX   |  $XX.XX   | X.XXXX   | $XXXX
...
```

## Reading Exit Progress

The exit script logs to stdout:
```
--- RODADA N | MC: $XXXX | HH:MM:SS ---
  WN: vendeu X.XM VORC | ~X.XXXX SOL | sig: XXXX...
  Rodada N: X.XM tokens vendidos
  Acumulado: X.XXXX SOL = $XXX.XX
  Aguardando 90s...
```

**Important:** MC shown in logs comes from local bonding curve cache. Check DexScreener for real MC.

## Converting SOL to BRL via Kryptera

1. Sell VORC → SOL (via exit script)
2. Go to kryptera.io → Saque PIX
3. Select SOL network, enter PIX key
4. Send SOL to their address
5. Receive BRL via PIX (~5 min, 5% fee)

## ATH vs Current MC

If MC is significantly below ATH, consider:
- Rerunning volume bot to pump before exit (if SOL available)
- Waiting for organic volume before selling
- Doing partial exit now, rest after potential pump
