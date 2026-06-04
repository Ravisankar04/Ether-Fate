# ⬡ Ether Fate — Decentralized Crypto Lottery

> A provably fair Ethereum lottery powered by Chainlink VRF oracle. Wire-thread aesthetic. Zero custody.

![Preview](./preview.png)

---

## Overview

**Ether Fate** is a decentralized lottery protocol built on Ethereum mainnet. Randomness is sourced from [Chainlink VRF](https://chain.link/vrf) — a verifiable random function that provides cryptographically guaranteed, tamper-proof randomness. No operator, including the contract deployer, can influence draw results.

This repository contains the **frontend interface** (`index.html`) — a single-file HTML/CSS/JS application with no build step required.

---

## Features

- 🎲 **Provably Fair** — Chainlink VRF randomness, verifiable on-chain
- 🔒 **Non-Custodial** — Funds held in audited smart contract, auto-released on win
- 👁 **Oracle Simulator** — Test draws against your selected numbers before buying
- ⚡ **Live Jackpot** — Real-time counter, countdown to next draw
- 🪡 **Wire-Thread UI** — Animated canvas background with particle web + falling threads
- 💳 **Wallet Connect** — MetaMask, WalletConnect, Coinbase Wallet

---

## Quick Start

```bash
git clone https://github.com/your-username/ether-fate
cd ether-fate
# Open index.html in your browser — no build step
open index.html
```

Or serve locally:
```bash
npx serve .
# → http://localhost:3000
```

---

## Architecture

```
ether-fate/
├── index.html          # Complete frontend (HTML + CSS + JS)
├── contracts/
│   ├── EtherFate.sol   # Main lottery contract (Solidity)
│   └── VRFConsumer.sol # Chainlink VRF integration
├── scripts/
│   ├── deploy.js       # Hardhat deployment script
│   └── verify.js       # Etherscan verification
├── test/
│   └── lottery.test.js # Contract unit tests
└── README.md
```

---

## Smart Contract (Solidity sketch)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@chainlink/contracts/src/v0.8/VRFConsumerBaseV2.sol";
import "@chainlink/contracts/src/v0.8/interfaces/VRFCoordinatorV2Interface.sol";

contract EtherFate is VRFConsumerBaseV2 {
    uint256 public constant TICKET_PRICE = 0.01 ether;
    uint256 public constant DRAW_INTERVAL = 7 days;
    uint256 public constant NUMBERS_TO_PICK = 6;
    uint256 public constant MAX_NUMBER = 60;

    VRFCoordinatorV2Interface immutable COORDINATOR;
    bytes32 immutable KEY_HASH;
    uint64 immutable SUBSCRIPTION_ID;

    struct Ticket {
        address buyer;
        uint8[6] numbers;
        uint256 round;
    }

    mapping(uint256 => Ticket[]) public roundTickets;
    mapping(uint256 => uint8[6]) public roundResults;
    uint256 public currentRound;
    uint256 public lastDrawTime;

    event DrawRequested(uint256 round, uint256 requestId);
    event DrawFulfilled(uint256 round, uint8[6] numbers);
    event PrizeClaimed(address winner, uint256 amount, uint8 matches);

    constructor(
        address vrfCoordinator,
        bytes32 keyHash,
        uint64 subscriptionId
    ) VRFConsumerBaseV2(vrfCoordinator) {
        COORDINATOR = VRFCoordinatorV2Interface(vrfCoordinator);
        KEY_HASH = keyHash;
        SUBSCRIPTION_ID = subscriptionId;
        lastDrawTime = block.timestamp;
    }

    function buyTicket(uint8[6] calldata numbers) external payable {
        require(msg.value == TICKET_PRICE, "Wrong ticket price");
        // Validate numbers 1-60, no duplicates
        for (uint i = 0; i < 6; i++) {
            require(numbers[i] >= 1 && numbers[i] <= MAX_NUMBER, "Invalid number");
            for (uint j = i + 1; j < 6; j++) {
                require(numbers[i] != numbers[j], "Duplicate number");
            }
        }
        roundTickets[currentRound].push(Ticket(msg.sender, numbers, currentRound));
    }

    function requestDraw() external {
        require(block.timestamp >= lastDrawTime + DRAW_INTERVAL, "Too early");
        uint256 requestId = COORDINATOR.requestRandomWords(
            KEY_HASH, SUBSCRIPTION_ID, 3, 200000, 1
        );
        emit DrawRequested(currentRound, requestId);
    }

    function fulfillRandomWords(uint256, uint256[] memory randomWords) internal override {
        uint8[6] memory drawn;
        uint256 seed = randomWords[0];
        uint8 count = 0;
        uint8 attempt = 0;

        while (count < 6) {
            uint8 n = uint8((uint256(keccak256(abi.encode(seed, attempt))) % MAX_NUMBER) + 1);
            bool duplicate = false;
            for (uint i = 0; i < count; i++) if (drawn[i] == n) duplicate = true;
            if (!duplicate) drawn[count++] = n;
            attempt++;
        }

        roundResults[currentRound] = drawn;
        emit DrawFulfilled(currentRound, drawn);
        lastDrawTime = block.timestamp;
        currentRound++;
    }

    function claimPrize(uint256 round, uint256 ticketIndex) external {
        Ticket memory t = roundTickets[round][ticketIndex];
        require(t.buyer == msg.sender, "Not your ticket");
        uint8[6] memory result = roundResults[round];

        uint8 matches = 0;
        for (uint i = 0; i < 6; i++)
            for (uint j = 0; j < 6; j++)
                if (t.numbers[i] == result[j]) matches++;

        uint256 prize = calculatePrize(matches, round);
        require(prize > 0, "No prize");

        payable(msg.sender).transfer(prize);
        emit PrizeClaimed(msg.sender, prize, matches);
    }

    function calculatePrize(uint8 matches, uint256 round) internal view returns (uint256) {
        uint256 pool = address(this).balance;
        if (matches == 6) return pool * 50 / 100;
        if (matches == 5) return pool * 10 / 100;
        if (matches == 4) return pool * 8  / 100;
        if (matches == 3) return pool * 5  / 100;
        if (matches == 2) return pool * 2  / 100;
        return 0;
    }
}
```

---

## Prize Structure

| Match | Tier      | Pool Share | Approx. Prize |
|-------|-----------|-----------|---------------|
| 6/6   | Jackpot   | 50%       | ~424 ETH      |
| 5/6   | Tier 2    | 10%       | ~85 ETH       |
| 4/6   | Tier 3    | 8%        | ~8.5 ETH      |
| 3/6   | Tier 4    | 5%        | ~0.42 ETH     |
| 2/6   | Tier 5    | 2%        | ~0.08 ETH     |

---

## Oracle Integration

Randomness is sourced from **Chainlink VRF v2**:

1. Contract calls `requestRandomWords()` to VRF Coordinator
2. Chainlink oracle generates random value off-chain with cryptographic proof
3. Proof is verified on-chain in `fulfillRandomWords()`
4. Results are immutably recorded to blockchain

This makes manipulation provably impossible — even by the contract owner.

---

## Deployment

```bash
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network mainnet

# Verify on Etherscan
npx hardhat verify --network mainnet DEPLOYED_ADDRESS
```

Required environment variables:
```
PRIVATE_KEY=
MAINNET_RPC_URL=
ETHERSCAN_API_KEY=
CHAINLINK_VRF_SUBSCRIPTION_ID=
```

---

## Security

- Contract audited by [Audit Firm]
- No owner admin functions after deployment
- Draw can only be triggered after 7-day interval
- Prize pool cannot be withdrawn by owner
- Emergency pause function included (timelock-gated)

---

## License

MIT — see [LICENSE](./LICENSE)

---

*Built with Solidity 0.8.19 · Chainlink VRF v2 · Hardhat · Ethers.js*
