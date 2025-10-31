# FlashShield Architecture

This document provides a comprehensive overview of FlashShield's system architecture, component design, and execution flows.

---

## Table of Contents

- [System Overview](#system-overview)
- [Component Architecture](#component-architecture)
- [Data Flow Diagrams](#data-flow-diagrams)
- [sr-AMM Protection Mechanism](#sr-amm-protection-mechanism)
- [Integration Points](#integration-points)

---

## System Overview

FlashShield is built as a hybrid on-chain/off-chain system where:

- **On-chain logic** (Solana program) handles atomic execution, sr-AMM protection, and state management
- **Off-chain logic** (frontend) handles price scanning, opportunity detection, and transaction construction

This design maximizes security for fund handling while maintaining flexibility for market monitoring and strategy implementation.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         FlashShield Architecture                     │
└─────────────────────────────────────────────────────────────────────┘

                               User
                                │
                                │ (connects wallet)
                                ▼
                    ┌───────────────────────┐
                    │   Frontend Dashboard  │
                    │   (Next.js + React)   │
                    └───────────┬───────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
         ┌──────────┐    ┌──────────┐   ┌──────────┐
         │ Jupiter  │    │ Raydium  │   │  Orca    │
         │   API    │    │  Pools   │   │  Pools   │
         └──────────┘    └──────────┘   └──────────┘
                                │
                                │ (price data)
                                ▼
                    ┌───────────────────────┐
                    │  Arbitrage Engine     │
                    │  (lib/arbitrage.ts)   │
                    └───────────┬───────────┘
                                │
                                │ (build transaction)
                                ▼
                    ┌───────────────────────┐
                    │  Priority Fee Manager │
                    │  (lib/priorityFees.ts)│
                    └───────────┬───────────┘
                                │
                                │ (optimize fees)
                                ▼
                    ┌───────────────────────┐
                    │   Solana Network      │
                    │   (via RPC)           │
                    └───────────┬───────────┘
                                │
                                │ (execute)
                                ▼
                    ┌───────────────────────┐
                    │   FlashShield Program │
                    │   (On-chain Rust)     │
                    │                       │
                    │  - sr-AMM Logic       │
                    │  - Atomic Swaps       │
                    │  - State Updates      │
                    └───────────────────────┘
```

---

## Component Architecture

### 1. Solana Program (On-Chain)

**Location**: `program/src/lib.rs`

The on-chain program is written in Rust using the Anchor framework. It manages all value transfers and enforces protection mechanisms.

```
┌─────────────────────────────────────┐
│      FlashShield Program            │
├─────────────────────────────────────┤
│                                     │
│  Instructions:                      │
│  ┌────────────────────────────┐    │
│  │ initialize()               │    │
│  │  - Set up engine state     │    │
│  │  - Configure parameters    │    │
│  └────────────────────────────┘    │
│                                     │
│  ┌────────────────────────────┐    │
│  │ execute_arbitrage()        │    │
│  │  - Verify engine active    │    │
│  │  - Apply sr-AMM protection │    │
│  │  - Execute atomic swaps    │    │
│  │  - Update statistics       │    │
│  └────────────────────────────┘    │
│                                     │
│  ┌────────────────────────────┐    │
│  │ update_params()            │    │
│  │  - Adjust thresholds       │    │
│  │  - Modify fee settings     │    │
│  └────────────────────────────┘    │
│                                     │
│  ┌────────────────────────────┐    │
│  │ pause()                    │    │
│  │  - Emergency stop          │    │
│  └────────────────────────────┘    │
│                                     │
│  State:                             │
│  ┌────────────────────────────┐    │
│  │ ArbitrageEngine            │    │
│  │  - authority               │    │
│  │  - fee_basis_points        │    │
│  │  - min_profit_threshold    │    │
│  │  - max_slippage            │    │
│  │  - is_active               │    │
│  │  - total_arbitrages        │    │
│  │  - total_volume            │    │
│  │  - total_profit            │    │
│  └────────────────────────────┘    │
│                                     │
└─────────────────────────────────────┘
```

**Key Responsibilities**:
- Enforce sr-AMM slot window protection
- Execute atomic token transfers across DEXs
- Maintain arbitrage statistics
- Provide emergency controls

### 2. Frontend Dashboard (Off-Chain)

**Location**: `frontend/`

The frontend is a Next.js application that provides the user interface and orchestrates off-chain operations.

```
┌─────────────────────────────────────────────┐
│         Frontend Application                │
├─────────────────────────────────────────────┤
│                                             │
│  User Interface (app/page.tsx)              │
│  ┌─────────────────────────────────────┐   │
│  │  - Wallet connection button         │   │
│  │  - Live opportunity table           │   │
│  │  - Execution controls               │   │
│  │  - Statistics dashboard             │   │
│  │  - Network status indicators        │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Core Logic Libraries                       │
│  ┌─────────────────────────────────────┐   │
│  │  ArbitrageEngine                    │   │
│  │  (lib/arbitrage.ts)                 │   │
│  │                                     │   │
│  │  - scanOpportunities()              │   │
│  │  - executeArbitrage()               │   │
│  │  - buildArbitrageTransaction()      │   │
│  │  - findProfitablePaths()            │   │
│  │  - Price fetching from DEXs         │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  PriorityFeeManager                 │   │
│  │  (lib/priorityFees.ts)              │   │
│  │                                     │   │
│  │  - getOptimalPriorityFee()          │   │
│  │  - simulateTransaction()            │   │
│  │  - optimizeTransaction()            │   │
│  │  - getNetworkCongestion()           │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  Wallet Integration                         │
│  ┌─────────────────────────────────────┐   │
│  │  WalletContextProvider              │   │
│  │  (components/)                      │   │
│  │                                     │   │
│  │  - Phantom, Solflare, etc.          │   │
│  │  - Auto-connect functionality       │   │
│  │  - Transaction signing              │   │
│  └─────────────────────────────────────┘   │
│                                             │
└─────────────────────────────────────────────┘
```

**Key Responsibilities**:
- Monitor prices across multiple DEXs
- Identify arbitrage opportunities
- Calculate optimal priority fees
- Construct and optimize transactions
- Provide real-time UI updates

### 3. DEX Integrations

FlashShield integrates with three major Solana DEXs:

```
┌────────────┐     ┌────────────┐     ┌────────────┐
│  Jupiter   │     │  Raydium   │     │    Orca    │
│            │     │            │     │            │
│ Aggregator │     │    AMM     │     │    AMM     │
│            │     │            │     │            │
│  REST API  │     │  On-chain  │     │  On-chain  │
│            │     │   Pools    │     │   Pools    │
└──────┬─────┘     └──────┬─────┘     └──────┬─────┘
       │                  │                  │
       │                  │                  │
       └──────────────────┼──────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │  Price Aggregation    │
              │                       │
              │  - Fetch quotes       │
              │  - Compare rates      │
              │  - Find best path     │
              └───────────────────────┘
```

**Integration Strategy**:
- **Jupiter**: Query via REST API for aggregated pricing
- **Raydium**: Direct program interaction for pool reserves
- **Orca**: Direct program interaction for pool reserves

### 4. Priority Fee System

The priority fee manager implements a sophisticated fee calculation strategy:

```
┌──────────────────────────────────────────┐
│      Priority Fee Manager Flow           │
└──────────────────────────────────────────┘

Step 1: Gather Data
├─ getRecentPrioritizationFees()
│  └─ Filter by writable accounts
│
Step 2: Analyze Network
├─ getRecentPerformanceSamples()
│  └─ Calculate transaction rate
│  └─ Determine congestion level
│
Step 3: Simulate Transaction
├─ simulateTransaction()
│  └─ Get actual compute units used
│  └─ Add 10% safety buffer
│
Step 4: Calculate Optimal Fee
├─ Sort recent fees (top 100)
├─ Calculate average
├─ Apply urgency multiplier
│  └─ low: 0.8x
│  └─ medium: 1.0x
│  └─ high: 1.5x
│  └─ veryHigh: 2.0x
│
Step 5: Build Instructions
├─ setComputeUnitLimit(computed_units)
└─ setComputeUnitPrice(optimal_fee)
```

---

## Data Flow Diagrams

### Opportunity Scanning Flow

```mermaid
flowchart TD
    Start([Start Scanning]) --> Init[Initialize Connection]
    Init --> DefPairs[Define Token Pairs]
    DefPairs --> FetchJ[Fetch Jupiter Price]
    DefPairs --> FetchR[Fetch Raydium Price]
    DefPairs --> FetchO[Fetch Orca Price]
    
    FetchJ --> Compare[Compare All Prices]
    FetchR --> Compare
    FetchO --> Compare
    
    Compare --> CheckProfit{Profit > Threshold?}
    CheckProfit -->|No| Wait[Wait 1 second]
    CheckProfit -->|Yes| CreateOpp[Create Opportunity Object]
    
    CreateOpp --> AddToList[Add to Opportunities List]
    AddToList --> MorePairs{More Pairs?}
    MorePairs -->|Yes| DefPairs
    MorePairs -->|No| SortList[Sort by Profitability]
    
    SortList --> Display[Display to User]
    Display --> Wait
    Wait --> DefPairs
```

**ASCII Version**:

```
┌───────────────────────────────────────────────────────────┐
│             Opportunity Scanning Flow                     │
└───────────────────────────────────────────────────────────┘

    START
      │
      ▼
  Initialize Connection
      │
      ▼
  Define Token Pairs (SOL/USDC, etc.)
      │
      ├─────────────┬─────────────┐
      ▼             ▼             ▼
  Jupiter API   Raydium Pool   Orca Pool
  Get Price     Get Price      Get Price
      │             │             │
      └─────────────┴─────────────┘
                    │
                    ▼
         Compare All Three Prices
                    │
                    ▼
          Calculate Profit Margin
                    │
                    ▼
        ┌───────────────────────┐
        │ Profit > Threshold?   │
        └───────────┬───────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
       NO                      YES
        │                       │
        ▼                       ▼
    Continue              Create Opportunity
    Scanning              Add to List
        │                       │
        └───────────┬───────────┘
                    │
                    ▼
            Sort by Profitability
                    │
                    ▼
            Display to User
                    │
                    ▼
            Loop (every 1s)
```

### Arbitrage Execution Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant PriorityFeeManager
    participant SolanaRPC
    participant FlashShieldProgram
    participant DEX1
    participant DEX2

    User->>Frontend: Click "Execute" on Opportunity
    Frontend->>Frontend: Build Arbitrage Transaction
    Frontend->>PriorityFeeManager: Calculate Optimal Fee
    
    PriorityFeeManager->>SolanaRPC: getRecentPrioritizationFees()
    SolanaRPC-->>PriorityFeeManager: Recent Fee Data
    
    PriorityFeeManager->>SolanaRPC: getRecentPerformanceSamples()
    SolanaRPC-->>PriorityFeeManager: Network Congestion Data
    
    PriorityFeeManager->>SolanaRPC: simulateTransaction()
    SolanaRPC-->>PriorityFeeManager: Compute Units Estimate
    
    PriorityFeeManager-->>Frontend: Optimized Transaction
    
    Frontend->>User: Request Signature
    User-->>Frontend: Signed Transaction
    
    Frontend->>SolanaRPC: sendTransaction()
    SolanaRPC->>FlashShieldProgram: Execute Arbitrage Instruction
    
    FlashShieldProgram->>FlashShieldProgram: Verify Engine Active
    FlashShieldProgram->>FlashShieldProgram: Check Slot Window (sr-AMM)
    FlashShieldProgram->>FlashShieldProgram: Simulate Profit Path
    
    FlashShieldProgram->>DEX1: Execute Swap 1
    DEX1-->>FlashShieldProgram: Intermediate Tokens
    
    FlashShieldProgram->>DEX2: Execute Swap 2
    DEX2-->>FlashShieldProgram: Final Tokens
    
    FlashShieldProgram->>FlashShieldProgram: Update Statistics
    FlashShieldProgram-->>SolanaRPC: Transaction Success
    
    SolanaRPC-->>Frontend: Transaction Signature
    Frontend-->>User: Profit Realized!
```

**ASCII Version**:

```
┌─────────────────────────────────────────────────────────────────┐
│                Arbitrage Execution Sequence                      │
└─────────────────────────────────────────────────────────────────┘

User                Frontend            Priority Fee        Solana
 │                      │                 Manager            Network
 │                      │                    │                  │
 │──Execute────────────▶│                    │                  │
 │                      │                    │                  │
 │                      │──Get Optimal Fee──▶│                  │
 │                      │                    │                  │
 │                      │                    │──Get Recent Fees▶│
 │                      │                    │◀─────────────────│
 │                      │                    │                  │
 │                      │                    │──Simulate TX────▶│
 │                      │                    │◀─────────────────│
 │                      │                    │                  │
 │                      │◀──Optimized TX─────│                  │
 │                      │                    │                  │
 │◀──Request Signature──│                    │                  │
 │──Sign───────────────▶│                    │                  │
 │                      │                    │                  │
 │                      │──Send Transaction─────────────────────▶│
 │                      │                    │                  │
 │                      │                    │      ┌───────────┴─────────┐
 │                      │                    │      │ FlashShield Program │
 │                      │                    │      │                     │
 │                      │                    │      │ 1. Check Active     │
 │                      │                    │      │ 2. Apply sr-AMM     │
 │                      │                    │      │ 3. Swap on DEX1     │
 │                      │                    │      │ 4. Swap on DEX2     │
 │                      │                    │      │ 5. Update Stats     │
 │                      │                    │      └───────────┬─────────┘
 │                      │                    │                  │
 │                      │◀──Transaction Signature──────────────│
 │◀──Profit Realized!───│                    │                  │
 │                      │                    │                  │
```

### Priority Fee Calculation Flow

```mermaid
flowchart TD
    Start([Calculate Priority Fee]) --> GetAccounts[Get Writable Accounts]
    GetAccounts --> FetchFees[Fetch Recent Prioritization Fees]
    
    FetchFees --> CheckData{Data Available?}
    CheckData -->|No| DefaultFee[Use Default Fee for Urgency]
    CheckData -->|Yes| SortFees[Sort Fees Descending]
    
    SortFees --> TopFees[Take Top 100 Fees]
    TopFees --> Average[Calculate Average]
    
    Average --> GetUrgency[Get Urgency Multiplier]
    GetUrgency --> Multiply[Multiply Fee by Urgency]
    
    Multiply --> Result[Return Optimal Fee]
    DefaultFee --> Result
    
    Result --> SimTx[Simulate Transaction]
    SimTx --> GetCU[Get Compute Units Used]
    GetCU --> AddBuffer[Add 10% Safety Buffer]
    
    AddBuffer --> BuildIx[Build Compute Budget Instructions]
    BuildIx --> End([Optimized Transaction])
```

**ASCII Version**:

```
┌──────────────────────────────────────────────┐
│      Priority Fee Calculation Flow           │
└──────────────────────────────────────────────┘

                START
                  │
                  ▼
       Get Writable Accounts
       (user, token accounts)
                  │
                  ▼
    Fetch Recent Prioritization Fees
    (getRecentPrioritizationFees RPC)
                  │
                  ▼
         ┌────────────────┐
         │ Data Available?│
         └────┬──────┬────┘
              │      │
         NO   │      │  YES
              │      │
              ▼      ▼
       Use Default   Sort Fees
       Based on      (Descending)
       Urgency           │
              │          ▼
              │    Take Top 100
              │          │
              │          ▼
              │    Calculate Average
              │          │
              └──────────┤
                         ▼
              Apply Urgency Multiplier
              (low=0.8x, med=1.0x,
               high=1.5x, veryHigh=2.0x)
                         │
                         ▼
              Optimal Priority Fee
               (microlamports/CU)
                         │
                         ▼
              Simulate Transaction
                         │
                         ▼
              Get Compute Units Used
                         │
                         ▼
              Add 10% Safety Buffer
                         │
                         ▼
         Build Compute Budget Instructions:
         - setComputeUnitLimit(units)
         - setComputeUnitPrice(fee)
                         │
                         ▼
              Optimized Transaction
                         │
                         ▼
                       END
```

---

## sr-AMM Protection Mechanism

The sandwich-resistant AMM is the core innovation protecting users from MEV attacks.

### How Sandwich Attacks Work (Traditional AMM)

```
Time:  T1              T2              T3
       │               │               │
       ▼               ▼               ▼
    Attacker        Your Trade      Attacker
    Buys First      Executes        Sells After
    (Front-run)     at Higher       (Back-run)
                    Price           
    
    Price: 100  ──▶  110  ──▶  105
           │          │          │
           └──────────┴──────────┘
                      │
              You lose 5% value!
```

### How sr-AMM Prevents This

```
Slot Window Protection (4-slot windows)

Slot:   #1000        #1001        #1002        #1003    │  #1004 (new window)
        ├────────────┼────────────┼────────────┼────────┤
        │         Window Start = Slot #1000             │
        │                                               │
        │    All swaps in this window use slot         │
        │    #1000 price as the reference point        │
        │                                               │
        │    Attacker front-run? Still uses #1000      │
        │    Your trade? Uses #1000                    │
        │    No price advantage possible!              │
        └───────────────────────────────────────────────┘

Window Start Price = Reference Price
↓
All transactions in window execute at fair rates based on window start
↓
Sandwich attacks become unprofitable
```

### sr-AMM Implementation Logic

```rust
fn calculate_sr_amm_output(
    amount_in: u64,
    pool: &Account<TokenAccount>,
    slot_window: u64,  // Current 4-slot window start
) -> Result<u64> {
    // Get reserves at slot window start
    let reserve_in = pool.amount;
    let reserve_out = get_reserve_out(); // Would query actual reserves
    
    // Constant product formula (x * y = k)
    // But: Use slot window start reserves, not current
    let amount_out = (amount_in * reserve_out) / (reserve_in + amount_in);
    
    // Apply standard 0.3% fee
    let amount_out_with_fee = (amount_out * 997) / 1000;
    
    Ok(amount_out_with_fee)
}
```

**Visual Representation**:

```
┌────────────────────────────────────────────────────────────┐
│              sr-AMM Slot Window Protection                 │
└────────────────────────────────────────────────────────────┘

Slot Timeline:
═══════════════════════════════════════════════════════════

Slot 1000    Slot 1001    Slot 1002    Slot 1003    Slot 1004
├────────────┼────────────┼────────────┼────────────┼───────
│            │            │            │            │
│◄─────── Window 1 ───────────────────▶│            │
│            │            │            │            │
│            │            │            │◄─── Window 2 ──────▶
│            │            │            │            │


Within Window 1 (slots 1000-1003):
────────────────────────────────────

    All swaps use Slot 1000 reserves
              │
              ▼
    ┌─────────────────────┐
    │   Reserve Snapshot  │
    │   at Slot 1000      │
    │                     │
    │   TokenA: 1,000,000 │
    │   TokenB: 2,000,000 │
    │   Price: 1:2        │
    └─────────────────────┘
              │
              ▼
    Applied to ALL swaps in this window
    
    ✓ Your swap uses 1:2 ratio
    ✓ MEV bot's swap uses 1:2 ratio  
    ✓ Everyone pays fair price
    ✗ No sandwich attack advantage


Benefits:
─────────

1. Fair Pricing: Everyone in the window gets the same reference price
2. MEV Protection: Front-running provides no price advantage
3. Atomic Execution: Combined with transaction atomicity for full protection
4. Predictable Costs: Traders know exact slippage ahead of time
```

---

## Integration Points

### Frontend ↔ Solana Program

**Transaction Construction**:

```typescript
// Frontend builds transaction with program instruction
const instruction = program.instruction.executeArbitrage(
  amountIn,           // Amount to arbitrage
  minAmountOut,       // Slippage protection
  dexPath,            // Encoded DEX route [1, 2] = Jupiter → Raydium
  {
    accounts: {
      engine,         // ArbitrageEngine PDA
      user,           // User wallet
      userTokenAccount,
      dex1Pool,
      dex2Pool,
      tokenProgram,
    },
  }
);

transaction.add(instruction);
```

**State Reading**:

```typescript
// Frontend reads on-chain state
const engineAccount = await program.account.arbitrageEngine.fetch(
  enginePDA
);

console.log('Total arbitrages:', engineAccount.totalArbitrages);
console.log('Total profit:', engineAccount.totalProfit);
```

### Frontend ↔ DEXs

**Price Fetching**:

```typescript
// Jupiter (REST API)
const jupiterPrice = await fetch(
  `https://quote-api.jup.ag/v6/quote?inputMint=${tokenA}&outputMint=${tokenB}&amount=1000000`
);

// Raydium (On-chain pool account)
const raydiumPool = await connection.getAccountInfo(poolAddress);
const price = calculatePriceFromReserves(raydiumPool);

// Orca (On-chain pool account)
const orcaPool = await connection.getAccountInfo(orcaPoolAddress);
const price = calculatePriceFromReserves(orcaPool);
```

### Frontend ↔ Solana RPC

**Priority Fee Data**:

```typescript
// Get recent prioritization fees
const recentFees = await connection.getRecentPrioritizationFees({
  lockedWritableAccounts: [
    userAccount.toBase58(),
    tokenAccount.toBase58(),
  ],
});

// Get network performance
const perfSamples = await connection.getRecentPerformanceSamples(10);

// Simulate transaction
const simulation = await connection.simulateTransaction(transaction);
const computeUnits = simulation.value.unitsConsumed;
```

---

## Performance Considerations

### Latency Optimization

**Price Fetching**: Parallel requests to all three DEXs reduce total query time from 300ms to ~100ms

**Fee Calculation**: Cached network data refreshed every 5 seconds balances accuracy with responsiveness

**Transaction Building**: Pre-computed program addresses (PDAs) eliminate on-the-fly derivation delays

### Scalability

**Multiple Opportunities**: Frontend can display and execute multiple arbitrage opportunities simultaneously

**Token Pair Expansion**: Architecture supports unlimited token pairs without code changes

**DEX Addition**: New DEXs can be integrated by implementing the price interface

---

## Security Architecture

### On-Chain Protections

1. **Authority Checks**: Only the engine authority can update parameters or pause execution
2. **Active State Verification**: Transactions fail if engine is paused
3. **Profit Threshold Enforcement**: Unprofitable trades are rejected
4. **Slippage Protection**: Minimum output amount ensures user-defined limits
5. **Atomic Execution**: All-or-nothing transaction prevents partial losses

### Off-Chain Safeguards

1. **Wallet Signature Required**: User must explicitly approve each transaction
2. **Simulation Before Execution**: Frontend simulates to catch errors early
3. **Fee Cap Suggestions**: UI warns if priority fees seem unreasonably high
4. **Read-Only Price Queries**: No write access to DEX contracts during scanning

---

## Monitoring and Observability

### On-Chain Metrics

- Total arbitrages executed
- Total volume traded
- Total profit realized
- Engine active status

### Off-Chain Metrics

- Opportunities detected per minute
- Average profit percentage
- Network congestion level
- Transaction success rate
- Priority fee efficiency

### User Interface Indicators

- Real-time network status (low/medium/high congestion)
- Live opportunity count
- Execution success notifications
- Transaction signature links to Solana Explorer

---

This architecture provides a robust foundation for MEV-protected arbitrage on Solana, combining on-chain security with off-chain intelligence for optimal performance.

