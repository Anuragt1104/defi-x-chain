# FlashShield

**Building the Decentralized NASDAQ on Solana**

FlashShield is an MEV-protected atomic arbitrage engine that enables safe, profitable cross-DEX trading on Solana. By implementing sandwich-resistant AMM logic and intelligent priority fee management, FlashShield protects traders from MEV attacks while capturing arbitrage opportunities across Jupiter, Raydium, and Orca.

---

## The Problem

Decentralized exchanges on Solana face three critical challenges:

**MEV Exploitation**: Bots scan the mempool for profitable transactions and front-run them, stealing value from regular users. Sandwich attacks can drain 1-3% of trade value on every swap.

**Priority Fee Uncertainty**: Without proper fee optimization, transactions either fail to land during network congestion or overpay for priority, eating into profits.

**Cross-DEX Complexity**: Executing atomic arbitrage across multiple DEXs requires careful transaction construction, precise slippage protection, and timing to avoid value leakage.

These problems cost Solana traders millions of dollars annually and create an uneven playing field where only sophisticated MEV bots profit.

---

## Our Solution

FlashShield introduces three key innovations:

### 1. Sandwich-Resistant AMM (sr-AMM)

We implement slot window-based price protection that makes sandwich attacks unprofitable. By tracking 4-slot windows and enforcing price invariants, we ensure no transactions can be filled at better prices than the window start. This removes the economic incentive for frontrunning.

```
Traditional AMM:  [Attacker Buy] → [Your Trade] → [Attacker Sell] = You lose value
sr-AMM:           [Your Trade protected by slot window] = Fair execution
```

### 2. Atomic Cross-DEX Arbitrage

All arbitrage operations execute atomically within a single transaction. Either the entire trade sequence succeeds and profits are realized, or nothing happens and no value is lost. This eliminates partial execution risk and ensures capital efficiency.

### 3. Intelligent Priority Fee Optimization

FlashShield dynamically calculates optimal priority fees based on:
- Recent prioritization fees for relevant accounts
- Current network congestion levels  
- Transaction urgency (configurable)
- Accurate compute unit estimation through simulation

This ensures transactions land quickly without overpaying, maximizing net profitability.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        FlashShield System                        │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────────┐          ┌──────────────────────┐
│   Frontend Dashboard │          │   Solana Program     │
│                      │          │   (On-chain)         │
│  - Opportunity Scan  │◄────────►│                      │
│  - Live Execution    │   RPC    │  - sr-AMM Logic      │
│  - Stats Display     │          │  - Atomic Swaps      │
│  - Wallet Connect    │          │  - State Management  │
└──────────┬───────────┘          └──────────┬───────────┘
           │                                  │
           │                                  │
           ▼                                  ▼
┌─────────────────────┐          ┌──────────────────────┐
│   DEX Integrations  │          │  Priority Fee        │
│                     │          │  Manager             │
│  - Jupiter API      │          │                      │
│  - Raydium Pools    │          │  - Fee Calculation   │
│  - Orca Pools       │          │  - CU Estimation     │
└─────────────────────┘          │  - Network Monitor   │
                                 └──────────────────────┘
```

### System Flow

```mermaid
graph TB
    A[User Connects Wallet] --> B[Scan DEX Prices]
    B --> C{Arbitrage Opportunity?}
    C -->|Yes| D[Calculate Optimal Priority Fee]
    C -->|No| B
    D --> E[Build Atomic Transaction]
    E --> F[Apply sr-AMM Protection]
    F --> G[Execute on Solana]
    G --> H{Success?}
    H -->|Yes| I[Profit Realized]
    H -->|No| J[Rollback - No Loss]
    I --> B
    J --> B
```

---

## Key Features

### MEV Protection
sr-AMM logic enforces slot window-based price invariants, making sandwich attacks economically unviable. Your trades execute at fair prices, protected from frontrunning bots.

### Atomic Execution  
All arbitrage steps execute in a single transaction. If any step fails, the entire transaction reverts with no loss of funds. This eliminates partial execution risk.

### Cross-DEX Intelligence
Scans Jupiter, Raydium, and Orca simultaneously to identify price discrepancies. Automatically routes trades through the most profitable path.

### Priority Fee Optimization
Dynamically calculates optimal fees based on network conditions, recent transaction data, and urgency settings. Maximizes landing probability while minimizing costs.

### Real-Time Monitoring
Live dashboard displays current opportunities, network congestion, execution statistics, and profitability metrics with instant updates.

### Configurable Parameters
Adjust profit thresholds, slippage tolerance, and fee strategies to match your risk profile and trading style.

---

## Tech Stack

**Solana Program (Smart Contract)**
- Anchor Framework 0.30.1
- Rust with cargo-build-sbf
- SPL Token Program integration
- Custom sr-AMM implementation

**Frontend Application**  
- Next.js 16 with React 19
- TypeScript for type safety
- Solana Web3.js & Anchor client
- Wallet Adapter (Phantom, Solflare, etc.)
- TailwindCSS for styling
- Framer Motion for animations

**Infrastructure**
- Staking Facilities Devnet RPC
- Priority fee calculation via getRecentPrioritizationFees
- Transaction simulation for accurate compute units
- Real-time network performance monitoring

---

## Quick Start

### Prerequisites

Ensure you have these installed:
- **Rust** 1.70 or higher
- **Solana CLI** 1.18 or higher  
- **Anchor** 0.30.1
- **Node.js** 18 or higher
- **npm** or **yarn**

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd defi-x-chain

# Install Solana program dependencies
cd program
cargo build-sbf

# Install frontend dependencies
cd ../frontend
npm install
```

