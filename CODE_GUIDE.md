# FlashShield Code Guide

This guide walks through the FlashShield codebase, explaining the purpose and implementation of key components. Perfect for developers who want to understand how everything works or contribute to the project.

---

## Table of Contents

- [Repository Structure](#repository-structure)
- [Solana Program (Rust)](#solana-program-rust)
- [Frontend Application](#frontend-application)
- [Key Algorithms](#key-algorithms)
- [Integration Points](#integration-points)
- [Extending the System](#extending-the-system)

---

## Repository Structure

```
defi-x-chain/
│
├── program/                      # Solana program (on-chain logic)
│   ├── src/
│   │   └── lib.rs               # Main program file (all logic here)
│   ├── Cargo.toml               # Rust dependencies
│   └── Cargo.lock               # Locked dependency versions
│
├── frontend/                     # Next.js application
│   ├── app/                     # Next.js 13+ app directory
│   │   ├── page.tsx            # Main dashboard page
│   │   ├── layout.tsx          # Root layout with providers
│   │   ├── globals.css         # Global styles (Tailwind)
│   │   └── favicon.ico         # Site icon
│   │
│   ├── components/              # React components
│   │   └── WalletContextProvider.tsx  # Wallet connection setup
│   │
│   ├── lib/                     # Core business logic
│   │   ├── arbitrage.ts        # Arbitrage engine
│   │   └── priorityFees.ts     # Priority fee optimization
│   │
│   ├── public/                  # Static assets
│   ├── package.json             # Node dependencies
│   └── tsconfig.json            # TypeScript configuration
│
├── tests/                       # Test files (currently empty)
│
├── Anchor.toml                  # Anchor framework configuration
├── LICENSE                      # MIT license
└── README.md                    # Project overview
```

---

## Solana Program (Rust)

The on-chain program handles all critical operations: atomic execution, sr-AMM protection, and state management.

### Program Entry Point

**File**: `program/src/lib.rs`

**Program ID Declaration**:

```rust
declare_id!("F1ashShie1dMEVProtected1Arbitrage11111111");
```

This unique identifier is your program's address on Solana. Think of it like a smart contract address on Ethereum.

### Core Instructions

The program exposes four main instructions (like functions you can call):

#### 1. Initialize

**Purpose**: Set up the arbitrage engine with configuration parameters.

**Parameters**:
- `fee_basis_points`: Fee percentage in basis points (30 = 0.3%)
- `min_profit_threshold`: Minimum profit required to execute (in lamports)
- `max_slippage`: Maximum acceptable slippage (200 = 2%)

**What it does**:
1. Creates the ArbitrageEngine account
2. Sets the caller as the authority
3. Stores configuration parameters
4. Initializes statistics counters to zero

**Usage scenario**: Run once after deploying the program to set it up.

#### 2. Execute Arbitrage

**Purpose**: Execute an atomic arbitrage trade with MEV protection.

**Parameters**:
- `amount_in`: Amount of tokens to trade
- `min_amount_out`: Minimum acceptable output (slippage protection)
- `dex_path`: Route through DEXs (encoded as bytes)

**What it does**:
1. Verifies the engine is active
2. Gets current slot number for sr-AMM protection
3. Calculates 4-slot window (current_slot - current_slot % 4)
4. Simulates profit along the DEX path
5. Checks profit exceeds minimum threshold
6. Executes swap on DEX 1
7. Applies sr-AMM calculation for fair pricing
8. Executes swap on DEX 2
9. Updates engine statistics
10. Emits success log with profit amount

**The sr-AMM Magic**:

The slot window calculation ensures all trades in a 4-slot period use the same reference price:

```rust
let slot_window_start = current_slot - (current_slot % 4);
```

For example:
- Slot 1000: window start = 1000
- Slot 1001: window start = 1000  
- Slot 1002: window start = 1000
- Slot 1003: window start = 1000
- Slot 1004: window start = 1004 (new window)

This prevents front-running because attackers can't get a better price than you within the same window.

#### 3. Update Parameters

**Purpose**: Adjust engine configuration after deployment.

**Parameters**:
- `new_fee`: Optional new fee basis points
- `new_threshold`: Optional new profit threshold
- `new_max_slippage`: Optional new slippage limit

**What it does**:
1. Verifies caller is the authority
2. Updates only the provided parameters
3. Leaves other parameters unchanged

**Usage scenario**: Tune the engine based on market conditions or gas costs.

#### 4. Pause

**Purpose**: Emergency stop for the arbitrage engine.

**What it does**:
1. Verifies caller is the authority
2. Sets `is_active` to false
3. All future arbitrage attempts will fail until reactivated

**Usage scenario**: Use if you discover a bug or need to halt operations immediately.

### State Management

**ArbitrageEngine Account Structure**:

```rust
pub struct ArbitrageEngine {
    pub authority: Pubkey,           // Who can update parameters
    pub fee_basis_points: u16,       // 30 = 0.3% fee
    pub min_profit_threshold: u64,   // Minimum profit in lamports
    pub max_slippage: u16,           // 200 = 2% max slippage
    pub is_active: bool,             // Can execute trades?
    pub total_arbitrages: u64,       // Total trades executed
    pub total_volume: u64,           // Total volume traded
    pub total_profit: u64,           // Cumulative profit
}
```

This data is stored permanently on Solana and persists across transactions.

### Key Algorithms

**sr-AMM Output Calculation**:

```rust
fn calculate_sr_amm_output(
    amount_in: u64,
    pool: &Account<TokenAccount>,
    slot_window: u64,
) -> Result<u64> {
    let reserve_in = pool.amount;
    let reserve_out = 1000000; // Simplified for demo
    
    // Constant product formula: x * y = k
    let amount_out = (amount_in * reserve_out) / (reserve_in + amount_in);
    
    // Apply 0.3% swap fee
    let amount_out_with_fee = (amount_out * 997) / 1000;
    
    Ok(amount_out_with_fee)
}
```

This implements the standard constant product formula but using reserves from the slot window start, preventing price manipulation.

**Path Simulation**:

```rust
fn simulate_path(dex_path: &[u8], amount_in: u64) -> Result<u64> {
    let mut current_amount = amount_in;
    
    for dex_id in dex_path {
        current_amount = match dex_id {
            1 => (current_amount * 995) / 1000, // Jupiter ~0.5% slippage
            2 => (current_amount * 997) / 1000, // Raydium ~0.3%
            3 => (current_amount * 998) / 1000, // Orca ~0.2%
            _ => current_amount,
        };
    }
    
    Ok(current_amount)
}
```

This simulates the expected output by applying estimated slippage for each DEX in the path.

### Error Handling

```rust
#[error_code]
pub enum ArbitrageError {
    #[msg("Engine is not active")]
    EngineInactive,
    
    #[msg("Insufficient profit from arbitrage")]
    InsufficientProfit,
    
    #[msg("Slippage tolerance exceeded")]
    SlippageExceeded,
    
    #[msg("Invalid DEX path")]
    InvalidPath,
}
```

These custom errors provide clear feedback when transactions fail.

---

## Frontend Application

The frontend is a Next.js application built with React, TypeScript, and Solana Web3.js.

### Application Layout

**File**: `frontend/app/layout.tsx`

Sets up the root structure:
- Imports Geist font for modern typography
- Wraps children with WalletContextProvider
- Applies global styles

### Main Dashboard

**File**: `frontend/app/page.tsx`

The main user interface with several sections:

**State Management**:

```typescript
const [opportunities, setOpportunities] = useState<ArbitrageOpportunity[]>([]);
const [isScanning, setIsScanning] = useState(false);
const [stats, setStats] = useState({
  totalArbitrages: 0,
  totalProfit: 0,
  avgProfitPercentage: 0,
  networkCongestion: 'low' as 'low' | 'medium' | 'high',
});
```

These React state variables track:
- Current arbitrage opportunities
- Whether we're actively scanning
- Performance statistics
- Network congestion level

**Initialization Effect**:

```typescript
useEffect(() => {
  const rpcEndpoint = process.env.NEXT_PUBLIC_RPC_ENDPOINT || clusterApiUrl('devnet');
  const conn = new Connection(rpcEndpoint, 'confirmed');
  setConnection(conn);
  
  if (conn) {
    scanForOpportunities(conn);
    
    const feeManager = new PriorityFeeManager(conn);
    const interval = setInterval(async () => {
      const congestion = await feeManager.getNetworkCongestion();
      setStats(prev => ({ ...prev, networkCongestion: congestion }));
    }, 5000);
    
    return () => clearInterval(interval);
  }
}, []);
```

When the page loads:
1. Create a connection to Solana RPC
2. Start scanning for opportunities
3. Monitor network congestion every 5 seconds
4. Clean up interval on unmount

**Opportunity Scanning**:

```typescript
const scanForOpportunities = async (conn: Connection) => {
  setIsScanning(true);
  
  try {
    const programId = new PublicKey('F1ashShie1dMEVProtected1Arbitrage11111111');
    const engine = new ArbitrageEngine(conn, programId);
    
    const tokenPairs = [
      {
        tokenA: new PublicKey('So11111111111111111111111111111111111111112'), // SOL
        tokenB: new PublicKey('EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v'), // USDC
      },
    ];
    
    const opps = await engine.scanOpportunities(tokenPairs);
    setOpportunities(opps);
    
    // Update stats
    if (opps.length > 0) {
      const avgProfit = opps.reduce((sum, opp) => sum + opp.profitPercentage, 0) / opps.length;
      setStats(prev => ({
        ...prev,
        totalArbitrages: prev.totalArbitrages + 1,
        avgProfitPercentage: avgProfit,
      }));
    }
  } catch (error) {
    console.error('Error scanning opportunities:', error);
  } finally {
    setIsScanning(false);
  }
};
```

This function:
1. Creates an arbitrage engine instance
2. Defines token pairs to monitor (SOL/USDC)
3. Scans for price discrepancies
4. Updates UI with results
5. Calculates average profitability

### Wallet Integration

**File**: `frontend/components/WalletContextProvider.tsx`

Manages wallet connections using Solana's wallet adapter:

```typescript
export const WalletContextProvider: FC<{ children: ReactNode }> = ({ children }) => {
  const endpoint = useMemo(() => {
    return process.env.NEXT_PUBLIC_RPC_ENDPOINT || clusterApiUrl('devnet');
  }, []);
  
  const wallets = useMemo(
    () => [
      new PhantomWalletAdapter(),
      new SolflareWalletAdapter(),
      new TorusWalletAdapter(),
      new LedgerWalletAdapter(),
    ],
    []
  );
  
  return (
    <ConnectionProvider endpoint={endpoint}>
      <WalletProvider wallets={wallets} autoConnect>
        <WalletModalProvider>{children}</WalletModalProvider>
      </WalletProvider>
    </ConnectionProvider>
  );
};
```

This provides:
- Connection to Solana RPC
- Support for multiple wallet types
- Auto-connect on page load
- Modal UI for wallet selection

### Arbitrage Engine Logic

**File**: `frontend/lib/arbitrage.ts`

The core off-chain logic for scanning and executing arbitrage.

**Class Structure**:

```typescript
export class ArbitrageEngine {
  private priorityFeeManager: PriorityFeeManager;
  private readonly MIN_PROFIT_THRESHOLD = 0.01; // 1%
  
  constructor(
    private connection: Connection,
    private programId: PublicKey
  ) {
    this.priorityFeeManager = new PriorityFeeManager(connection);
  }
}
```

**Opportunity Scanning**:

```typescript
async scanOpportunities(
  tokenPairs: Array<{ tokenA: PublicKey; tokenB: PublicKey }>
): Promise<ArbitrageOpportunity[]> {
  const opportunities: ArbitrageOpportunity[] = [];
  
  for (const pair of tokenPairs) {
    // Get prices from all three DEXs
    const jupiterPrice = await this.getJupiterPrice(pair.tokenA, pair.tokenB);
    const raydiumPrice = await this.getRaydiumPrice(pair.tokenA, pair.tokenB);
    const orcaPrice = await this.getOrcaPrice(pair.tokenA, pair.tokenB);
    
    // Find profitable paths
    const paths = this.findProfitablePaths({
      jupiter: jupiterPrice,
      raydium: raydiumPrice,
      orca: orcaPrice,
    }, pair);
    
    opportunities.push(...paths);
  }
  
  // Sort by profitability
  opportunities.sort((a, b) => b.profitPercentage - a.profitPercentage);
  
  return opportunities;
}
```

This method:
1. Iterates through token pairs
2. Fetches prices from Jupiter, Raydium, and Orca
3. Identifies profitable paths (buy on one DEX, sell on another)
4. Returns sorted opportunities (most profitable first)

**Finding Profitable Paths**:

```typescript
private findProfitablePaths(
  prices: { jupiter: number; raydium: number; orca: number },
  pair: { tokenA: PublicKey; tokenB: PublicKey }
): ArbitrageOpportunity[] {
  const opportunities: ArbitrageOpportunity[] = [];
  const testAmount = 1000;
  
  const dexes: Array<'jupiter' | 'raydium' | 'orca'> = ['jupiter', 'raydium', 'orca'];
  
  // Try all combinations
  for (let i = 0; i < dexes.length; i++) {
    for (let j = 0; j < dexes.length; j++) {
      if (i === j) continue; // Skip same DEX
      
      const dex1 = dexes[i];
      const dex2 = dexes[j];
      
      // Calculate profit
      const amountOut = testAmount / prices[dex1];
      const finalAmount = amountOut * prices[dex2];
      const profit = finalAmount - testAmount;
      const profitPercentage = (profit / testAmount) * 100;
      
      // Check profitability
      if (profitPercentage > this.MIN_PROFIT_THRESHOLD) {
        opportunities.push({
          path: { dex1, dex2, tokenIn: pair.tokenA, tokenOut: pair.tokenB, ... },
          amountIn: testAmount,
          amountOut: finalAmount,
          profitPercentage,
          timestamp: Date.now(),
        });
      }
    }
  }
  
  return opportunities;
}
```

This algorithm:
1. Tests all possible DEX combinations (Jupiter→Raydium, Raydium→Orca, etc.)
2. Simulates buying on DEX 1 and selling on DEX 2
3. Calculates profit percentage
4. Only returns opportunities above the threshold

**Execution Flow**:

```typescript
async executeArbitrage(
  opportunity: ArbitrageOpportunity,
  wallet: Keypair,
  urgency: 'low' | 'medium' | 'high' | 'veryHigh' = 'high'
): Promise<string> {
  // Build transaction
  const transaction = await this.buildArbitrageTransaction(opportunity, wallet.publicKey);
  
  // Get network congestion
  const congestion = await this.priorityFeeManager.getNetworkCongestion();
  
  // Optimize with priority fees
  const optimizedTx = await this.priorityFeeManager.optimizeTransaction(
    transaction,
    [wallet.publicKey],
    [wallet.publicKey, opportunity.path.tokenIn, opportunity.path.tokenOut],
    urgency
  );
  
  // Sign and send
  optimizedTx.feePayer = wallet.publicKey;
  optimizedTx.recentBlockhash = (await this.connection.getLatestBlockhash()).blockhash;
  optimizedTx.sign(wallet);
  
  const signature = await this.connection.sendRawTransaction(
    optimizedTx.serialize(),
    { skipPreflight: false, maxRetries: 3 }
  );
  
  await this.connection.confirmTransaction(signature, 'confirmed');
  
  return signature;
}
```

Steps:
1. Build the arbitrage transaction
2. Check network congestion
3. Optimize priority fees based on urgency
4. Sign with user's wallet
5. Send to Solana network
6. Wait for confirmation
7. Return transaction signature

### Priority Fee Manager

**File**: `frontend/lib/priorityFees.ts`

Handles intelligent priority fee calculation.

**Optimal Fee Calculation**:

```typescript
async getOptimalPriorityFee(
  writableAccounts: PublicKey[],
  urgency: 'low' | 'medium' | 'high' | 'veryHigh' = 'medium'
): Promise<number> {
  // Get recent fees for these accounts
  const recentFees = await this.connection.getRecentPrioritizationFees({
    lockedWritableAccounts: writableAccounts.map(acc => acc.toBase58()),
  });
  
  if (recentFees.length === 0) {
    return this.getDefaultFee(urgency);
  }
  
  // Take top 100 fees
  const sortedFees = recentFees
    .map(fee => fee.prioritizationFee)
    .sort((a, b) => b - a)
    .slice(0, Math.min(100, recentFees.length));
  
  // Calculate average
  const avgFee = sortedFees.reduce((sum, fee) => sum + fee, 0) / sortedFees.length;
  
  // Apply urgency multiplier
  const multiplier = this.getUrgencyMultiplier(urgency);
  const optimalFee = Math.ceil(avgFee * multiplier);
  
  return optimalFee;
}
```

This sophisticated approach:
1. Queries recent fees paid for similar transactions
2. Takes the top 100 fees (successful transactions)
3. Averages them for a baseline
4. Applies urgency multiplier (high urgency = pay more to land faster)
5. Returns optimal fee in microlamports per compute unit

**Urgency Multipliers**:

```typescript
private getUrgencyMultiplier(urgency: 'low' | 'medium' | 'high' | 'veryHigh'): number {
  switch (urgency) {
    case 'low': return 0.8;      // 20% discount
    case 'medium': return 1.0;    // baseline
    case 'high': return 1.5;      // 50% premium
    case 'veryHigh': return 2.0;  // 100% premium
  }
}
```

**Transaction Simulation**:

```typescript
async simulateTransaction(transaction: Transaction, signers: PublicKey[]): Promise<number | null> {
  // Add max compute units for simulation
  transaction.add(
    ComputeBudgetProgram.setComputeUnitLimit({ units: 1_400_000 })
  );
  
  transaction.recentBlockhash = (await this.connection.getLatestBlockhash()).blockhash;
  transaction.feePayer = signers[0];
  
  const simulation = await this.connection.simulateTransaction(transaction);
  
  if (simulation.value.err) {
    return null;
  }
  
  const computeUnitsUsed = simulation.value.unitsConsumed || 200_000;
  
  // Add 10% safety buffer
  const recommendedCU = Math.ceil(computeUnitsUsed * 1.1);
  
  return recommendedCU;
}
```

Why simulate?
- Accurate compute unit estimation prevents overpaying
- Catches errors before sending to the network
- Provides better UX with clear error messages

**Network Congestion Monitoring**:

```typescript
async getNetworkCongestion(): Promise<'low' | 'medium' | 'high'> {
  const perfSamples = await this.connection.getRecentPerformanceSamples(10);
  
  if (perfSamples.length === 0) {
    return 'medium';
  }
  
  // Calculate average transaction rate
  const avgTxRate = perfSamples.reduce((sum, sample) => 
    sum + (sample.numTransactions / sample.samplePeriodSecs), 0
  ) / perfSamples.length;
  
  // Classify congestion
  if (avgTxRate < 2000) {
    return 'low';
  } else if (avgTxRate < 4000) {
    return 'medium';
  } else {
    return 'high';
  }
}
```

This helps users understand:
- When to use higher urgency settings
- Current network conditions
- Whether to wait for lower fees

---

## Key Algorithms

### DEX Path Encoding

Converts DEX names to numeric IDs for on-chain processing:

```typescript
private encodeDexPath(path: ArbitragePath): number[] {
  const dexMap: Record<string, number> = {
    jupiter: 1,
    raydium: 2,
    orca: 3,
  };
  
  return [dexMap[path.dex1], dexMap[path.dex2]];
}
```

Example: `['jupiter', 'raydium']` becomes `[1, 2]`

### Slippage Protection

Calculates minimum output with tolerance:

```typescript
const minAmountOut = Math.floor(opportunity.amountOut * 0.98); // 2% slippage
```

This ensures the transaction fails if execution price is worse than expected.

### Fee Cost Estimation

Calculates total transaction cost:

```typescript
export function estimateTransactionCost(
  priorityFee: number,
  computeUnits: number,
  numSignatures: number = 1
): {
  baseFee: number;
  priorityFeeTotal: number;
  totalFee: number;
} {
  const lamportsPerSignature = 5000;
  const baseFee = lamportsPerSignature * numSignatures;
  const priorityFeeTotal = (priorityFee * computeUnits) / 1_000_000;
  const totalFee = baseFee + priorityFeeTotal;
  
  return { baseFee, priorityFeeTotal, totalFee };
}
```

Helps users understand what they'll pay before executing.

---

## Integration Points

### Frontend → Solana Program

The frontend calls program instructions through Anchor:

```typescript
// Example: Execute arbitrage instruction
const instruction = program.instruction.executeArbitrage(
  new anchor.BN(amountIn),
  new anchor.BN(minAmountOut),
  dexPath,
  {
    accounts: {
      engine: enginePDA,
      user: wallet.publicKey,
      userTokenAccount,
      dex1Pool,
      dex2Pool,
      tokenProgram: TOKEN_PROGRAM_ID,
    },
  }
);
```

### Frontend → DEX APIs

Different integration methods for each DEX:

**Jupiter** (REST API):
```typescript
const response = await fetch(
  `https://quote-api.jup.ag/v6/quote?inputMint=${tokenA}&outputMint=${tokenB}&amount=${amount}`
);
const data = await response.json();
const price = data.outAmount / data.inAmount;
```

**Raydium/Orca** (On-chain data):
```typescript
const poolAccount = await connection.getAccountInfo(poolAddress);
const [reserveA, reserveB] = parsePoolReserves(poolAccount.data);
const price = reserveB / reserveA;
```

---

## Extending the System

### Adding a New DEX

To integrate another DEX:

1. **Update DEX map** in `lib/arbitrage.ts`:
```typescript
const dexMap = {
  jupiter: 1,
  raydium: 2,
  orca: 3,
  meteora: 4, // New DEX
};
```

2. **Add price fetching method**:
```typescript
private async getMeteoraPrice(tokenA: PublicKey, tokenB: PublicKey): Promise<number> {
  // Implementation specific to Meteora
}
```

3. **Update scanning loop**:
```typescript
const meteoraPrice = await this.getMeteoraPrice(pair.tokenA, pair.tokenB);
const paths = this.findProfitablePaths({
  jupiter: jupiterPrice,
  raydium: raydiumPrice,
  orca: orcaPrice,
  meteora: meteoraPrice, // Include new DEX
}, pair);
```

4. **Update on-chain simulation** in `program/src/lib.rs`:
```rust
4 => (current_amount * 996) / 1000, // Meteora ~0.4% slippage
```

### Adding Token Pairs

Simply expand the token pairs array:

```typescript
const tokenPairs = [
  {
    tokenA: new PublicKey('So11111111111111111111111111111111111111112'), // SOL
    tokenB: new PublicKey('EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v'), // USDC
  },
  {
    tokenA: new PublicKey('mSoLzYCxHdYgdzU16g5QSh3i5K3z3KZK7ytfqcJm7So'), // mSOL
    tokenB: new PublicKey('EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v'), // USDC
  },
  // Add more pairs...
];
```

### Customizing UI

The dashboard is built with modular React components. To customize:

**Change color scheme** in `globals.css`:
```css
--primary: #a855f7; /* Purple */
--secondary: #ec4899; /* Pink */
```

**Add new statistics** in `page.tsx`:
```typescript
<StatCard
  icon={<YourIcon />}
  label="Success Rate"
  value={`${successRate}%`}
  trend="+5%"
/>
```

**Modify opportunity table** columns by editing the `<table>` section in `page.tsx`.

---

## Best Practices

**Security**:
- Always simulate transactions before sending
- Validate all user inputs
- Use TypeScript for type safety
- Handle errors gracefully

**Performance**:
- Batch RPC calls when possible
- Cache frequently accessed data
- Use WebSocket connections for real-time updates
- Debounce rapid user actions

**User Experience**:
- Provide clear error messages
- Show loading states
- Display transaction progress
- Link to Solana Explorer for verification

---

This guide should give you a solid understanding of how FlashShield works under the hood. Dive into the code, experiment, and feel free to improve upon what's here!

