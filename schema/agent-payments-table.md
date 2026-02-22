# Agent Payments Table Schema

Dataverse table definition for syncing x402 payment data from the AgentRails API. This table mirrors the `x402_payments` database table and provides the foundation for Power BI reporting, model-driven apps, and security role enforcement.

## Table: `ar_agentpayment`

**Display Name:** Agent Payment
**Plural Name:** Agent Payments
**Schema Name:** `ar_agentpayment`
**Ownership:** Organization
**Primary Column:** Payment ID (`ar_paymentid`)

## Columns

| Display Name | Schema Name | Type | Required | Description |
|-------------|-------------|------|----------|-------------|
| Payment ID | `ar_paymentid` | Single line of text (100) | Yes | Primary key (e.g. `pay_abc123`) |
| Resource | `ar_resource` | Single line of text (500) | No | API endpoint path (e.g. `/api/x402/protected/analysis`) |
| Network | `ar_network` | Choice | No | Blockchain network (see choices below) |
| Amount (USDC) | `ar_amountusdc` | Currency | Yes | Payment amount in USDC |
| Payer Address | `ar_payeraddress` | Single line of text (42) | No | Ethereum wallet address of the payer |
| Recipient Address | `ar_recipientaddress` | Single line of text (42) | No | Ethereum wallet address of the recipient |
| Transaction Hash | `ar_transactionhash` | Single line of text (66) | No | On-chain transaction hash (0x + 64 hex chars) |
| Status | `ar_status` | Choice | Yes | Payment status |
| Created At | `ar_createdat` | Date and Time | Yes | When the payment was initiated |
| Settled At | `ar_settledat` | Date and Time | No | When the payment was settled on-chain |
| Agent ID | `ar_agentid` | Single line of text (100) | No | Associated agent identifier |
| Organization ID | `ar_organizationid` | Single line of text (36) | No | Organization GUID from AgentRails |
| Sync Timestamp | `ar_synctimestamp` | Date and Time | Yes | When this record was last synced |

## Choice Columns

### Network (`ar_network`)

| Value | Label | CAIP-2 ID |
|-------|-------|-----------|
| 1 | Arc Testnet | `eip155:5042002` |
| 2 | Base Sepolia | `eip155:84532` |
| 3 | Ethereum Sepolia | `eip155:11155111` |
| 4 | Base Mainnet | `eip155:8453` |
| 5 | Ethereum Mainnet | `eip155:1` |

### Status (`ar_status`)

| Value | Label |
|-------|-------|
| 1 | Pending |
| 2 | Settled |
| 3 | Failed |

## Indexes

| Name | Columns | Purpose |
|------|---------|---------|
| `idx_paymentid` | `ar_paymentid` | Fast lookup by payment ID |
| `idx_status` | `ar_status` | Filter by payment status |
| `idx_createdat` | `ar_createdat` | Sort by date, pagination |
| `idx_network_status` | `ar_network`, `ar_status` | Network + status queries |

## Relationships

| Relationship | Related Table | Type | Description |
|-------------|--------------|------|-------------|
| Agent | `ar_agent` (if created) | Many-to-One | Agent that initiated the payment |

## Views

### Active Payments
- Filter: `ar_status` = Pending OR Settled
- Sort: `ar_createdat` descending
- Columns: Payment ID, Amount, Status, Network, Created At

### Failed Payments
- Filter: `ar_status` = Failed
- Sort: `ar_createdat` descending
- Columns: Payment ID, Amount, Network, Payer, Created At

### Payments by Network
- Group by: `ar_network`
- Columns: Payment ID, Amount, Status, Created At, Settled At

### High-Value Payments
- Filter: `ar_amountusdc` >= 1.00
- Sort: `ar_amountusdc` descending
- Columns: Payment ID, Amount, Payer, Recipient, Transaction Hash, Status

## Column Security

Apply column security profiles to restrict sensitive data:

| Security Level | Columns |
|---------------|---------|
| **High** (Admin only) | `ar_payeraddress`, `ar_recipientaddress`, `ar_transactionhash` |
| **Medium** (Admin + Finance) | `ar_amountusdc` |
| **Standard** | All other columns |

## Notes

- Currency column `ar_amountusdc` uses the system currency. Set your Dataverse environment currency to USD for accurate display.
- `ar_synctimestamp` is set by the Power Automate sync flow, not the API. Use this to detect sync failures.
- The `ar_paymentid` field is the natural key from the AgentRails API. Use it for upsert logic in the sync flow to prevent duplicates.
- Transaction hashes are 66 characters (0x prefix + 64 hex chars). The column length of 66 is intentional.
- Wallet addresses are 42 characters (0x prefix + 40 hex chars).
