# Frontend Architecture

The RecoverAI frontend (`frontend/`) is a React 19 + TypeScript single-page application built with Vite and Tailwind CSS. It serves as the operator console for monitoring recovery cases, inspecting AI/policy decisions, approving escalated actions, and reviewing the audit trail.

---

## Technology Stack (Verified in `frontend/package.json`)

- **Framework:** React `^19.2.8` (`react`, `react-dom`)
- **Language:** TypeScript `~6.0.2`
- **Build & Dev Server:** Vite `^8.2.2`
- **Routing:** `react-router-dom` `^7.18.3`
- **Styling & Icons:** Tailwind CSS `^4.3.3`, `lucide-react` `^1.35.0`
- **Charts:** `recharts` `^3.10.1`
- **Testing & Linting:** Vitest `^4.1.11`, `@testing-library/react` `^16.3.3`, `oxlint` `^1.79.0`

---

## Routing & Pages (`frontend/src/App.tsx`)

| Route | Component | Purpose |
|:---|:---|:---|
| `/` | `Dashboard` | Overview KPIs, priority recovery case card, observed evidence, policy checks, and lifecycle preview |
| `/cases` | `CaseList` | Filterable, paginated table of all recovery cases with status, stage, and AI recommendation |
| `/cases/:id` | `CaseDetail` | Detailed case view: summary, observed evidence, AI recommendation, policy decision, timeline, and Analyze/Execute/Abort actions |
| `/approvals` | `ApprovalQueue` | Queue of `ESCALATED` / `WAITING_APPROVAL` actions awaiting human authorization |
| `/execution` | `ExecutionQueue` | Monitoring view for actions in execution |
| `/verification` | `VerificationQueue` | Queue of actions awaiting or undergoing provider verification |
| `/audit` | `AuditPage` | Searchable, filterable append-only audit log with event detail inspector |
| `/analytics` | `AnalyticsPage` | Recovery rate, verified recovered revenue, outcome breakdown, recommendation provenance, and verification outcomes |
| `/system` | `SystemHealth` | System health status view |
| `/fixtures` | `FixtureHarness` | UI state fixture harness for testing component states |
| `*` | `NotFound` | Fallback 404 route |

---

## API Integration (`frontend/src/api/client.ts` & `frontend/vite.config.ts`)

- In development, `frontend/vite.config.ts` proxies `/api/*` requests to `http://127.0.0.1:8000` and strips the `/api` prefix (`rewrite: (path) => path.replace(/^\/api/, '')`).
- `apiClient` attaches `X-API-Key: import.meta.env.VITE_API_KEY || 'test_frontend_key_default'` to all requests.
- Hooks in `frontend/src/hooks/useApi.ts` wrap `apiClient` calls (`useCases`, `useCase`, `useTimeline`, `useAnalytics`, `useAuditEvents`, etc.).
- Error boundaries (`ErrorBoundary`, `ErrorState`, `AccessBoundary`) handle API errors and missing/unavailable metrics (`UnavailableMetric`).

---

## Additional Console Views

### Approval Queue (`/approvals`)
![Approval Queue](screenshots/approval-queue.png)
*Human-in-the-loop approval queue for high-value or policy-escalated recovery actions.*

### Execution & Verification Queues (`/execution`, `/verification`)
![Execution Queue](screenshots/execution-queue.png)
*Execution monitoring queue tracking provider requests and references.*

![Verification Queue](screenshots/verification-queue.png)
*Verification queue displaying actions awaiting independent `payment_link.paid` confirmation.*
