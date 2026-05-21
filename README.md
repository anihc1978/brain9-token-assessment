# ERC-20 Dividend Token — Solidity Smart Contract

A Solidity smart contract implementing an ETH-backed ERC-20 token with proportional dividend distribution. Built as a technical assessment — **all 11 tests pass**.

![Test Results](./test-result.png)

---

## Overview

This contract works similarly to Wrapped ETH (WETH): users deposit ETH to mint tokens, and can burn their tokens to retrieve the equivalent ETH. On top of the standard ERC-20 behaviour, the contract supports dividend payments distributed proportionally to all current token holders.

**Key challenge:** Efficiently tracking all non-zero token holders to minimise gas cost during dividend distribution.

---

## Features

- ✅ **ERC-20 standard** — `transfer`, `approve`, `transferFrom`, `allowance`
- ✅ **ETH-backed minting** — deposit ETH to receive tokens 1:1
- ✅ **Token burning** — redeem tokens for original ETH deposit
- ✅ **Proportional dividends** — distribute ETH to all holders based on their share of total supply
- ✅ **Dividend persistence** — accrued dividends remain claimable even after a holder transfers or burns their tokens
- ✅ **O(1) holder removal** — swap-and-pop array pattern avoids expensive O(n) shifts

---

## Technical Design

### Efficient Holder Tracking

The core challenge was tracking all addresses with non-zero balances in a gas-efficient way.

**Solution: Array + 1-based index mapping**

```solidity
address[] private _holders;
mapping(address => uint256) private _holderIndex; // 1-based index, 0 = not a holder
```

Using a **1-based index** means `_holderIndex[addr] == 0` can serve as a "not a holder" sentinel — no extra boolean mapping needed.

**O(1) removal via swap-and-pop:**

```solidity
function _removeHolder(address addr) private {
    uint256 idx = _holderIndex[addr];
    if (idx == 0) return;

    uint256 last = _holders.length;
    if (idx != last) {
        address tail = _holders[last - 1];
        _holders[idx - 1] = tail;
        _holderIndex[tail] = idx;
    }
    _holders.pop();
    _holderIndex[addr] = 0;
}
```

Rather than shifting all elements (O(n) gas), we move the last element into the vacated slot and pop — O(1) regardless of array size.

### Holder Synchronisation

A single `_syncHolder()` function is called after every balance-changing operation:

```solidity
function _syncHolder(address addr) private {
    if (balanceOf[addr] > 0) {
        _addHolder(addr);
    } else {
        _removeHolder(addr);
    }
}
```

This keeps the holder list consistent across `transfer`, `transferFrom`, `mint`, and `burn`.

### Dividend Mechanics

```solidity
function recordDividend() external payable override {
    require(msg.value > 0, "must send ETH");
    uint256 supply = totalSupply;
    for (uint256 i = 0; i < _holders.length; i++) {
        address holder = _holders[i];
        uint256 share = msg.value.mul(balanceOf[holder]).div(supply);
        _withdrawableDividend[holder] = _withdrawableDividend[holder].add(share);
    }
}
```

Dividends are **snapshotted at the time of `recordDividend()`** — future balance changes don't affect already-credited amounts. Holders can withdraw at any time, even after transferring or burning all their tokens.

---

## Test Coverage — 11/11 Passing

| Test | Description |
|------|-------------|
| `has default values` | Verifies name, symbol, decimals, totalSupply |
| `can be minted` | ETH → tokens, balanceOf and totalSupply update |
| `can be burnt` | Tokens → ETH, correct amount transferred to destination |
| `can be transferred directly` | `transfer()` with balance enforcement |
| `can be transferred indirectly` | `approve` / `allowance` / `transferFrom` flow |
| `disallows empty dividend` | `recordDividend()` reverts with 0 ETH |
| `keeps track of holders when minting and burning` | Holder list maintained correctly |
| `keeps track of holders when transferring` | Zero-balance addresses removed from list |
| `compounds the payouts` | Multiple dividend rounds accumulate correctly |
| `allows for withdrawals in-between payouts` | `withdrawDividend()` resets balance to 0 |
| `allows for withdrawals even after holder relinquishes tokens` | Accrued dividends persist post-burn |

---

## Getting Started

**Requirements:** Node.js v20+ 

```bash
# Install dependencies
npm install

# Run tests
npm run test

# Compile contracts
npm run compile
```

---

## Project Structure

```
├── contracts/
│   ├── Token.sol          # Main contract (ERC-20 + Dividends)
│   ├── IERC20.sol         # ERC-20 interface
│   ├── IMintableToken.sol # Mint/burn interface
│   ├── IDividends.sol     # Dividend interface
│   └── SafeMath.sol       # Overflow-safe arithmetic (Solidity 0.7.0)
├── test/
│   └── token.test.js      # Full test suite (11 tests)
├── scripts/
│   └── deploy.js
└── hardhat.config.cjs
```

---

## Skills Demonstrated

- Solidity smart contract development
- ERC-20 token standard implementation
- Gas optimisation (O(1) data structure design)
- Hardhat testing framework
- ETH-native token mechanics (mint/burn/dividends)
- SafeMath for Solidity 0.7.0

---

## Author

**Eduardo San Martin Wu** — AI & Blockchain Engineer
- LinkedIn: linkedin.com/in/eduardosmw *(update with your actual URL)*
- GitHub: github.com/anihc1978
