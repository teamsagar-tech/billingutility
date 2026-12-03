# Digital Bills Standalone SaaS (`digital-bills`) Rules

> Auto-loaded when working in `digital-bills/`. Complements root `MasterProject/AGENTS.md`.

## 1. Strict SaaS Product Isolation (`bill.retailnode.in` ≠ `digibill.retailnode.in`)
- **`bill.retailnode.in` is a 100% Separate Commercial SaaS Platform**:
  - Serves external third-party merchants, standalone billing stores, and external POS integrations with dedicated tenant accounts in `digital_invoice` (Server 109, `bill-backend`).
  - NEVER merge, redirect, or hijack routes on `bill.retailnode.in` (e.g. never redirect `/t/` to `digibill.retailnode.in`).
- **`digibill.retailnode.in` belongs exclusively to RetailNode ERP (`retailnode-v2`)**:
  - Queries `retailnode_db.SalesBills` and `SaleLineItems` directly with zero database duplication.
- **Live Revenue Protection**: Never alter/drop/lock live `digital_invoice` production tables or disrupt active merchant invoicing.
