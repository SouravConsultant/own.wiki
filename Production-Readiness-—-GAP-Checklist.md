# Production Readiness — GAP Checklist

**Project**: LFI Open Finance Platform (`product_base_app`)  
**Branch**: `RAK-Demo`  
**Last Updated**: 2026-05-16  
**Purpose**: Tracks every gap that **must be closed** before any production deployment or regulatory sign-off.

---

## Status Legend

| Symbol | Meaning |
|--------|---------|
| [ ] | Not started |
| [~] | In progress |
| [x] | Complete |
| [!] | Blocker — cannot proceed to production without this |

---

## PRIORITY 1 — Security Critical (Must Fix Before Any Production Deployment)

These are non-negotiable. Any one of these gaps constitutes a production-blocking security failure.

### Authentication & Admin Access

- [ ] **[!] Replace demo admin auth stub with real credential verification**
  - File: `apps/of_adapter/lib/of_adapter_web/controllers/admin_auth_controller.ex`
  - Current state: accepts any email + self-selected role with zero credential check
  - Required: bcrypt password verification (`bcrypt_elixir` dep), account lockout after N failures
  - Risk: Complete platform compromise via unauthenticated admin access

- [ ] **[!] Implement bcrypt password hashing (cost 12)**
  - Add `{:bcrypt_elixir, "~> 3.0"}` to `apps/of_adapter/mix.exs`
  - Store hashed passwords in `admin_users` DB table
  - Implement registration + login + password reset flows
  - Risk: Cannot onboard real admin users; PCI DSS non-compliant

- [ ] **[!] Implement MFA / 2FA for all admin access**
  - Add `{:pot, "~> 1.0"}` for TOTP (RFC 6238 — Google/Microsoft Authenticator)
  - Wire SMS OTP via Azure Communication Services or Twilio
  - Enforce MFA on every admin session (not optional)
  - Risk: Violates CBUAE and internal access policy commitments

- [ ] **[!] Implement Azure AD (Entra ID) SSO for admin portal**
  - SAML 2.0 / OIDC federation with bank corporate AD
  - Conditional Access: MFA mandatory, compliant device check, location policies
  - Risk: Admin portal not integrated with bank's identity infrastructure

- [ ] **[!] Implement RBAC permission enforcement**
  - Current: `role` field stored in `user.ex` but no permission gate on any route/action
  - Required: Permission matrix for each role (Super Admin, Compliance Officer, Operations, Auditor, Developer, Support)
  - Enforce via Plug or LiveView `handle_params` on every admin route
  - Risk: Any user with any role can perform any action — privilege escalation

- [ ] **[!] Implement maker-checker (4-eyes) workflow**
  - Required for: role/group creation, privilege escalation, parameter changes, purge approvals
  - Requestor submits → Approver reviews → Approval persisted to audit log → Change effective
  - Risk: Direct RFP contractual failure; CBUAE access control requirement

### Secrets & Encryption

- [ ] **[!] Integrate Azure Key Vault for all secrets**
  - Current: All secrets in plain environment variables (`OF_ADAPTER_SECRET_KEY_BASE`, `DATABASE_URL`, etc.)
  - Required: Add Azure Key Vault client; load secrets at runtime from Key Vault
  - Remove all secrets from `runtime.exs` env var reads
  - Risk: Credential exposure; PCI DSS Level 1 non-compliance

- [ ] **[!] Implement field-level AES-256 encryption for PII**
  - Current: `consent_schema.ex`, `user.ex` — plain Ecto fields; no encryption wrapper
  - Required: Add `{:cloak_ecto, "~> 1.3"}` or custom AES-256 Ecto type
  - Fields: account numbers, customer IDs, IBANs, any financial PII
  - Risk: PCI DSS and UAE PDPL data protection violation

- [ ] **[!] Implement log masking for sensitive data**
  - Current: Logger emits raw correlation IDs; no PII scrubbing
  - Required: Custom Logger formatter that tokenises/masks account numbers, IBANs, customer IDs, auth tokens
  - Risk: PII exposure in log stores; CBUAE audit finding

### Audit Trail

