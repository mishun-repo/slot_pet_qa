# Agentic AI QA Pipeline (`slot_pet_qa`)

End-to-end **AI-assisted QA automation & orchestration framework** for [`slot_pet_project`](https://github.com/mishun-repo/slot_pet_project) (React + TypeScript slot client and Express + TypeScript backend), built with **Playwright**, **TypeScript**, **VS Code Continue + MCP**, and **GitHub Actions + Gitleaks**.

This repository is intentionally **isolated from the System Under Test (SUT)** to follow enterprise DevSecOps separation: product code stays read-only, while all QA contracts, test suites, and CI quality gates live independently here.

---

## Architecture & Workflow

```mermaid
flowchart LR
    A["Jira Ticket URL"] --> B["Continue Agent (DeepSeek / Gemini Fallback)"]
    B -->|"01/02/03 Rules"| C["Google Sheets: TestCases"]
    B -->|"POM + Fixtures"| D["Playwright API & E2E Tests"]
    D --> E{"Failure Triage"}
    E -->|"Test / Locator Issue (max 2 retries)"| D
    E -->|"Product Defect"| F["Jira Bug + BugLog + test.fail() Regression"]
    D --> G["GitHub PR (Least-Privilege PAT)"]
    F --> G
    G --> H["CI Gate 1: Gitleaks Secret Scan"]
    H --> I["CI Gate 2: Boot SUT & Run Playwright"]
    I --> J["Branch Protection Merge to main"]
```

### 1. AI Orchestration & Guardrails (`.continue/`)
Instead of ad-hoc prompting, the Continue agent operates under strict versioned contracts:
* **`.continue/prompts/qa-pipeline.md`** — 6-stage closed-loop workflow:
  1. Ticket & SUT code reconnaissance (`jira` MCP + read-only SUT inspection).
  2. Structured test design & sync to **Google Sheets** (`google-sheets` MCP).
  3. Feature branch creation (`qa/<KEY>-auto`) & **Playwright** test generation (`playwright` MCP for live DOM/network inspection).
  4. Autonomous execution & root-cause triage (max 2 self-fix attempts for test issues; real defects escalate to bug logging).
  5. **Bug-to-Regression loop**: logs a Jira `Bug` + `BugLog` entry and generates an isolated `tests/regression/bug-<KEY>.spec.ts` marked with `test.fail()`.
  6. Typechecking, full suite validation, and PR creation (`github` MCP).
* **`.continue/rules/01-qa-architecture.md`** — Enforces repository boundaries (SUT is strictly read-only), the **Test Pyramid** (financial/validation math at API level, UI behavior in E2E), Page Object Model (`tests/pages/`), `Arrange -> Act -> Assert` with `test.step`, strict locator priority (`data-testid` > `getByRole` > `getByText` > CSS), and bans `waitForTimeout`.
* **`.continue/rules/02-slot-domain-invariants.md`** — Slot-specific invariants: financial integrity (`balance_after == balance_before - bet + win`), spin idempotency, BVA, and deterministic RNG mocking (`page.route`).
* **`.continue/rules/03-google-sheets-contract.md`** — Strict column schema contract (`A:L` / `A:J`) for `TestCases` and `BugLog` tabs.

### 2. MCP Stack & Security Model
| Component | Role | Security & Tool Policy |
| :--- | :--- | :--- |
| **LLM Routing** | `deepseek-chat` (primary) + `Gemini` (fallback) | Context caching + multi-provider resilience against `503`/rate limits |
| **`jira` MCP** | Ticket ingestion, bug creation & linking | Read: `Automatic` · Create Bug: `Ask first` (HITL) |
| **`google-sheets` MCP** | `TestCases` & `BugLog` synchronization | Scoped Google Service Account (key stored in `.secrets/`, gitignored) |
| **`playwright` MCP** | Live DOM/Console/Network reconnaissance | Non-essential tools `Excluded` to minimize context noise |
| **`github` MCP** | PR creation & CI status checks | Fine-grained PAT scoped only to QA repo · `Workflows`: **No access** · Merge: `Ask first` |

### 3. Test Suite Structure (`tests/`)
* **`tests/api/`** — Fast API contract & financial math validation (`KAN-4-bet-controls.spec.ts`: invalid bets, balance integrity formula, insufficient balance `HTTP 400`).
* **`tests/e2e/`** — UI behavior via **Page Object Model** (`BetControlsPage.ts`) & custom fixtures (`game.fixture.ts`).
* **`tests/helpers/seedUser.ts`** — Deterministic low-balance user seeding directly into SUT persistence (avoiding flaky RNG random-walk draining via API, with UTF-8 BOM handling and local/CI path resolution).
* **`tests/regression/`** — Real caught defect **`KAN-5`** (`bug-KAN-5.spec.ts`, `@regression @bug-KAN-5`): UI allows selecting `bet > balance` via `+` and modal. Marked with `test.fail()` so CI stays green while tracking the defect until fixed.

### 4. CI/CD & Shift-Left Security (`.github/workflows/qa-gate.yml`)
1. **`security-scan`**: Runs **Gitleaks** across full git history on every PR to prevent credential leaks.
2. **`qa-tests`**: Checks out both the QA repo and `mishun-repo/slot_pet_project`, installs dependencies, boots the SUT (`:5173`), runs `tsc --noEmit` + Playwright (`api` and `e2e-chromium` projects), and uploads HTML reports, failure traces, and `sut.log` as artifacts.

---

## Proof of Work (Sample Pipeline Run: `KAN-4`)
* **Input:** Jira story `KAN-4` (Bet Controls)
* **Output:**
  * Synced **13 structured test cases** into Google Sheets (`TestCases`)
  * Generated and passed **27/27 automated checks** across API, E2E, and Regression suites
  * Detected & logged product defect **`KAN-5`** in Jira and Google Sheets (`BugLog`), covered by `tests/regression/bug-KAN-5.spec.ts`

---

## Local Setup & Running Tests

### Prerequisites
* Node.js 20+
* Cloned sibling SUT repository (`../slot_pet_project`)

### 1. Start the System Under Test (SUT)
```bash
cd ../slot_pet_project
npm install
npm run dev   # Starts client (:5173) and API (:3001)
```

### 2. Run QA Suites
```bash
# 1. Install dependencies & Playwright browser
npm install
npx playwright install chromium

# 2. Configure environment (optional if using defaults)
cp .env.example .env

# 3. Run typecheck & tests
npm run lint          # TypeScript check (tsc --noEmit)
npm test              # All suites (API + E2E + Regression)
npm run test:api      # API tests only
npm run test:e2e      # E2E & Regression tests only
npm run test:report   # Open Playwright HTML report
```

### 3. Run the Agentic QA Pipeline (VS Code)
1. Open the multi-root workspace with this repo listed first and `../slot_pet_project` as sibling.
2. Open **Continue** (`Ctrl/Cmd + L`), select **Agent** mode and `DeepSeek Chat` model.
3. Trigger the pipeline with a Jira ticket URL:
   ```text
   /qa-pipeline https://<your-domain>.atlassian.net/browse/<TICKET-KEY>
   ```
