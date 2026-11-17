# SigmaOS-omarchy-cw

**Engine:** `crypto_wallet`  
**Category:** Utilities  
**Language:** `rust`

Crypto wallet for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-crypto-wallet

## API surface

- struct `Transaction`
- struct `Address`
- struct `Wallet`
- struct `OmarchyCw`
- enum `Chain`
- enum `TxKind`
- enum `CwError`
- fn `label()`
- fn `parse()`
- fn `valid_address()`
- fn `new()`
- fn `add_wallet()`
- fn `check_no_key_material()`
- fn `wallet()`
- fn `add_address()`
- fn `addresses_of()`
- fn `record_tx()`
- fn `confirm_tx()`
- fn `balance()`
- fn `wallet_balance()`
- fn `txs_of()`
- fn `render_wallet()`
- fn `status_line()`
- fn `save()`
- fn `load()`
- fn `default_path()`