- [ ] **[!] Persist audit events to append-only DB table**
  - Current: `audit/publisher.ex` emits telemetry events only; `Audit.Consumer` forwards to SIEM via HTTP but does NOT write to DB
  - Required: Create `audit_events` DB table (append-only, no updates/deletes); write every consent lifecycle event, access event, parameter change, admin action
  - Add RS256 signing on audit records for tamper-evidence
  - Risk: CBUAE compliance failure; no tamper-evident audit trail for regulatory review

---

## PRIORITY 2 — FAPI 2.0 Compliance (Required for CBUAE Open Finance Go-Live)

These gaps prevent CBUAE certification and OZONE API Hub connectivity in production.

### Missing FAPI 2.0 Components

- [ ] **[!] Implement JARM (JWT Auth Response Mode)**
  - RFC 9101 / FAPI 2.0 requirement
  - Authorization responses must be signed JWTs, not plain redirects
  - No JARM signing found anywhere in authorization response flow

- [ ] **[!] Implement PKCE S256 (RFC 7636)**
  - Required by FAPI 2.0 Advanced
  - `code_challenge` and `code_challenge_method` handling absent from token exchange code
  - Without this, authorization code interception attacks are possible

- [ ] **[!] Implement DPoP token binding (RFC 9449)**
  - Required by FAPI 2.0 Advanced profile
  - DPoP proof validation not found anywhere in codebase
  - Without this, access tokens are not sender-constrained

- [ ] **[!] Fix token algorithm — ES256 → RS256/PS256**
  - Current: `token/issuer.ex` uses ES256
  - Required: RS256 or PS256 as stated in RFP and CBUAE OFTF spec
  - All existing tokens would be rejected by OZONE JWKS validation

- [ ] **[!] Fix access token lifetime — 3600s → 300s**
  - Current: `token/issuer.ex` TTL default = 3600 seconds (1 hour)
  - Required: 5-minute (300s) access token lifetime per FAPI 2.0 Advanced + CBUAE spec
  - Risk: Non-compliant with CBUAE Open Finance Standards v2.1

- [ ] **Implement Private Key JWT client authentication (RFC 7523)**
  - TPPs must authenticate to `/token` endpoint using signed JWT (not client_secret)
  - `trust/store.ex` loads CA bundle but no Private Key JWT auth plug found

- [ ] **Wire mTLS enforcement plug**
  - `Trust.Store` GenServer and `verify_cert/1` exist but no mTLS enforcement plug wired in router pipeline
  - All OZONE-facing routes require mTLS at transport layer

- [ ] **Implement refresh token rotation**
  - Current: No refresh token issuance or rotation logic in `token/issuer.ex`
  - Required: Refresh tokens issued at consent authorisation; rotated on each use

- [ ] **Enforce TLS 1.3 minimum in Bandit config**
  - Current: HSTS header set; `tls_certificate_check` dep present but minimum TLS version not configured in Bandit
  - Required: Set `:minimum_tls_version` in Bandit options; reject TLS 1.0 and 1.1

---

## PRIORITY 3 — Data Isolation & Multi-Tenancy

- [ ] **[!] Implement `org_id` / tenant partitioning on all Ecto schemas**
  - Current: No `org_id` on any schema; `user.ex` has `organization` field only
  - Required: Add `org_id` foreign key to all data-bearing schemas; enforce in all queries via Ecto query scope
  - Without this, multi-tenant deployment would result in cross-tenant data exposure

- [ ] **Implement DB schema-per-tenant for physical isolation**
  - Required for clients requiring physical (not just logical) isolation per RFP commitment
  - Tenant router to select correct schema at query time

- [ ] **Implement account identifier tokenisation**
  - Current: Account IDs returned as plain strings in `core_banking.ex` and `canonical/account.ex`
  - Required: Tokenise account identifiers before returning in any API response
  - Risk: CBUAE data minimisation requirement violation

---

## PRIORITY 4 — Feature Completeness (Required for Full RFP Compliance)

### Data Management

