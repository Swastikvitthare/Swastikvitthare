# OCASIA

> Commerce Operations Platform

[Portfolio](../../README.md) · [Project directory](../README.md)

| Field | Detail |
| :-- | :-- |
| Maturity | Private repository · Development |
| Technology | Next.js · TypeScript · Supabase · PostgreSQL · Gemini |
| Archive ID | 17 |

## Product brief

A multi-tenant business workspace for product sellers, bringing inventory, orders, catalogue management and storefront publishing together.

## Capability map

- Account authentication, workspaces and team roles
- Product variants, SKU management and stock reservations
- Order records, storefront drafts and previews
- AI-assisted product text, service enquiries and test-mode billing

## Architecture overview

```text
Next.js application → authenticated workspace → Supabase/Postgres → business-scoped records and private storage.
```

## Evidence and release boundary

Repository documentation describes implemented modules and test procedures. Marketplace and shipping adapters are not live; billing is test-mode. Provider configuration and production validation remain necessary.

## Related workstreams

- **TenantCore** — Business workspaces and account isolation (Module)
- **AccessMatrix** — Team invitations, roles and permissions (Module)
- **CatalogFlow** — Product catalogue, variants and SKU management (Module)
- **StockGuard** — Inventory counts, reservations and release workflows (Module)
- **OrderFlow** — Order records, lifecycle and operations (Module)
- **CustomerDesk** — Customer records and business workspace tools (Module)
- **Storefront Studio** — Storefront drafts, previews and publishing (Module)
- **Commerce Studio AI** — AI-assisted product content with human review (Module)
- **ChannelBridge** — Marketplace mapping and adapter architecture (Development)
- **ParcelDesk** — Shipment draft preparation (Module)
- **BillingCore** — Test-mode subscription and webhook workflows (Development)
- **EnquiryDesk** — Service enquiries and notification workflows (Development)
- **OpsConsole** — Platform administration and operational metrics (Module)
