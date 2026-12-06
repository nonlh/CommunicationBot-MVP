# Communication Bot — E-commerce Workflow MVP

A technical case study of a deterministic Telegram assistant for product discovery, customer inquiries and order requests.

The project separates conversation handling from catalog data and business rules. It is designed to provide predictable responses without relying on an LLM at runtime.

## Workflow

```text
Customer message / button
        ↓
Intent and product resolution
        ↓
Catalog and availability checks
        ↓
Conversation state machine
        ↓
Request preview and confirmation
        ↓
SQLite persistence → admin notification
```

## Implemented capabilities

- Product search and intent recognition against CSV/XLSX catalog data.
- Availability and variant validation before request confirmation.
- Multi-step conversation flow with cancellation, back navigation and human handoff.
- Persistent state and idempotent request creation to prevent duplicate submissions.
- Notification failure handling and retry.
- Offline simulation and regression tests without Telegram credentials.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Catalog | Data loading, schema checks, product lookup |
| Parser | Intent and product resolution |
| Business core | Dialogue state, availability and request rules |
| Persistence | SQLite transactions and event deduplication |
| Transport | Telegram Bot API via aiogram |
| Validation | Offline simulation and automated tests |

## Technology

Python 3.11+, SQLite, aiogram, RapidFuzz, openpyxl, pytest.

## Scope and limitations

The working MVP creates customer requests, not paid orders or stock reservations. Unknown information is routed to a human instead of invented. Catalog availability depends on the supplied data.

This public repository is a portfolio overview, not a runnable distribution. The current snapshot intentionally excludes source code, original datasets, operational configuration and internal instructions.

## Development approach

AI coding tools assisted implementation and documentation. The project demonstrates requirements decomposition, workflow design, validation of edge cases and review of deterministic business logic.
