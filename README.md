![Unified Retail Management Platform](assets/cover.svg)

# Unified Retail Management Platform

Private product · Reviewed 2026-12-17

A receiving team, a store assistant and a buyer need one answer to how much stock is available. A supplier document is evidence for review, not authority to change stock.

**Stack** · Next.js · TypeScript · NestJS · PostgreSQL · Prisma · Redis · BullMQ · Python · pnpm · Turborepo

Email OTP, role checks and session handling are implemented. The repository has API, browser and document tests and a successful CI run was observed during discovery. No live checkout or recovery was tested.

Proprietary source remains private. The assessment reflects source inspection, with no independent production verification.

[GitHub repository](https://github.com/varmaakhil1/retail-platform-showcase)

## Shared inventory

Next.js interfaces share packages for types, validation and API access. The mobile scanner reads barcodes. Back-office services support product media, purchasing, goods receipts, stock counts, batches and expiry. The storefront and delivery interfaces are partial. POS price lookup does not establish a complete till workflow.

![Conceptual diagram · Shared inventory](diagrams/system-architecture.svg)

## Stock transaction

The inventory service groups stock changes and event records in database transactions. A rollback should leave neither an orphan movement nor a misleading event. A useful next test is a repeated receipt submitted during a worker outage.

![Conceptual diagram · Stock transaction](diagrams/data-flow.svg)

## Document review

BullMQ and Redis support asynchronous work. The Python processor handles PDF, OCR and spreadsheet inputs. Review separates uncertain matches from accepted imports. Media processing also has a worker path.

![Conceptual diagram · Document review](diagrams/invoice.svg)

## Service boundaries

Compose defines application services, health checks and backup support. Restore-test scripts are present. Verify restore completeness across database and media together.

![Conceptual diagram · Service boundaries](diagrams/deployment-architecture.svg)

## Architecture assessment

The following trade-offs are a current engineering assessment. Proposed checks describe future work unless execution is recorded above.

### Requirements

Receiving and stock counting must produce an explainable balance across interfaces. Delayed invoice processing should not block an operator scanning a product.

### Technology selection

PostgreSQL transactions suit linked movement and balance changes. Redis and BullMQ isolate slow document work. Synchronous parsing would simplify retries but hold web requests open.

### Decision and alternative

A shared API keeps stock rules in one place. Independent channel databases would permit offline writes at the cost of conflict resolution and reconciliation.

### Data consistency

An outbox records the intent to notify alongside a stock change. Delivery can still repeat. Verify that replaying a receipt creates no duplicate movement and that concurrent counts reject stale assumptions.

### Deployment, signals and scaling

Track queue age, stock discrepancies and rejected imports. Scale document workers independently. Test locked rows and retry storms before raising concurrency.

### Security and recovery

Enforce store scope at the API boundary and limit document access. Test a matched restore of product media and PostgreSQL. Reconcile pending work before resuming the queue.

### Limits and next steps

Verify full POS and storefront journeys. Payment integration, complete ecommerce checkout, loyalty points, employee discounts and cash on delivery remain outside verified scope.

[Synthetic exercise](examples/README.md) · [Decision record](docs/ADR-001.md)