### Local Development

```bash
# Terminal 1: Start local Solana validator
solana-test-validator

# Terminal 2: Build and deploy program
anchor build
anchor deploy

# Terminal 3: Start frontend
cd frontend
npm run dev
```

Open http://localhost:3000 to see the dashboard.

### Configuration

Create a `.env.local` file in the frontend directory:

```bash
NEXT_PUBLIC_RPC_ENDPOINT=https://buildstation.stakingfacilities.com/your-api-key
```

Register for a free RPC key at: https://buildstation.stakingfacilities.com/claim_key

---

## Documentation

For detailed information, see:

- **[SETUP.md](./SETUP.md)** - Complete installation and configuration guide
- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - System design and technical details
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** - Devnet and production deployment steps
- **[CODE_GUIDE.md](./CODE_GUIDE.md)** - Codebase walkthrough and explanations
- **[HACKATHON.md](./HACKATHON.md)** - Hackathon submission details

---

## Project Structure

```
defi-x-chain/
├── program/                 # Solana program (Rust)
│   ├── src/
│   │   └── lib.rs          # Main program logic
│   └── Cargo.toml          # Rust dependencies
├── frontend/               # Next.js dashboard
│   ├── app/                # Next.js app directory
│   │   ├── page.tsx       # Main dashboard
│   │   ├── layout.tsx     # Root layout
│   │   └── globals.css    # Global styles
│   ├── components/         # React components
│   │   └── WalletContextProvider.tsx
│   ├── lib/                # Core logic
│   │   ├── arbitrage.ts   # Arbitrage engine
│   │   └── priorityFees.ts # Fee optimization
│   └── package.json        # Node dependencies
├── Anchor.toml             # Anchor configuration
└── README.md               # This file
```

---

## How It Works

### Step 1: Opportunity Detection

The arbitrage engine continuously scans prices across Jupiter, Raydium, and Orca for the same token pairs. When a price discrepancy is detected that exceeds the minimum profit threshold (accounting for fees and slippage), an opportunity is identified.

### Step 2: Fee Optimization

Before execution, the priority fee manager:
1. Queries recent prioritization fees for the accounts involved
2. Simulates the transaction to estimate compute units accurately
3. Calculates optimal fee based on network congestion and urgency
4. Adds compute budget instructions to the transaction

### Step 3: sr-AMM Protection

The on-chain program applies slot window protection:
1. Determines the current 4-slot window
2. Ensures swap execution respects window-start prices
3. Blocks any attempt to front-run within the window
4. Executes the trade at the protected fair price

### Step 4: Atomic Execution

The transaction contains instructions for:
1. Setting compute unit limit and priority fee
2. Transferring tokens to DEX 1
3. Executing swap on DEX 1 with sr-AMM protection
4. Transferring intermediate tokens to DEX 2
5. Executing swap on DEX 2
6. Returning final tokens to user

If any instruction fails, the entire transaction reverts.

### Step 5: Profit Realization

On success, the user receives more tokens than they started with. The engine updates statistics tracking total arbitrages executed, volume traded, and cumulative profit.

---

## Real-World Impact

**For Individual Traders**: FlashShield democratizes arbitrage opportunities previously only accessible to MEV bots with sophisticated infrastructure. Anyone can execute profitable trades with MEV protection.

**For DeFi Ecosystem**: By making arbitrage accessible and protected, FlashShield improves price efficiency across DEXs, reduces spreads, and increases market liquidity on Solana.

**For Validators**: Proper priority fee management reduces network spam from failed transactions, while successful arbitrage trades contribute to block rewards and network security.

---

## Built for Cypherpunk Hackathon

FlashShield addresses the "DeFi X Chain" track by:

**Excelling in DeFi Trading**: Implements sophisticated arbitrage logic with MEV protection and cross-DEX execution that advances the state of decentralized trading on Solana.

**Real-World Impact**: Provides immediate value to traders while improving overall market efficiency and fairness in the Solana DeFi ecosystem.

**Infrastructure Integration**: Works at the protocol level with priority fees, network congestion monitoring, and validator infrastructure through Staking Facilities RPC.

---

## Future Roadmap

**Phase 1** (Current): Core arbitrage engine with sr-AMM protection and priority fee optimization

**Phase 2**: Integration with additional DEXs (Meteora, Lifinity, Phoenix), flash loan support for capital-free arbitrage

**Phase 3**: Advanced MEV protection strategies, automatic position sizing based on available liquidity

**Phase 4**: DAO governance for parameter tuning, profit-sharing mechanisms, MEV redistribution to traders

---

## Acknowledgments

Built with infrastructure support from **Staking Facilities**, leveraging their high-performance Devnet RPC for reliable Solana connectivity.

Powered by the Solana blockchain, Anchor framework, and the vibrant DeFi ecosystem including Jupiter, Raydium, and Orca.

---

## License

MIT License - see LICENSE file for details

---

## Contact & Links

For questions about FlashShield or the Cypherpunk Hackathon submission, please refer to the project repository and documentation.

**Staking Facilities RPC**: https://buildstation.stakingfacilities.com/claim_key

---

Built with passion for decentralized finance and fair markets on Solana.

