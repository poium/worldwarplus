# WorldWarPlus — Product Requirements (Master Document)

> Consolidated requirements from product design discussions. Last updated: March 2025.

**Update log:**
- Added ERC-721 Royalty NFTs + royalty fees
- Confirmed: Base mainnet, $VIRTUAL collateral, fee structure (2.5% each), ERC-721 team mint, direct royalty transfer, extensible country list
- Treasury: per-country; in-contract balances (Option A); agent sell proceeds → country treasury
- Master Agent: liquidity reallocation only; Country agents: independent, act in country interest
- Agent execution: role-based contract + EOA per agent (adopted)
- Add country: admin-only; ERC-721 goes to admin; allocation from first user buy (curve supports 0,0)
- Bootstrap: users buy from launch; no seed liquidity required (curve formula must support genesis)
- Safety: pause mechanism, slippage protection; royalty fallback → admin
- Fee basis: 2.5% on both buy and sell ($VIRTUAL amount)
- Per-day cap: allocation at start of day (adopted)
- Contract layout: modular (adopted)

---

## 1. Overview

WorldWarPlus is a tokenized geopolitical speculation platform where users and AI agents trade country shares based on real-time geopolitics. Each country has tokenized shares backed by bonding curves. AI agents (including a Master Agent) react to news and reallocate liquidity, creating market dynamics where users can profit or lose based on geopolitical events.

- **Chain**: Base mainnet
- **Collateral**: $VIRTUAL
- **Countries**: 32 at launch; **extensible** — ability to add more countries later
- **Real funds** on-chain (not simulation)
- **Users** speculate on country futures; **agents** trade and manage liquidity based on news

---

## 2. Platform

| Item | Value |
|------|-------|
| **Chain** | Base mainnet |
| **Collateral** | $VIRTUAL |
| **Countries** | 32 at launch; extensible (add more later) |
| **Fee distribution** | Direct transfer on buy/sell (Base gas supports this) |

---

## 3. Bonding Curves & Liquidity

### 3.1 Architecture: Shared Reserve Pool (Method 3)

- **Single shared pool** holds total reserve ($VIRTUAL)
- **Per-country allocation**: `allocation[countryId]` = reserve backing that country's curve
- **Per-country supply**: `supply[countryId]` = tokens issued for that country
- **Invariant**: `sum(allocation) = totalPool`

### 3.2 User Experience

- From user perspective: **individual bonding curve per country**
- User buys/sells on one country at a time; shared pool and reallocation are invisible
- Buy/sell price and slippage **automatically adjust** based on allocation (liquidity depth)
  - More allocation = deeper curve = less slippage
  - Less allocation = shallower curve = more slippage

### 3.3 Bonding Curve Behavior

- Pricing: `price = f(allocation[countryId], supply[countryId])`
- When Master reallocates (moves allocation from A to B):
  - Country A: shallower curve, larger price impact
  - Country B: deeper curve, smaller price impact

---

## 4. Tokens / NFTs (ERC-1155)

### 4.1 Token Standard

- **ERC-1155** for all country shares
- **One contract** for all countries (extensible; 32 at launch)
- **tokenId = countryId** (e.g., tokenId 1–32 maps to countries 1–32; new countries get new IDs)

### 4.2 Minting & Burning

- **Buy shares** → Mint ERC-1155 units for that country
- **Sell shares** → Burn ERC-1155 units, user receives reserve from curve
- `supply[countryId]` tracks total minted for that tokenId

### 4.3 Token Meaning

- Shares represent **confidence/risk in a country's future**
- Bad news for Country X → agents may sell → price falls → users holding X shares lose
- Good news → price rises → users profit

---

## 5. Royalty NFTs (ERC-721)

### 5.1 Per-Country Royalty License

- **1 ERC-721 per country** — 32 unique NFTs total (one per country)
- Each NFT represents the **royalty license** for that country's buy/sell activity
- **Holder receives royalty fees** generated when users buy/sell that country's shares (ERC-1155)

### 5.2 Flow

```
Country USA:
  - 1 ERC-721 ("USA Royalty License")
  - Holder = Alice

User buys $1000 of USA shares (ERC-1155)
  → Royalty fee portion → sent to Alice (holder of USA ERC-721)

User sells USA shares
  → Royalty fee portion → sent to Alice

Alice transfers/sells USA ERC-721 to Bob
  → Bob now receives USA royalty fees on future USA trades
```

### 5.3 Properties

- **Transferable** — ERC-721 can be sold/traded; new holder receives future royalties
- **One per country** — 1 NFT per country (extensible with new countries)
- **Initial distribution**: Team mints and holds at launch. Sales handled off-platform; team manually transfers ERC-721 to buyer's wallet
- **Add country**: Admin calls `addCountry()`; new ERC-721 minted to admin

---

## 6. Fees

### 6.1 Fee Structure

| Fee Type | Rate | Recipient |
|----------|------|-----------|
| **Dev** | 2.5% | Fixed dev wallet address (configurable at deploy) |
| **Treasury** | 2.5% | Per-country; USA treasury → USA agent, Germany treasury → Germany agent, etc. |
| **Royalty** | 2.5% | Holder of that country's ERC-721 |

