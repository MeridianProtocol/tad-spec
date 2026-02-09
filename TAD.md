# TAD: Tokenized Asset Descriptor

**Version:** 1.0  
**Status:** Draft  
**Author:** Meridian Protocol Contributors  
**Created:** 2026-02-08  

## Abstract

A Tokenized Asset Descriptor (TAD) is a structured, machine-readable document that describes a single tokenized real-world asset on a specific blockchain. TADs are designed to be consumed by AI agents, trading bots, and portfolio tools — not human dashboards.

TAD is intentionally minimal. It describes *what an asset is* and *where to find it*, not *what to do with it*. Execution, routing, and strategy are out of scope.

## Conventions

- TAD files are YAML documents.
- One file per token per chain. An asset on 3 chains = 3 TAD files.
- File names MUST be `{token_address}.yaml` (lowercase, checksummed for EVM).
- All timestamps are ISO 8601 UTC.
- All monetary values are USD unless otherwise specified.
- `null` means "unknown" — not "zero" and not "not applicable."

## Schema

### Required Fields

These three fields are the minimum a contributor must provide. Everything else is auto-enriched by CI or optional.

| Field | Type | Description |
|-------|------|-------------|
| `token_address` | `string` | Contract address. Hex for EVM, base58 for Solana. |
| `chain` | `string` | Target blockchain. See [Supported Chains](#supported-chains). |
| `category` | `enum` | Asset class. One of: `treasury`, `credit`, `real_estate`, `commodity`, `equity`. |

### Identity Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `tad_version` | `string` | Auto | Schema version (e.g., `"1.0"`). |
| `canonical_id` | `string` | Contributor or auto | Cross-chain identifier grouping all representations of the same asset (e.g., `"ondo-usdy"`). See [Canonical Identity](#canonical-identity). |
| `name` | `string` | Enriched | Full token name from on-chain or CoinGecko. |
| `symbol` | `string` | Enriched | Token symbol. |
| `decimals` | `integer` | Enriched | Token decimals. |

### Financial Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `apy` | `number \| null` | Enriched | Current annualized yield. `null` for non-yield assets (e.g., gold). |
| `minimum_usd` | `number \| null` | Contributor | Minimum investment in USD. `null` if no minimum or unknown. |
| `liquidity` | `enum \| null` | Enriched | DEX liquidity depth: `high`, `medium`, `limited`, or `null`. |
| `subcategory` | `string \| null` | Contributor | Freeform refinement (e.g., `short_term_treasury`, `gold`, `residential`). |

### Issuer Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `issuer` | `string \| null` | Contributor | Issuing entity name. |
| `issuer_url` | `url \| null` | Contributor | Official website. Used for `.well-known` issuer verification. |
| `docs_url` | `url \| null` | Contributor | Asset documentation link. |
| `audit_url` | `url \| null` | Contributor | Smart contract audit report link. |

### On-Chain Fields (Auto-Enriched)

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `total_supply` | `number` | Enriched | Current total supply in token units. |
| `holder_count` | `integer` | Enriched | Number of unique token holders. |
| `price_usd` | `number` | Enriched | Current USD price per token. |
| `tvl_usd` | `number` | Enriched | Total value locked (supply × price). |

### Tradeability Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `tradeable_on_dex` | `boolean` | Enriched | Can this token be freely swapped on DEXes? Auto-detected by simulating `transfer()` on-chain to check for whitelist restrictions. |
| `access_tier` | `enum` | Enriched | `open`, `kyc_required`, `accredited_only`, or `unknown`. Derived from transfer check + `access_notes`. |
| `access_notes` | `string \| null` | Contributor | Issuer's published eligibility info. Informational only — not interpreted by Meridian. |

### Provenance Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `source.type` | `enum` | Enriched | `issuer-verified`, `issuer`, `community`, `automated`, `oracle`. |
| `source.contributor` | `string` | Auto | GitHub identity of submitter (e.g., `github:ondo-finance`). |
| `source.verified` | `boolean` | Auto | Whether contributor identity is verified via GitHub. |
| `source.issuer_verification.status` | `enum` | Enriched | `verified`, `unverified`, `mismatch`, `not_checked`. See [Issuer Verification](#issuer-verification). |
| `source.issuer_verification.domain` | `string \| null` | Enriched | Domain checked for `.well-known/meridian.json`. |
| `source.issuer_verification.verified_at` | `datetime \| null` | Enriched | When verification last succeeded. |
| `source.submitted_at` | `datetime` | Auto | First submission timestamp. |
| `source.last_enriched` | `datetime` | Auto | Last CI enrichment timestamp. |

### Alerts (Dynamic)

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `alerts` | `array \| null` | Auto | Active alerts from community or CI. Each alert has `type` (`community`, `ci`), `severity` (`high`, `medium`, `low`), `message`, `reported_by`, `reported_at`, and `issue_url`. |

### Metadata Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `description` | `string \| null` | Contributor | Plain-English summary for agent context. |
| `tags` | `string[]` | Contributor | Freeform tags for search (e.g., `["short-term", "us-treasury", "institutional"]`). |
| `related_chains` | `array \| null` | Auto | Cross-chain representations. Each entry has `chain` and `token_address`. |

## Supported Chains

`ethereum`, `base`, `arbitrum`, `polygon`, `solana`, `avalanche`, `optimism`

Additional chains may be added by community PR. A chain is supported when at least one tokenized RWA exists on it with verifiable on-chain data.

## Canonical Identity

Assets that exist on multiple chains share a `canonical_id`. This is a human-readable, kebab-case identifier: `{issuer}-{symbol}` (e.g., `ondo-ousg`, `blackrock-buidl`, `paxos-paxg`).

Rules:
1. If the contributor provides a `canonical_id`, CI validates it matches existing entries for that asset.
2. If omitted, CI auto-generates from `issuer` + `symbol`.
3. The `canonical/` directory in the registry contains auto-generated index files grouping all chain representations by `canonical_id`.
4. Agents query by `canonical_id` to compare the same asset across chains.

## Field Tiers and Freshness

Fields are classified by how often they change, which determines refresh strategy and staleness risk.

| Tier | Fields | Refresh | Staleness Risk |
|------|--------|---------|----------------|
| Static | `token_address`, `chain`, `category`, `decimals` | Never | None |
| Slow | `issuer`, `docs_url`, `audit_url`, `tradeable_on_dex`, `access_tier`, `issuer_verification` | Weekly | Low |
| Medium | `apy`, `minimum_usd`, `access_notes` | Daily CI | Moderate |
| Fast | `price_usd`, `tvl_usd`, `total_supply`, `holder_count` | Daily CI + circuit breaker at trade time | High |
| Instant | `alerts` | Community-triggered | N/A |

Every TAD carries `source.last_enriched`. Agents set staleness thresholds per tier.

## Issuer Verification Protocol

Any contributor can claim `issuer: "BlackRock"`. Without verification, the registry is vulnerable to lookalike attacks. TAD uses domain-based issuer verification:

### How It Works

1. The issuer publishes a JSON file at `{issuer_url}/.well-known/meridian.json`:

```json
{
  "issuer": "Ondo Finance",
  "tokens": [
    { "chain": "ethereum", "address": "0x1b19c19393e2d034d8ff31ff34c81252fcbbee92", "symbol": "OUSG" },
    { "chain": "ethereum", "address": "0x96F6eF951840721AdBF46Ac996b59E0235CB985C", "symbol": "USDY" }
  ]
}
```

2. During CI enrichment, if `issuer_url` is present, CI fetches `{issuer_url}/.well-known/meridian.json`.
3. If the token address appears in the issuer's file → `issuer_verification.status = "verified"`.
4. If the file exists but the token is NOT listed → `status = "mismatch"` (warning tag).
5. If the file doesn't exist → `status = "not_checked"` (neutral).

### Cost to Issuers

One JSON file on their existing domain. Five minutes to set up. No API integration, no account creation, no ongoing maintenance.

## Versioning

TAD uses semantic versioning. Every descriptor carries `tad_version`.

- **Minor versions** (1.0 → 1.1): Add optional fields only. Never breaking.
- **Major versions** (1.x → 2.0): May change existing fields. Breaking.
- **Consumers MUST ignore unknown fields.** A v1.0 consumer safely reads a v1.3 descriptor.
- **Consumers MUST handle missing optional fields.** Treat absent fields as `null`.

## Example

```yaml
tad_version: "1.0"
token_address: "0x1b19c19393e2d034d8ff31ff34c81252fcbbee92"
chain: "ethereum"
category: "treasury"

canonical_id: "ondo-ousg"
name: "Ondo Short-Term U.S. Government Bond Fund"
symbol: "OUSG"
decimals: 18

apy: 4.77
minimum_usd: 5000
liquidity: "limited"
subcategory: "short_term_treasury"

issuer: "Ondo Finance"
issuer_url: "https://ondo.finance"
docs_url: "https://docs.ondo.finance/ousg"
audit_url: null

total_supply: 17523456
holder_count: 524
price_usd: 110.83
tvl_usd: 1942000000

tradeable_on_dex: false
access_tier: "kyc_required"
access_notes: "KYC required via Ondo portal. US accredited investors only."

source:
  type: "community"
  contributor: "github:meridian-contributor"
  verified: true
  issuer_verification:
    status: "not_checked"
    domain: null
    verified_at: null
  submitted_at: "2026-02-08T00:00:00Z"
  last_enriched: "2026-02-08T12:00:00Z"

alerts: null

description: "Tokenized short-term US Treasury fund managed by Ondo Finance. Invests in short-dated US government bonds via BlackRock's SHV ETF."
tags: ["short-term", "us-treasury", "institutional", "kyc-required"]
related_chains: []
```

## License

TAD is published under CC0 1.0 Universal. The specification is in the public domain.