- [ ] **Implement data purging and archival module**
  - Admin UI: configurable retention periods, trigger purge, view purge reports (start/end time, records purged)
  - Background job: Oban worker for scheduled purging (dep already added, no worker modules)
  - Archive to cold storage before deletion
  - Required by RFP with screenshots

- [ ] **Implement data export utility for exit/migration**
  - JSON, CSV, and DB dump formats
  - Required for exit strategy / decommission per RFP section 9.6

### Notification Service

- [ ] **Implement email notification service**
  - Add `{:swoosh, "~> 1.16"}` to `mix.exs`
  - Configure SMTP adapter (Azure Communication Services)
  - Events: consent request, authorisation, revocation, expiry warning, system alerts
  - Customisable templates via admin UI

- [ ] **Implement SMS notification service**
  - Add `{:ex_twilio, "~> 0.9"}` or Azure Communication Services SMS
  - Events: OTP delivery, consent alerts

- [ ] **Implement push notifications (FCM / APNs)**
  - Required for mobile SDK integration
  - Blocked on mobile SDK implementation

- [ ] **Implement Oban worker modules**
  - `oban` dep is added; no worker modules exist
  - Required workers: `ConsentExpiryWorker`, `PurgingWorker`, `NotificationWorker`, `ReportSchedulerWorker`

### Reporting

- [ ] **Wire reporting to real DB queries**
  - Current: `reporting_live.ex` uses hardcoded fixture data
  - Required: Replace all fixture data with live Ecto queries
  - Add CSV and PDF export (`Phoenix.LiveView.send_download/3`)
  - Add scheduled report delivery via email (Oban cron worker)

### White-Labelling

- [ ] **Implement tenant-specific theming engine**
  - Current: Logo, colour scheme hardcoded in Tailwind config
  - Required: Per-tenant branding config (logo URL, primary colour, font, custom domain CNAME)
  - Apply theme from DB/settings at request time

### Extensibility / Webhooks

- [ ] **Implement webhook framework**
  - HTTPS POST with HMAC-SHA256 request signing
  - Exponential backoff retry with dead-letter queue
  - Events: consent lifecycle, data retrieval events, auth events
  - Admin UI for webhook endpoint registration

---

## PRIORITY 5 — Infrastructure & DevOps (Required for Production Deployment)

### Containerisation

- [ ] **[!] Create Dockerfile for each OTP application**
  - `of_adapter`, `of_iam`, `of_esb` each need a production Dockerfile
  - Multi-stage build: compile → release → minimal runtime image
  - Currently no Dockerfile anywhere in repo

- [ ] **[!] Create Kubernetes manifests / Helm charts**
  - AKS Deployment, Service, ConfigMap, Secret, HPA, PodDisruptionBudget per app
  - NetworkPolicy for zero-trust pod-to-pod communication
  - No k8s or Helm config exists in repo

- [ ] **Create Azure IaC (Terraform)**
  - AKS cluster, PostgreSQL Flexible Server, Key Vault, API Management, Service Bus
  - Zero Azure Bicep/Terraform/ARM in repo

### CI/CD Pipeline

- [ ] **[!] Create Azure DevOps / GitHub Actions CI/CD pipeline**
  - Stages: Build → SAST (SonarQube) → Unit Tests → Integration Tests → Container Scan (Trivy) → Deploy UAT → Smoke Tests → Production (Blue-Green)
  - Currently no pipeline YAML in repo

- [ ] **Add Trivy container image scanning**
  - No HIGH or CRITICAL CVEs permitted in production images
  - Must run in CI pipeline on every build

- [ ] **Add Dependabot YAML (`.github/dependabot.yml`)**
  - Weekly dep updates for Hex (Elixir), Docker
  - Currently absent

- [ ] **Add `mix audit` to CI pipeline**
  - `mix hex.audit` or `mix audit` step to catch known vulnerable deps

### Monitoring Infrastructure

- [ ] **Deploy PromEx / Prometheus / Grafana stack**
  - `PromEx` dep not in `mix.exs`; `/metrics` endpoint exists but minimal
  - Export BEAM VM metrics (scheduler utilisation, process count, message queue)
  - Add `of_iam` and `of_esb` metrics endpoints (only `of_adapter` has one)