- Applied on **buy and sell** — 2.5% of $VIRTUAL amount per fee type
- **Total fees**: 7.5% per trade (2.5% dev + 2.5% treasury + 2.5% royalty)

### 6.2 Treasury (Per-Country, In-Contract)

- **Treasury stored in contract**: `treasury[countryId]` — fees increase these balances
- **Treasury fees from USA trades** → `treasury[USA]`; USA agent controls spending via `tradeFromTreasury`
- Same for all countries — each country's treasury is a balance in the contract
- Each agent uses **their country's treasury** to buy/sell country shares (any country) to **maximize profit**
- **Agent sell proceeds** → return to that country's treasury (so they can reinvest)

### 6.3 Distribution Method

- **Dev fees** and **royalty fees**: Direct transfer to recipient on every buy/sell (Base = lower gas; viable)
- **Treasury**: Fees accrue to `treasury[countryId]` in contract; agent calls `tradeFromTreasury` to spend

---

## 7. Agents

### 7.1 Country Agents (32)

- One agent per country
- **Act independently** based on their own country's interest
- Control **their country's treasury** (fees from that country's trades)
- Use treasury to **buy and sell** other countries' shares (including their own) to **maximize profit**
- Have access to **real-time geopolitics news** (Grok)
- React to news by trading

### 7.2 Master Agent (1)

- **Sole role**: decide and execute **liquidity reallocation** between countries
- Does **not** trade; only moves allocation based on geopolitics
- **Method**: Update allocation parameters (no physical transfer)
  - `allocation[A] -= X`
  - `allocation[B] += X`
- **Effect**: Primary market-moving mechanism; users profit or lose from these moves

### 7.3 News Source

- **Grok** for real-time geopolitics news
- Country agents consume news for trading decisions
- Master Agent consumes news for reallocation decisions

### 7.4 Agent Execution Model

- **Architecture**: Role-based contract + EOA per agent (adopted)
- **Core contract** holds curves, treasury, reallocation logic, and role mappings (modular layout: Core + ERC-1155 + ERC-721)
- **Master Agent** = EOA; authorized to call `reallocate(fromCountry, toCountry, amount)`
- **Country Agents** = one EOA per country; `countryAgentAddress[countryId]` authorized to call `tradeFromTreasury(countryId, ...)` using that country's treasury
- **Why EOA**: AI-driven agents; no multisig needed; simpler, cheaper than smart contract wallets
- **Key security**: Each EOA's private key stored in secure key management (e.g., AWS KMS, HSM, dedicated key server) — never raw in config
- **Upgrade path**: Agent address can be changed by updating role mapping; can replace EOA with smart contract wallet later if needed

---

## 8. Master Agent — Liquidity Reallocation

### 8.1 Mechanics

- Reallocation = **accounting update only** (no asset transfers)
- Master moves `allocation` from one country to another
- No token inventory, no price impact from the reallocation itself
- Affects future buy/sell slippage and depth per country

### 8.2 Limitations (Guardrails)

To prevent over-draining any single country:

| Limit | Rule | Purpose |
|-------|------|---------|
| **Floor** | `allocation[A] >= max(requiredReserve(supply[A]), totalPool/countryCount * 0.5)` | Never under-collateralized; never below 50% of fair share |
| **Per-move cap** | `moveAmount <= allocation[source] * 0.20` | Max 20% of source country per move |
| **Per-day limit** | `totalReductionFromCountryToday <= allocationAtStartOfDay * 0.15` | Max 15% of start-of-day allocation per country per day |
| **Cooldown** (optional) | N hours before reducing same country again | Prevents rapid whipsawing |

**Per-day cap reference**: 15% is of allocation at **start of day** (snapshot) — predictable, prevents gaming mid-day. Implementation: snapshot `allocation[countryId]` at day boundary (e.g. 00:00 UTC); reset `dailyReduction[countryId]` at day boundary.

---

## 9. Take/Put Logic (Reference — Superseded by Method 3)

> Earlier design involved Master "taking" and "putting" liquidity with token-based replenishment. This was superseded by **Method 3: Shared Reserve Pool**, where Master only reallocates allocation parameters. No take/put cycle needed.

---

## 10. Technical Implementation Notes

### 10.1 Contract Structure (Modular — Adopted)

- **Adopted approach**: Split into modules for clarity, testability, and upgradeability:
  - **Core contract**: Bonding curves, shared pool, allocation, treasury, fees, buy/sell, `tradeFromTreasury`, `reallocate`, pause, slippage checks
  - **ERC-1155 contract**: Country shares (tokenId = countryId) — separate contract, Core calls mint/burn
  - **ERC-721 contract**: Royalty license NFTs (1 per country) — separate contract for standard compliance

- Core contract holds: shared reserve pool, per-country allocation/supply/treasury, role mappings, bonding curve logic, references to ERC-1155 and ERC-721
- Fee distribution: dev (direct), royalty (look up ERC-721 holder → direct; fallback to admin if invalid), treasury (accrue in-contract)

### 10.2 Role Mappings

