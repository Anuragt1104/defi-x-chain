# FlashShield Setup Guide

This guide walks you through setting up FlashShield for local development, from installing prerequisites to running the full system.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running Locally](#running-locally)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure you have these tools installed on your system.

### Required Software

**Rust and Cargo**

FlashShield's Solana program is written in Rust. Install Rust 1.70 or higher:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

Verify installation:
```bash
rustc --version
cargo --version
```

**Solana CLI Tools**

The Solana command-line tools are essential for building and deploying programs:

```bash
sh -c "$(curl -sSfL https://release.solana.com/stable/install)"
```

Add to your PATH (usually in `~/.bashrc` or `~/.zshrc`):
```bash
export PATH="$HOME/.local/share/solana/install/active_release/bin:$PATH"
```

Verify installation:
```bash
solana --version
# Should show v1.18.0 or higher
```

**Anchor Framework**

Anchor simplifies Solana program development. Install version 0.30.1:

```bash
cargo install --git https://github.com/coral-xyz/anchor avm --locked --force
avm install 0.30.1
avm use 0.30.1
```

Verify installation:
```bash
anchor --version
# Should show anchor-cli 0.30.1
```

**Node.js and npm**

The frontend requires Node.js 18 or higher:

```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18
```

Or download directly from [nodejs.org](https://nodejs.org/).

Verify installation:
```bash
node --version
npm --version
```

**Git**

If you don't have Git installed:

```bash
# macOS
brew install git

# Ubuntu/Debian
sudo apt-get install git

# Windows
# Download from https://git-scm.com/
```

---

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/defi-x-chain.git
cd defi-x-chain
```

If you don't have a repository URL yet, you can initialize from your local directory:

```bash
cd /Users/anuragtiwari/Desktop/Web3/defi-x-chain
```

### Step 2: Install Solana Program Dependencies

Navigate to the program directory and build:

```bash
cd program
cargo build-sbf
```

This compiles the Rust program into a Solana-compatible binary. The first build may take several minutes as it downloads and compiles dependencies.

Expected output:
```
   Compiling flashshield v0.1.0
   ...
   Finished release [optimized] target(s) in 2m 34s
```

### Step 3: Install Frontend Dependencies

Navigate to the frontend directory and install npm packages:

```bash
cd ../frontend
npm install
```

This installs all required packages including:
- Next.js 16
- Solana Web3.js
- Anchor client libraries
- Wallet adapters
- UI dependencies

Expected output:
```
added 324 packages in 18s
```

---

## Configuration

### Step 1: Solana CLI Configuration

Set your Solana CLI to use localhost for local development:

```bash
solana config set --url localhost
```

Create a filesystem wallet if you don't have one:

```bash
solana-keygen new --outfile ~/.config/solana/id.json
```

**Important**: Save your seed phrase securely. For development, you can skip the passphrase by pressing Enter.

Check your configuration:

```bash
solana config get
```

Expected output:
```
Config File: ~/.config/solana/cli/config.yml
RPC URL: http://localhost:8899
WebSocket URL: ws://localhost:8900/
Keypair Path: ~/.config/solana/id.json
Commitment: confirmed
```

### Step 2: Update Anchor Configuration

The `Anchor.toml` file in the project root should already be configured for local development:

```toml
[provider]
cluster = "Localnet"
wallet = "~/.config/solana/id.json"

[programs.localnet]
flashshield = "F1ashShie1dMEVProtected1Arbitrage11111111"
```

If you need to use your own program ID, generate one:

```bash
anchor keys list
```

This shows the program ID derived from your keypair. Copy it and update `Anchor.toml` and `program/src/lib.rs`:

```rust
// In program/src/lib.rs
declare_id!("YourNewProgramIDHere");
```

### Step 3: Frontend Environment Configuration

Create a `.env.local` file in the `frontend/` directory:

```bash
cd frontend
touch .env.local
```

Add this configuration:

```bash
# Solana RPC Endpoint
NEXT_PUBLIC_RPC_ENDPOINT=http://localhost:8899

# Program ID (should match Anchor.toml)
NEXT_PUBLIC_PROGRAM_ID=F1ashShie1dMEVProtected1Arbitrage11111111

# Cluster (localnet, devnet, mainnet-beta)
NEXT_PUBLIC_CLUSTER=localnet
```

For development with Staking Facilities RPC (instead of local validator):

```bash
NEXT_PUBLIC_RPC_ENDPOINT=https://api.devnet.solana.com
# Or use Staking Facilities RPC if you have an API key:
# NEXT_PUBLIC_RPC_ENDPOINT=https://buildstation.stakingfacilities.com/your-api-key

NEXT_PUBLIC_CLUSTER=devnet
```

---

## Running Locally

You'll need three terminal windows to run the full stack.

### Terminal 1: Start Local Solana Validator

Start a local Solana test validator:

```bash
solana-test-validator
```

This creates a local blockchain for development. Expected output:

```
Ledger location: test-ledger
Log: test-ledger/validator.log
Identity: 7Np41oeYqPXX3xvQnPKZaRMCvR5U8UJ5bPVNaStdCJDb
Genesis Hash: 4NP4CtNxPaAGFBKGu7TmvEFqQFoYoJkCLzTW4KJEWUpc
Version: 1.18.0
Shred Version: 49045
RPC URL: http://127.0.0.1:8899
WebSocket URL: ws://127.0.0.1:8900
```

Leave this running in the background.

**Tip**: The validator creates a `test-ledger/` directory. To start fresh, stop the validator and run:

```bash
solana-test-validator --reset
```

### Terminal 2: Build and Deploy Program

In a new terminal, navigate to the project root and deploy:

```bash
cd /Users/anuragtiwari/Desktop/Web3/defi-x-chain

# Build the program
anchor build

# Deploy to local validator
anchor deploy
```

Expected output:

```
Deploying workspace: http://localhost:8899
Upgrade authority: ~/.config/solana/id.json
Deploying program "flashshield"...
Program path: target/deploy/flashshield.so...
Program Id: F1ashShie1dMEVProtected1Arbitrage11111111

Deploy success
```

**Note**: If you see "insufficient funds" error, airdrop yourself SOL:

```bash
solana airdrop 10
```

### Terminal 3: Start Frontend Development Server

In a new terminal, start the Next.js development server:

```bash
cd /Users/anuragtiwari/Desktop/Web3/defi-x-chain/frontend
npm run dev
```

Expected output:

```
   ▲ Next.js 16.0.0
   - Local:        http://localhost:3000
   - Ready in 2.3s
```

### Access the Application

Open your browser and navigate to:

```
http://localhost:3000
```

You should see the FlashShield dashboard with:
- Wallet connection button
- Live arbitrage opportunities table
- Network statistics
- Feature descriptions

### Connect Your Wallet

1. Click "Select Wallet" in the top-right corner
2. Choose your wallet (Phantom recommended for testing)
3. Approve the connection
4. Your wallet address should appear in the button

**For Local Testing**: Configure your wallet to connect to localhost:
- Open Phantom wallet
- Settings → Developer Settings
- Change Network to "Localhost"
- RPC URL: `http://localhost:8899`

---

## Testing

### Manual Testing Flow

**Test 1: Check Program Deployment**

Verify the program is deployed:

```bash
solana program show F1ashShie1dMEVProtected1Arbitrage11111111
```

You should see program account details including the authority and data length.

**Test 2: Airdrop Test Tokens**

Get test SOL:

```bash
solana airdrop 10
solana balance
```

**Test 3: Initialize Arbitrage Engine**

You can initialize the engine using Anchor:

```bash
anchor run test
```

Or manually through the frontend once it's running.

**Test 4: Scan for Opportunities**

In the frontend:
1. Click the "Refresh" button
2. The system scans DEX prices (simulated in local mode)
3. Opportunities should appear in the table

**Test 5: Execute Arbitrage**

1. Ensure your wallet is connected
2. Click "Execute" on any opportunity
3. Approve the transaction in your wallet
4. Check the transaction status in the dashboard

### Automated Testing

While the project doesn't have comprehensive tests yet, you can add them in the `tests/` directory:

```bash
# Create a test file
mkdir -p tests
touch tests/flashshield.ts
```

Run tests with:

```bash
anchor test
```

### Logs and Debugging

**View Solana Logs**:

```bash
solana logs
```

This shows all transactions and program logs in real-time.

**View Validator Logs**:

```bash
tail -f test-ledger/validator.log
```

**Frontend Console**:

Open browser DevTools (F12) to see frontend logs including:
- Price fetching results
- Opportunity detection
- Transaction construction
- Error messages

---

## Troubleshooting

### Common Issues

**Issue**: `solana-test-validator` command not found

**Solution**: Ensure Solana CLI tools are in your PATH:
```bash
export PATH="$HOME/.local/share/solana/install/active_release/bin:$PATH"
source ~/.bashrc  # or ~/.zshrc
```

---

**Issue**: Anchor build fails with "package not found"

**Solution**: Update Rust and reinstall dependencies:
```bash
rustup update
cd program
cargo clean
cargo build-sbf
```

---

**Issue**: Frontend fails to start with module errors

**Solution**: Clear node_modules and reinstall:
```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
```

---

**Issue**: Wallet connection fails

**Solution**: Ensure your wallet is set to the correct network:
- Local testing: Set wallet to "Localhost" or "Custom RPC: http://localhost:8899"
- Devnet testing: Set wallet to "Devnet"

---

**Issue**: Transaction fails with "insufficient funds"

**Solution**: Airdrop more SOL:
```bash
solana airdrop 10
```

For devnet, use the faucet:
```bash
solana airdrop 5 --url devnet
```

---

**Issue**: Program deployment fails with "invalid account data"

**Solution**: Close the existing program buffer and redeploy:
```bash
solana program close --buffers
anchor deploy
```

---

**Issue**: Frontend shows "Failed to fetch prices"

**Solution**: 
- For local testing, the app uses simulated prices (this is expected)
- For devnet, check your RPC endpoint in `.env.local`
- Ensure the RPC endpoint is accessible: `curl <your-rpc-endpoint>`

---

**Issue**: "Transaction simulation failed" error

**Solution**: Check program logs for specific errors:
```bash
solana logs
```

Common causes:
- Engine not initialized
- Insufficient token balances
- Incorrect account addresses
- Program state mismatch

---

### Getting Help

If you encounter issues not covered here:

1. **Check Logs**: Always check validator and program logs first
2. **Anchor Discord**: https://discord.gg/anchor
3. **Solana Stack Exchange**: https://solana.stackexchange.com/
4. **GitHub Issues**: Create an issue in the project repository

---

## Next Steps

Now that you have FlashShield running locally:

1. **Read the [CODE_GUIDE.md](./CODE_GUIDE.md)** to understand the codebase
2. **Review [ARCHITECTURE.md](./ARCHITECTURE.md)** for system design details
3. **Follow [DEPLOYMENT.md](./DEPLOYMENT.md)** to deploy to devnet
4. **Experiment** with different profit thresholds and token pairs

---

## Development Tips

**Fast Iteration**:

For quick program updates:
```bash
anchor build && anchor deploy && solana logs
```

**Reset Everything**:

To start completely fresh:
```bash
# Stop the validator
pkill solana-test-validator

# Clean everything
rm -rf test-ledger target .anchor

# Restart
solana-test-validator --reset
```

**Monitor Network**:

Watch transaction activity:
```bash
watch -n 1 'solana transaction-count'
```

**Check Account State**:

Inspect the engine account:
```bash
solana account <ENGINE_ACCOUNT_ADDRESS>
```

---

You're now ready to develop with FlashShield! Happy building!

