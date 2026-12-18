# Aave V3 Flash Loan
Foundry-based fork test demonstrating an Aave V3 flash loan — borrowing and repaying USDC atomically against live mainnet state.
## What this does
- Forks Ethereum mainnet using Foundry's cheatcodes
- Deploys a `FlashLoanReceiver` contract wired to Aave V3's Pool
- Borrows 1,000,000 USDC via `flashLoanSimple`
- Repays the loan + premium within the same transaction (Aave's atomicity requirement)
- Verifies the premium was charged correctly and the loan settled
## Tech stack

Solidity 0.8, Foundry (Forge, mainnet fork tests), OpenZeppelin Contracts, Aave V3, GitHub Actions CI

## Architecture

```text
FlashLoanTest (mainnet fork) ──▶ FlashLoanReceiver.executeFlashLoan ──▶ Aave V3 Pool.flashLoanSimple
                                                                              │ sends 1,000,000 USDC
                                                                              ▼
              Pool pulls back loan + premium ◀── approve ◀── FlashLoanReceiver.executeOperation
```

Everything happens in one transaction: if the receiver cannot repay the loan plus the premium, the whole call reverts.

## Setup
1. Clone the repo
2. Install [Foundry](https://book.getfoundry.sh/getting-started/installation)
3. Create a `.env` file:
```
   MAINNET_RPC_URL=https://your-rpc-provider-url
   PRIVATE_KEY=0xyour_test_wallet_private_key
```
## Usage
### Test
```shell
forge test --match-contract FlashLoanTest -vv
```
### Build
```shell
forge build
```
### Format
```shell
forge fmt
```
## Structure
- `src/FlashLoanReceiver.sol` — receives the flash loan, handles repayment logic
- `test/FlashLoanTest.t.sol` — fork test that borrows and repays USDC
- `foundry.toml` — Foundry config
## Notes
Built alongside Aave's own contracts:
- https://github.com/aave/aave-v3-core