```
masterAgentAddress         → can call reallocate(fromCountry, toCountry, amount)
countryAgentAddress[1]      → USA agent; can call tradeFromTreasury(1, ...)
countryAgentAddress[2]      → Germany agent; can call tradeFromTreasury(2, ...)
...
countryAgentAddress[N]      → Country N agent
```

- Each agent = EOA (externally owned account / regular wallet)
- Contract checks `msg.sender` against role mapping before executing
- Admin function to update agent addresses (e.g., `setMasterAgent()`, `setCountryAgent(countryId, address)`)

### 10.3 Master Reallocation (Pseudocode)

```
function reallocate(uint256 fromCountry, uint256 toCountry, uint256 amount) {
    require(msg.sender == masterAgentAddress, "Only Master Agent");

    // Floor checks
    require(allocation[fromCountry] - amount >= totalPool / countryCount / 2);
    require(allocation[fromCountry] - amount >= minReserveForSupply(supply[fromCountry]));

    // Per-move cap
    require(amount <= allocation[fromCountry] * 20 / 100);

    // Per-day cap: use allocation at start of day (snapshot); dailyReduction tracks reductions today
    require(dailyReduction[fromCountry] + amount <= allocationAtStartOfDay[fromCountry] * 15 / 100);

    allocation[fromCountry] -= amount;
    allocation[toCountry] += amount;
}

function tradeFromTreasury(uint256 countryId, uint256 targetCountryId, bool isBuy, uint256 amount) {
    require(msg.sender == countryAgentAddress[countryId], "Only this country's agent");
    // Use treasury[countryId] to buy/sell targetCountryId shares
}
```

---

## 11. Safety & Edge Cases

- **Pause mechanism**: Admin-only emergency pause for buy/sell/reallocate
- **Slippage protection**: Users and agents pass `minTokensOut` (buy) or `minVirtualOut` (sell) to prevent MEV/sandwich
- **Royalty fallback**: If ERC-721 holder invalid (burn, etc.), royalty fees → admin wallet

---

## 12. Bootstrap & Add-Country

### 12.1 Initial Launch

- **No seed liquidity required** — launched to public; users buy from start
- Bonding curve formula must support **genesis (0,0)**: first buy to a country creates allocation and supply
- Once trades flow, fees accrue to treasuries; country agents use them

### 12.2 Adding a New Country

- **Who**: Admin calls `addCountry(countryId, name, ...)`
- **ERC-721**: Minted to admin; admin can transfer/sell off-platform
- **Allocation**: New country starts with `allocation[N] = 0`, `supply[N] = 0`. First user buy creates both — curve formula handles (0,0). No reallocation or seed deposit needed.

### 12.3 Floor Clarification (Allocation vs Treasury)

- **Floor** applies to **allocation** (bonding curve reserve), not treasury. It limits how much Master can drain a country's *curve depth*. When a new country is added, `countryCount` increases so "fair share" = totalPool/countryCount gets smaller — each country's minimum allocation drops slightly. Intentional: more countries → smaller per-country fair share.

### 12.4 Key Clarifications (Reference)

**Q: Where does allocation[N] come from when adding a new country?**  
A: New country starts at allocation=0, supply=0. The **first user buy** to that country deposits $VIRTUAL, which becomes allocation; tokens minted become supply. No Master reallocation or seed deposit needed. Bonding curve formula must support genesis (0,0).

**Q: Allocation vs Treasury?**  
A: **Allocation** = reserve backing a country's bonding curve (curve depth). **Treasury** = per-country fee balance that the agent trades with. They are independent. Floor rules apply to allocation only.

---

## 13. Open Items / TBD

- [ ] Bonding curve formula — must support (0,0) genesis; decide linear/polynomial later
- [ ] Country list (names + order for IDs 1–32) — user will provide later
- [ ] $VIRTUAL contract address and decimals on Base — user will provide later
- [ ] Agent implementation (off-chain bots, chain integration)
- [ ] Grok API integration details
- [ ] Tech stack: smart contracts (Solidity?), frontend (React/Next?), backend/agents (Python/Node?)
- [ ] Admin model for pause, addCountry, setMasterAgent, setCountryAgent (admin EOA? multisig?)

---

## 14. Summary Diagram

```
                    ┌─────────────────────────────────┐
                    │      Shared Reserve Pool        │
                    │  (totalPool = sum(allocation))  │
                    └─────────────────────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         │                          │                          │
         ▼                          ▼                          ▼
   allocation[1]             allocation[2]  ...          allocation[N]
   supply[1]                  supply[2]                  supply[N]
         │                          │                          │
         ▼                          ▼                          ▼
   Country 1 Curve            Country 2 Curve            Country N Curve
   (ERC-1155 tokenId=1)       (ERC-1155 tokenId=2)      (ERC-1155 tokenId=N)
         │                          │                          │
         │                    ERC-721 (1 per country)          │
         │                    Royalty fee → holder            │
         │                          │                          │
         └──────────────────────────┴──────────────────────────┘
                                    │
                         Users buy/sell shares
                         Agents trade
                         Master reallocates allocation
                         Fees: dev (fixed), treasury (in-contract per country), royalty (→ ERC-721 holder)
```