- [ ] **Wire SLI alerting (p95 > 1s, error rate > 1%, consent expiry spike)**
  - Prometheus alerting rules; PagerDuty / Opsgenie integration

### OZONE / OFTF Production Connectivity

- [ ] **[!] Complete OFTF onboarding — generate production certificates**
  - Transport cert (mTLS), signing cert, encryption cert
  - Currently blocked on CBUAE cert issuance (Phase 3 infra blocker)

- [ ] **[!] Execute mTLS handshake validation against OFTF pre-prod**
  - Run `openssl s_client` per mTLS runbook
  - Currently blocked on pre-prod environment provisioning

- [ ] **[!] Run and pass k6 load test against pre-prod**
  - k6 script exists (`test/load/k6_baseline.js`)
  - p95 < 500ms; error rate < 1% thresholds must pass
  - Currently blocked on pre-prod deployment

- [ ] **[!] DC3 OZONE conformance testing**
  - Run OZONE Connect Test Suite — DC3 compliance
  - Currently blocked on pre-prod environment

- [ ] **[!] DC3 penetration testing by CREST-accredited party**
  - Required for production sign-off

### Production Connectors

- [ ] **[!] Implement real Core Banking connector (ISO 20022 / gRPC)**
  - Current: `CoreBanking` mock connector returns fixture data
  - Required: Real protocol implementation to bank's CBS

- [ ] **[!] Implement real Cards connector (REST / ISO 8583)**
  - Current: `Cards` mock connector returns fixture data

- [ ] **[!] Implement real Transactions connector**
  - Current: `Transactions` mock connector returns fixture data

---

## PRIORITY 6 — Governance & Documentation

- [ ] **ADR sign-off — ADR-001 through ADR-005**
  - All 5 ADRs in "Proposed" state; require Architecture Lead, Security Lead, Platform Lead, Product Owner sign-off
  - Cannot close Phase 1 without this

- [ ] **CBUAE sandbox FAPI 2.0 conformance certification**
  - Run OIDF FAPI 2.0 Conformance Suite against platform
  - Required before any production OZONE connectivity

- [ ] **Write User Guide, Admin Guide, Integration Guide**
  - English; version-controlled; PDF versions available

- [ ] **Write Troubleshooting Guide**
  - Error codes, resolution steps, decision trees

- [ ] **Complete API documentation**
  - Full OpenAPI 3.0 spec (all DC3 endpoints); Swagger UI with auth examples; full error catalogue

- [ ] **SLA / contract finalisation with RAK Insurance**
  - Availability SLA (99.9%), support SLAs, penalty clause schedule, DPA agreement

- [ ] **Annual pen-test report (CREST-accredited)**
  - Required for OWASP ASVS Level 2 claim and PCI DSS Level 1

---

## Production Readiness Gate Summary

| Gate | Criteria | Status |
|---|---|---|
| **Security Gate** | Admin auth, bcrypt, MFA, RBAC, Key Vault, PII encryption, audit DB, log masking | ❌ Not ready |
| **FAPI 2.0 Gate** | JARM, PKCE S256, DPoP, RS256 token, 300s TTL, mTLS enforcement, Private Key JWT | ❌ Not ready |
| **Data Isolation Gate** | `org_id` on all schemas, tokenisation, field encryption | ❌ Not ready |
| **DevOps Gate** | Dockerfile, k8s manifests, CI/CD pipeline, Trivy scan | ❌ Not ready |
| **OZONE Gate** | OFTF certs, mTLS validated, DC3 conformance test, pen-test | 🚧 Blocked on infra |
| **Backend Connectors Gate** | Real CBS/Cards/Transactions connectors | ❌ Not ready |
| **Compliance Gate** | ADR sign-off, FAPI conformance cert, pen-test report, User Guide | ❌ Not ready |

**Overall Production Readiness: ❌ NOT PRODUCTION READY**  
Estimated remaining work: Phase 3 infra unblocking + 3–4 months of engineering for Priority 1–5 gaps.

---

*Generated 2026-05-16. Review and update weekly during engineering governance.*
