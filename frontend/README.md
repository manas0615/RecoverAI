# RecoverAI Frontend Console

The `frontend` directory contains the React 19 SPA (Single Page Application) that serves as the operator console for RecoverAI.

## Architecture (Verified in `frontend/package.json`)

- **Framework:** React 19 (`^19.2.8`)
- **Language:** TypeScript (`~6.0.2`)
- **Build Tool:** Vite (`^8.2.2`)
- **Styling:** Tailwind CSS (`^4.3.3`)
- **Routing:** React Router (`^7.18.3`)
- **Charts & Icons:** Recharts (`^3.10.1`), Lucide React (`^1.35.0`)
- **Testing & Linting:** Vitest (`^4.1.11`), Testing Library, Oxlint (`^1.79.0`)

## Key Capabilities

1. **Overview Dashboard (`/`):** Aggregate recovered revenue, revenue at risk, pending approvals, recovery rate, and priority case evidence.
2. **Recovery Cases (`/cases`, `/cases/:id`):** Filterable queue of `payment.failed` cases, observed evidence, AI recommendation provenance, policy decisions, and chronological audit timeline.
3. **Human Approval Queue (`/approvals`):** High-value cases (`> ₹40,000`) and policy-escalated actions awaiting operator approval or abort.
4. **Execution & Verification Queues (`/execution`, `/verification`):** Monitoring for active provider requests and pending `payment_link.paid` verifications.
5. **Audit & Analytics (`/audit`, `/analytics`):** Append-only audit event inspector and recovery/verification analytics.

## API Integration

- In development, `frontend/vite.config.ts` proxies `/api/*` requests to `http://127.0.0.1:8000/*` (stripping the `/api` prefix).
- Requests attach `X-API-Key` from `VITE_API_KEY` (default `test_frontend_key_default`), which must match `FRONTEND_API_KEY` in the root `.env`.

## Quick Start

```powershell
npm install
npm run dev
```

*Ensure the FastAPI backend is running on port `8000` and the SQLite database is seeded.*

## Tests

```powershell
npx vitest run
```

*(Note: On the current checkout, 9 tests pass and 6 tests fail in `CoreJourney.test.tsx` and `FixtureStates.test.tsx` due to mock/router setup drift; see [Limitations](../docs/LIMITATIONS.md).)*
