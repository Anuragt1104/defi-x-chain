# FlashShield Deployment Guide

This guide covers deploying FlashShield to Solana's devnet (and eventually testnet/mainnet) and hosting the frontend application.

---

## Table of Contents

- [Devnet Deployment](#devnet-deployment)
- [Frontend Deployment](#frontend-deployment)
- [Connecting to Staking Facilities RPC](#connecting-to-staking-facilities-rpc)
- [Testnet Deployment](#testnet-deployment)
- [Mainnet Considerations](#mainnet-considerations)
- [Monitoring and Maintenance](#monitoring-and-maintenance)

---

## Devnet Deployment

Devnet is Solana's development and testing network. It's free to use and ideal for testing your application before mainnet.

### Prerequisites

Ensure you've completed the [SETUP.md](./SETUP.md) guide and have:
- Solana CLI installed and configured
- Anchor CLI installed
- Program built successfully
- A filesystem wallet

### Step 1: Configure for Devnet

Update your Solana CLI configuration to use devnet:

```bash
solana config set --url devnet
```

Verify the configuration:

```bash
solana config get
```

Expected output:
```
RPC URL: https://api.devnet.solana.com
Commitment: confirmed
```

### Step 2: Fund Your Wallet

Get devnet SOL from the faucet. You'll need SOL for program deployment and initialization:

```bash
solana airdrop 5
```

If the airdrop fails (rate limited), try:

```bash
solana airdrop 2
# Wait a few seconds
solana airdrop 2
# Repeat as needed
```

Alternative: Use the web faucet at https://faucet.solana.com/

Check your balance:

```bash
solana balance
# Should show at least 5 SOL
```

### Step 3: Update Anchor Configuration

Edit `Anchor.toml` in the project root to configure devnet deployment:

```toml
[provider]
cluster = "Devnet"
wallet = "~/.config/solana/id.json"

[programs.devnet]
flashshield = "F1ashShie1dMEVProtected1Arbitrage11111111"
```

### Step 4: Build for Devnet

Build the program with optimizations for devnet:

```bash
anchor build
```

This creates the program binary at `target/deploy/flashshield.so`.

Verify the build output:

```bash
ls -lh target/deploy/flashshield.so
# Should show a file around 200-400KB
```

### Step 5: Generate Program Keypair (Optional)

If you want a custom program ID instead of using the default:

```bash
solana-keygen new -o target/deploy/flashshield-keypair.json
```

Update the program ID everywhere:

1. In `Anchor.toml`:
```toml
[programs.devnet]
flashshield = "<NEW_PROGRAM_ID>"
```

2. In `program/src/lib.rs`:
```rust
declare_id!("<NEW_PROGRAM_ID>");
```

3. Rebuild:
```bash
anchor build
```

### Step 6: Deploy to Devnet

Deploy the program to devnet:

```bash
anchor deploy --provider.cluster devnet
```

Expected output:

```
Deploying cluster: https://api.devnet.solana.com
Upgrade authority: ~/.config/solana/id.json
Deploying program "flashshield"...
Program path: target/deploy/flashshield.so
Program Id: F1ashShie1dMEVProtected1Arbitrage11111111

Deploy success
```

The deployment process:
1. Uploads your program binary to Solana
2. Allocates an account to store the program
3. Sets you as the upgrade authority
4. Marks the program as executable

**Cost**: Deploying costs approximately 2-4 SOL on devnet depending on program size.

### Step 7: Verify Deployment

Check that your program is deployed and executable:

```bash
solana program show F1ashShie1dMEVProtected1Arbitrage11111111 --url devnet
```

Expected output:

```
Program Id: F1ashShie1dMEVProtected1Arbitrage11111111
Owner: BPFLoaderUpgradeab1e11111111111111111111111
ProgramData Address: <PROGRAM_DATA_ADDRESS>
Authority: <YOUR_WALLET_ADDRESS>
Last Deployed In Slot: <SLOT_NUMBER>
Data Length: <SIZE_IN_BYTES>
Balance: <SOL_BALANCE>
```

### Step 8: Initialize the Arbitrage Engine

The arbitrage engine must be initialized before use. You can do this via:

**Option A: Using Anchor Test Script**

Create a test script `tests/initialize.ts`:

```typescript
import * as anchor from "@coral-xyz/anchor";
import { Program } from "@coral-xyz/anchor";
import { Flashshield } from "../target/types/flashshield";

describe("Initialize FlashShield", () => {
  const provider = anchor.AnchorProvider.env();
  anchor.setProvider(provider);

  const program = anchor.workspace.Flashshield as Program<Flashshield>;

  it("Initializes the arbitrage engine", async () => {
    const engine = anchor.web3.Keypair.generate();
    
    const params = {
      feeBasisPoints: 30, // 0.3% fee
      minProfitThreshold: new anchor.BN(1000000), // 0.001 SOL minimum profit
      maxSlippage: 200, // 2% max slippage
    };

    const tx = await program.methods
      .initialize(params)
      .accounts({
        engine: engine.publicKey,
        authority: provider.wallet.publicKey,
        systemProgram: anchor.web3.SystemProgram.programId,
      })
      .signers([engine])
      .rpc();

    console.log("Initialized! Transaction:", tx);
    console.log("Engine address:", engine.publicKey.toString());
  });
});
```

Run it:

```bash
anchor test --skip-local-validator --provider.cluster devnet
```

**Option B: Using Frontend**

Once the frontend is deployed and connected to devnet, you can add an initialization UI that calls the initialize instruction.

**Save the Engine Address**: Keep track of the engine account public key. You'll need it for the frontend configuration.

### Step 9: Update Frontend Configuration

Create or update `frontend/.env.production`:

```bash
# Devnet RPC
NEXT_PUBLIC_RPC_ENDPOINT=https://api.devnet.solana.com

# Or Staking Facilities RPC (if you have an API key)
# NEXT_PUBLIC_RPC_ENDPOINT=https://buildstation.stakingfacilities.com/your-api-key

# Program ID (deployed on devnet)
NEXT_PUBLIC_PROGRAM_ID=F1ashShie1dMEVProtected1Arbitrage11111111

# Engine account address (from initialization)
NEXT_PUBLIC_ENGINE_ADDRESS=<YOUR_ENGINE_ADDRESS>

# Cluster
NEXT_PUBLIC_CLUSTER=devnet
```

---

## Frontend Deployment

Deploy the Next.js frontend to a hosting provider. We'll cover Vercel (recommended) and static hosting.

### Option A: Deploy to Vercel (Recommended)

Vercel is the recommended hosting platform for Next.js applications.

**Step 1: Install Vercel CLI**

```bash
npm install -g vercel
```

**Step 2: Login to Vercel**

```bash
vercel login
```

Follow the prompts to authenticate.

**Step 3: Deploy**

From the `frontend/` directory:

```bash
cd frontend
vercel
```

Follow the prompts:
- Set up and deploy? **Y**
- Which scope? **Select your account**
- Link to existing project? **N**
- Project name? **flashshield** (or your choice)
- Directory? **./** (current directory)
- Override settings? **N**

The deployment process:
1. Builds your Next.js application
2. Uploads to Vercel's CDN
3. Provides a deployment URL

Expected output:

```
🔗 Deployed to production:
https://flashshield-xyz.vercel.app
```

**Step 4: Configure Environment Variables**

Add environment variables in the Vercel dashboard:

1. Go to https://vercel.com/dashboard
2. Select your project
3. Settings → Environment Variables
4. Add each variable:
   - `NEXT_PUBLIC_RPC_ENDPOINT`
   - `NEXT_PUBLIC_PROGRAM_ID`
   - `NEXT_PUBLIC_ENGINE_ADDRESS`
   - `NEXT_PUBLIC_CLUSTER`

**Step 5: Redeploy with Variables**

```bash
vercel --prod
```

Your application is now live on devnet!

### Option B: Deploy to Netlify

**Step 1: Install Netlify CLI**

```bash
npm install -g netlify-cli
```

**Step 2: Build the Application**

```bash
cd frontend
npm run build
```

**Step 3: Deploy**

```bash
netlify deploy --prod
```

Follow the prompts to select your team and site name.

### Option C: Static Export to Any Host

For hosting on GitHub Pages, AWS S3, or any static host:

**Step 1: Configure Static Export**

Update `frontend/next.config.ts`:

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: 'export',
  images: {
    unoptimized: true,
  },
};

export default nextConfig;
```

**Step 2: Build Static Files**

```bash
cd frontend
npm run build
```

This creates an `out/` directory with static HTML/CSS/JS files.

**Step 3: Deploy to Your Host**

Upload the contents of `out/` to your hosting provider:

- **GitHub Pages**: Push to `gh-pages` branch
- **AWS S3**: Sync to S3 bucket with website hosting enabled
- **Netlify/Vercel**: Drag and drop the `out/` folder

---

## Connecting to Staking Facilities RPC

For better performance and reliability, use Staking Facilities' RPC infrastructure.

### Step 1: Claim Your API Key

Register at: https://buildstation.stakingfacilities.com/claim_key

Fill out the form:
- Name
- Email
- Project: FlashShield
- Purpose: Cypherpunk Hackathon

You'll receive an API key via email.

### Step 2: Configure RPC Endpoint

Update your frontend environment variables:

```bash
# In .env.production or Vercel dashboard
NEXT_PUBLIC_RPC_ENDPOINT=https://buildstation.stakingfacilities.com/your-api-key-here
```

### Step 3: Verify Connection

Test the connection:

```bash
curl https://buildstation.stakingfacilities.com/your-api-key \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"getVersion"}'
```

Expected response:

```json
{
  "jsonrpc": "2.0",
  "result": {
    "solana-core": "1.18.x"
  },
  "id": 1
}
```

### Benefits of Staking Facilities RPC

- **High Performance**: Optimized infrastructure with low latency
- **Reliability**: 99.9% uptime SLA
- **Priority Support**: Faster transaction processing
- **No Rate Limits**: Suitable for production applications

---

## Testnet Deployment

Testnet is closer to mainnet conditions than devnet. Deploy here for final testing before mainnet.

### Configuration Changes

Update `Anchor.toml`:

```toml
[provider]
cluster = "Testnet"
wallet = "~/.config/solana/id.json"

[programs.testnet]
flashshield = "F1ashShie1dMEVProtected1Arbitrage11111111"
```

Update Solana CLI:

```bash
solana config set --url testnet
```

### Deploy to Testnet

Follow the same steps as devnet deployment:

```bash
# Get testnet SOL
solana airdrop 5 --url testnet

# Deploy
anchor deploy --provider.cluster testnet
```

### Frontend Configuration for Testnet

Update environment variables:

```bash
NEXT_PUBLIC_RPC_ENDPOINT=https://api.testnet.solana.com
NEXT_PUBLIC_CLUSTER=testnet
```

---

## Mainnet Considerations

**Important**: Mainnet deployment involves real funds. Proceed with extreme caution.

### Before Mainnet Deployment

**1. Security Audit**: Have your program audited by professionals
   - [Kudelski Security](https://kudelskisecurity.com/)
   - [Neodyme](https://neodyme.io/)
   - [OtterSec](https://ostersec.com/)

**2. Extensive Testing**: Test thoroughly on devnet and testnet

**3. Bug Bounty**: Consider launching a bug bounty program

**4. Insurance**: Evaluate protocol insurance options

**5. Rate Limiting**: Implement safeguards against abuse

**6. Emergency Procedures**: Plan for pause/upgrade scenarios

### Mainnet Deployment Process

When ready for mainnet:

```toml
# Anchor.toml
[provider]
cluster = "Mainnet"

[programs.mainnet-beta]
flashshield = "YOUR_MAINNET_PROGRAM_ID"
```

```bash
solana config set --url mainnet-beta
anchor deploy --provider.cluster mainnet-beta
```

**Cost**: Mainnet deployment costs real SOL (5-10 SOL typical).

### Mainnet RPC Endpoints

Use a reliable RPC provider:

- **Staking Facilities**: https://buildstation.stakingfacilities.com/
- **Alchemy**: https://www.alchemy.com/solana
- **Helius**: https://helius.dev/
- **QuickNode**: https://www.quicknode.com/

---

## Monitoring and Maintenance

### Transaction Monitoring

Track program usage and health:

```bash
# View recent transactions
solana transaction-history <PROGRAM_ID> --url devnet

# Monitor logs in real-time
solana logs <PROGRAM_ID> --url devnet
```

### Performance Metrics

Monitor key metrics:

1. **Transaction Success Rate**: What percentage of transactions succeed?
2. **Average Execution Time**: How long do transactions take?
3. **Compute Units Used**: Are we optimizing efficiently?
4. **Priority Fees Paid**: Are fees reasonable?

### Analytics Integration

Add analytics to your frontend:

```typescript
// Example: Track arbitrage execution
const trackArbitrage = (opportunity: ArbitrageOpportunity) => {
  analytics.track('Arbitrage Executed', {
    profitPercentage: opportunity.profitPercentage,
    path: opportunity.path,
    timestamp: Date.now(),
  });
};
```

### Error Tracking

Integrate error monitoring:

```bash
npm install @sentry/nextjs
```

Configure in `frontend/sentry.config.js`:

```javascript
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NEXT_PUBLIC_CLUSTER,
});
```

### Program Updates

To upgrade your program:

```bash
# Build new version
anchor build

# Upgrade on devnet
anchor upgrade target/deploy/flashshield.so \
  --program-id F1ashShie1dMEVProtected1Arbitrage11111111 \
  --provider.cluster devnet
```

**Important**: Only the upgrade authority can upgrade the program.

### Backup and Recovery

**Backup Critical Data**:
- Program keypair
- Upgrade authority keypair
- Engine account addresses
- Configuration parameters

**Store Securely**:
- Use hardware wallets for mainnet authorities
- Keep encrypted backups in multiple locations
- Document recovery procedures

---

## Deployment Checklist

Before going live, verify:

**Program**:
- [ ] Program deployed successfully
- [ ] Program ID matches across all configs
- [ ] Engine initialized with correct parameters
- [ ] Upgrade authority secured
- [ ] Emergency pause function tested

**Frontend**:
- [ ] Environment variables configured
- [ ] RPC endpoint working (test with curl)
- [ ] Wallet connection functional
- [ ] Transaction signing works
- [ ] Error handling tested
- [ ] UI displays correctly on mobile

**Infrastructure**:
- [ ] RPC provider selected and configured
- [ ] Monitoring tools set up
- [ ] Analytics tracking implemented
- [ ] Error reporting configured
- [ ] Domain name (if applicable) pointed to deployment

**Documentation**:
- [ ] README updated with deployment URLs
- [ ] User guide available
- [ ] Known issues documented
- [ ] Support channels established

---

## Support Resources

**Solana Documentation**: https://docs.solana.com/

**Anchor Book**: https://book.anchor-lang.com/

**Staking Facilities Support**: Contact through BuildStation platform

**Community**:
- Solana Discord: https://discord.gg/solana
- Anchor Discord: https://discord.gg/anchor
- Solana Stack Exchange: https://solana.stackexchange.com/

---

## Next Steps

After successful deployment:

1. **Announce**: Share your deployment with the community
2. **Gather Feedback**: Listen to early users
3. **Iterate**: Improve based on real-world usage
4. **Scale**: Optimize for higher throughput
5. **Expand**: Add new features and DEX integrations

---

Congratulations! FlashShield is now deployed and accessible to users. Monitor performance closely and respond to any issues promptly.

