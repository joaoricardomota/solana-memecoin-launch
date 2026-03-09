# pump.fun v2 — Technical Reference

## Bonding Curve Account Structure

```python
from construct import Flag, Int64ul, Struct

_STRUCT = Struct(
    "vtr" / Int64ul,      # virtual_token_reserves
    "vsr" / Int64ul,      # virtual_sol_reserves
    "rtr" / Int64ul,      # real_token_reserves
    "rsr" / Int64ul,      # real_sol_reserves
    "tts" / Int64ul,      # token_total_supply
    "complete" / Flag,    # bonding curve complete (migrated to Raydium)
)

# Creator pubkey is stored at offset 8 + struct_size
creator = Pubkey.from_bytes(data[8+_STRUCT.sizeof():8+_STRUCT.sizeof()+32])
```

## Full Account List for Buy/Sell Instructions

```python
def mk_accs(mint, bonding_curve, payer, creator):
    return [
        AccountMeta(pubkey=PUMP_GLOBAL,         is_signer=False, is_writable=False),
        AccountMeta(pubkey=PUMP_FEE,            is_signer=False, is_writable=True),
        AccountMeta(pubkey=mint,                is_signer=False, is_writable=False),
        AccountMeta(pubkey=bonding_curve,       is_signer=False, is_writable=True),
        AccountMeta(pubkey=ATA(bonding_curve, mint, Token2022), is_signer=False, is_writable=True),
        AccountMeta(pubkey=ATA(payer, mint, Token2022),         is_signer=False, is_writable=True),
        AccountMeta(pubkey=payer,               is_signer=True,  is_writable=True),
        AccountMeta(pubkey=SYSTEM_PROGRAM,      is_signer=False, is_writable=False),
        AccountMeta(pubkey=TOKEN_2022_PROGRAM,  is_signer=False, is_writable=False),
        AccountMeta(pubkey=creator_vault,       is_signer=False, is_writable=True),
        AccountMeta(pubkey=PUMP_EVENT_AUTHORITY,is_signer=False, is_writable=False),
        AccountMeta(pubkey=PUMP_PROGRAM,        is_signer=False, is_writable=False),
        AccountMeta(pubkey=global_vol_acc,      is_signer=False, is_writable=False),
        AccountMeta(pubkey=user_vol_acc,        is_signer=False, is_writable=True),
        AccountMeta(pubkey=fee_config,          is_signer=False, is_writable=False),
        AccountMeta(pubkey=PUMP_FEE_PROGRAM,    is_signer=False, is_writable=False),
        AccountMeta(pubkey=bonding_curve_v2,    is_signer=False, is_writable=False),
    ]
```

## Instruction Data Format

### SELL
```python
SELL_DISC = struct.pack("<Q", 12502976635542562355)

# sell_data = DISC + token_amount (u64) + min_sol_output (u64) + flags (2 bytes)
sell_data = SELL_DISC + struct.pack("<Q", raw_token_amount) + struct.pack("<Q", min_sol_lamports) + bytes([1,1])
```

### BUY
```python
BUY_DISC = struct.pack("<Q", 16927863322537952870)

# buy_data = DISC + token_amount (u64) + max_sol_input (u64) + flags (2 bytes)
buy_data = BUY_DISC + struct.pack("<Q", int(tokens * 10**DECIMALS)) + struct.pack("<Q", max_sol_lamports) + bytes([1,1])
```

## Slippage Calculation

```python
# For SELL:
expected_sol = (token_amount / 10**DECIMALS) * price_sol
min_sol = int(expected_sol * (1 - SLIPPAGE) * LAMPORTS_PER_SOL)

# For BUY:
max_sol = int(sol_amount * (1 + SLIPPAGE) * LAMPORTS_PER_SOL)
```

## Transaction Construction

```python
from solders.compute_budget import set_compute_unit_price, set_compute_unit_limit
from solders.message import Message
from solders.transaction import Transaction
from solana.rpc.types import TxOpts

bh = await client.get_latest_blockhash(commitment="confirmed")
tx = Transaction(
    [keypair],
    Message(
        [set_compute_unit_limit(250000), set_compute_unit_price(500000), instruction],
        keypair.pubkey()
    ),
    bh.value.blockhash
)
result = await client.send_transaction(tx, opts=TxOpts(skip_preflight=True))
```

## Bonding Curve Math

```python
# Constant product AMM: k = vtr * vsr

# Price at any point:
price = (vsr / LAMPORTS) / (vtr / 10**DECIMALS)

# SOL received from selling X tokens:
k = vtr * vsr
new_vtr = vtr + X_tokens_raw
new_vsr = k / new_vtr
sol_out = (vsr - new_vsr) / LAMPORTS

# Tokens received from buying Y SOL:
new_vsr = vsr + (Y_sol * LAMPORTS)
new_vtr = k / new_vsr
tokens_out = (vtr - new_vtr)
```

## Migration to Raydium

Token migrates when `complete = True` in bonding curve. Requires ~$69K MC (pump.fun threshold). After migration, use Raydium SDK — pump.fun instructions no longer work.

## Token Decimals

pump.fun tokens use **6 decimals**. Raw amounts = human_amount × 10^6.
