# MilestoneTrust: selling a construction payment claim before the work is finished

[正體中文版（完整文件）](README.md)

MilestoneTrust is the midterm project for a university course on smart contracts and DApp development (Taiwan, autumn 2026). It runs on the Ethereum **Sepolia testnet** with a class token. It is not a product, has not been audited and has never handled real funds.

## The problem

Contractors are paid in stages but must buy materials and pay workers before each stage is approved. If a contractor can sell the right to a future payment, they get cash earlier, and the investor takes on the risk of delay or termination.

## How it works

1. The project owner locks the full contract price in the smart contract. Each payment stage (milestone) becomes one NFT held by the contractor.
2. While a milestone is active and its completion probability is at least 70%, the holder can sell the whole NFT at or below face value in the built-in market. Tokens and NFT change hands in one transaction.
3. When the independent supervisor approves the work, the contract pays whoever holds the NFT at that moment.

| Outcome | NFT holder receives | Owner receives |
|---|---|---|
| Completed on time | Full amount | 0 |
| Completed late, within the grace period | Full amount minus a penalty of 0.1% per day (contract cap 20%; at most 6% with the 60-day grace period used here) | The penalty |
| Terminated after the grace period | Full amount × share of work completed | The rest |

**Separation of roles.** When a project is created, the contract requires the supervisor to be a different address from the owner and the contractor. Every transfer, private ones included, is refused if the receiver is that project's supervisor or the account that sets completion probability. These checks compare addresses, so they cannot detect one person using two wallets.

## Who did what

Author: Morris Chang (solo project). The code was implemented with Claude Code, an AI coding tool, from the requirements in `SPEC.md`. The commits carry an AI co-author line.

## Run it

You need Node.js 22 or later. No wallet, key or test ETH is needed for the tests.

```bash
cd test
npm install      # use install, not ci: a macOS-only package inside ganache makes npm ci fail on Linux
npm test         # contract tests on a local chain, 77 checks (a µWS warning at the start is harmless)

npx playwright install chromium
npm run e2e      # front-end tests in a real browser with a simulated wallet
```

To look at the deployed contract, serve the front end and open it in a browser with MetaMask:

```bash
cd frontend
python3 -m http.server 8000
# http://localhost:8000/?env=live_2
```

The page needs a connected wallet and is in Traditional Chinese. A wallet that took no part in the demo sees the contract clock and the audit log, but no milestone cards.

## Evidence on Sepolia

The midterm demo on 3 November 2026 used [`0xB8338aA125976D994A59A8F7165079707C10Df02`](https://sepolia.etherscan.io/address/0xB8338aA125976D994A59A8F7165079707C10Df02). Its Etherscan page lists 17 transactions from that day, including a sale, a resale, time skips, an approval, a termination and at least one rejected call. The amounts differ from the rehearsal script in the Chinese README. The source code has not been verified on Etherscan.

## Known limits

- The supervisor is a single point of trust. If they disappear, funds stay locked. If they ignore a claim until the grace period ends, they can still terminate the milestone at 0%, and the holder gets nothing.
- The probability account can also be an owner or a supervisor, which would put too much control behind one key.
- Completion probability is set by hand.
- Each milestone has only one holder at a time.
- The owner may trade claims and has inside knowledge of the project.
- Payments are pushed to the holder. A holder contract that cannot move ERC-20 tokens would leave the payout stuck there, and a token that blocks a recipient would make approval fail.
- Some inputs are not bounded: an extreme deadline or time skip, or sending an NFT to the contract itself, can lock funds for good.
- `advanceTime` lets the demo administrator skip days so that a ten-minute talk can show delay and termination. A real version must remove it.

## Where to look

| Path | Content |
|---|---|
| `contracts/MilestoneTrust.sol` | Escrow, ERC-721, marketplace and state machine, implemented without OpenZeppelin or any other library |
| `frontend/index.html` | Single-page front end (ethers.js v6 and MetaMask) |
| `test/` | Contract tests and browser tests |
| `SPEC.md` | Full specification and change list (Chinese) |
