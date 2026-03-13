# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**BMAD QA Agents** is a multi-agent QA testing system. It provides 12 specialized AI agents (invoked as Claude Code slash commands) that collaborate to plan, write, automate, and report on software testing end-to-end. Agents are defined as markdown prompt files in `agents/` and exposed as slash commands via `.claude/commands/`.

> **Note:** The actual project lives in `BMAD-QA-AGENTS/`. All relative paths below are from that directory.

## Target Project

| Setting | Value |
|---|---|
| **Application URL** | `https://alien005.qa.liberationemr.com/` |
| **API Base URL** | `https://alien005.qa.liberationemr.com/api` |
| **Test Login** | `johnny@yopmail.com` / `Pass@123` |
| **Admin Login** | `johnny@yopmail.com` / `Pass@123` |
| **Jira Project** | `LIB` |
| **Automation Mode** | Mode A — exploratory crawl (no source code available) |

The `.env` and `automation/config/qa-retest-config.json` are already configured with these values. Still needed in `qa-retest-config.json`:
- `FE_REPO_URL` and `BE_REPO_URL` — add your GitHub repo URLs
- `GOOGLE_CHAT_WEBHOOK_URL` — add if you want retest notifications

### Quick explore of the live app

```bash
cd BMAD-QA-AGENTS/automation
npm run explore -- --url https://alien005.qa.liberationemr.com/ --email johnny@yopmail.com --password Pass@123
```

## Initial Setup

```bash
cd BMAD-QA-AGENTS

# Python dependencies (DOCX/XLSX generation for SRS, MOM, User Stories agents)
pip install -r scripts/requirements.txt

# Playwright framework
cd automation
npm install
npx playwright install   # Downloads Chromium, Firefox, WebKit binaries
cp .env.example .env     # Edit with your app URL and credentials
```

## Agent Slash Commands

Invoke these directly in Claude Code:

| Command | Purpose |
|---|---|
| `/mom-agent` | Generate Minutes of Meeting from transcripts/recordings |
| `/user-stories-agent` | Create Epics & User Stories from MOM output |
| `/srs-agent` | Generate Software Requirements Specification (IEEE 830) |
| `/qa-architect` | Create test strategy and risk analysis |
| `/test-case-generator` | Write manual test cases |
| `/automation-agent` | Write Playwright E2E tests (2 modes: exploratory or direct) |
| `/api-test-agent` | Write Playwright API endpoint tests |
| `/test-data-agent` | Create fixtures, mocks, and Faker.js factories |
| `/bug-reporter` | Write structured bug reports |
| `/retest-agent` | Verify fixes, update Jira, and report results |
| `/performance-agent` | Run performance and load testing |
| `/agent-creator` | Create new agents by interviewing user and generating agent + command files |

## Automation Framework Commands

All commands run from `BMAD-QA-AGENTS/automation/`:

```bash
cd BMAD-QA-AGENTS/automation
npm test                  # Run all Playwright tests
npm run test:headed       # Run with visible browser
npm run test:ui           # Interactive UI mode
npm run test:e2e          # E2E tests only
npm run test:api          # API tests only (files must end in .api.spec.js)
npm run test:visual       # Visual regression tests
npm run test:chromium     # Single browser run
npm run report            # Open HTML test report
npm run codegen           # Record tests interactively
npm run explore           # Crawl live app (default: depth 3, max 50 pages)
npm run explore:quick     # Crawl depth 1, max 10 pages
npm run explore:deep      # Crawl depth 5, max 100 pages
```

Run a single test file:
```bash
cd BMAD-QA-AGENTS/automation && npx playwright test tests/e2e/login.spec.js
```

Explorer CLI options (pass after `--`):
```bash
npm run explore -- --url https://alien005.qa.liberationemr.com/ --email johnny@yopmail.com --password Pass@123 --max-depth 2 --max-pages 20
```

## Environment Setup

`automation/.env` is already configured for this project. To override or re-configure, edit the values:
- `BASE_URL=https://alien005.qa.liberationemr.com/`
- `API_BASE_URL=https://alien005.qa.liberationemr.com/api`
- `TEST_USER_EMAIL=johnny@yopmail.com` / `TEST_USER_PASSWORD=Pass@123`
- `TEST_ADMIN_EMAIL=johnny@yopmail.com` / `TEST_ADMIN_PASSWORD=Pass@123`

## Architecture

### Agent Workflow (sequential pipeline)

```
project-docs/ (transcripts, BA workflows, client docs)
  → /mom-agent            → outputs/mom-agent/
  → /user-stories-agent   → outputs/user-stories-agent/
  → /srs-agent            → outputs/srs-agent/
  → /qa-architect         → outputs/qa-architect/
  → /test-case-generator  → outputs/test-case-generator/
  → /automation-agent, /api-test-agent, /test-data-agent → automation/tests/
  → /bug-reporter         → outputs/bug-reporter/
  → /retest-agent         → outputs/retest-agent/
```

### Automation Framework Structure (`automation/`)

- `pages/` — Page Object Model classes. `BasePage.js` is the base class with shared navigation/interaction methods (`goto`, `clickAndWait`, `isVisible`, `getText`). All new page objects extend this.
- `tests/e2e/` — E2E test specs (named `feature-name.spec.js`)
- `tests/api/` — API test specs (must end in `.api.spec.js` to be matched by the `api` Playwright project)
- `tests/visual/` — Visual regression tests
- `fixtures/` — `auth.setup.js` (saves auth state to disk, runs before all browser projects), `test-data.js` (TestDataFactory with Faker.js)
- `utils/` — `helpers.js` (`retry`, `waitForApiResponse`, `uniqueId`, `getAuthHeaders`), `api-helpers.js`
- `explorer/` — Site crawler modules: `site-explorer.js` (entry), `crawler.js` (BFS), `page-analyzer.js` (DOM extraction), `login-handler.js` (auto-login), `report-generator.js`
- `config/qa-retest-config.json` — Retest agent config (Jira project key, QA env URL, credentials, GitHub repos, Google Chat webhook)
- `playwright.config.js` — 6 browser projects: Chromium, Firefox, WebKit, Mobile Chrome (Pixel 5), Mobile Safari (iPhone 12), API. `setup` project runs first and all browser projects depend on it.

### Code Conventions

- **Module format:** CommonJS (`require` / `module.exports`) throughout — do not use ESM `import/export`
- **Page Object files:** PascalCase — `LoginPage.js`, `DashboardPage.js`
- **Test spec files:** kebab-case — `login.spec.js`, `patient-search.spec.js`
- **API test files:** must end in `.api.spec.js` — `users.api.spec.js`
- All Page Objects extend `BasePage.js`
- Test data generated via `TestDataFactory` in `fixtures/test-data.js` using Faker.js

### Key Design Decisions

- **Automation Agent has two modes**: Mode A (exploratory — crawls live app via `explorer/`) and Mode B (direct — reads source code and writes page objects). Mode is chosen based on whether app source code is available.
- **Login failure = hard stop**: The automation agent and site explorer abort all crawling/testing if login fails. A screenshot and failure report are saved, and the process exits with code 1.
- **Auth setup project**: `fixtures/auth.setup.js` runs once before all browser test projects; it saves login state to disk so subsequent tests reuse stored auth rather than re-logging in.
- **MCP integrations**: The retest agent uses Atlassian (Jira) MCP to query and update tickets, GitHub MCP to access repos/PRs, and Figma MCP for design specs.
- **Outputs are isolated per agent**: Each agent writes only to its own `outputs/<agent-name>/` folder.
- **Templates and checklists are read-only references**: `templates/` has output format examples; `checklists/` and `tasks/` have step-by-step workflows agents follow.

### Document Generation

Convert Markdown agent outputs to DOCX (used by SRS and MOM agents):
```bash
python scripts/md-to-docx.py <input.md> <output.docx>
```

## MCP Server Setup

Required for the Retest Agent (Jira, GitHub) and design-aware agents (Figma):

```bash
# Atlassian (Jira) — OAuth via browser
claude mcp add atlassian -- npx -y @anthropic-ai/mcp-remote@latest https://mcp.atlassian.com/v1/sse

# Figma — personal access token
claude mcp add figma -- npx -y figma-developer-mcp --figma-api-key=YOUR_FIGMA_TOKEN

# GitHub — OAuth via browser
claude mcp add github -- npx -y @anthropic-ai/mcp-remote@latest https://api.githubcopilot.com/mcp/

# Verify
claude mcp list
```

## Retest Agent Configuration

`automation/config/qa-retest-config.json` is pre-configured for this project. Two values still need to be filled in before running `/retest-agent`:

```json
{
  "JIRA_PROJECT_KEY": "LIB",
  "QA_ENV_URL": "https://alien005.qa.liberationemr.com/",
  "QA_USERNAME": "johnny@yopmail.com",
  "QA_PASSWORD": "Pass@123",
  "FE_REPO_BRANCH": "main",
  "BE_REPO_BRANCH": "qa",
  "GOOGLE_CHAT_WEBHOOK_URL": "REPLACE_WITH_ACTUAL_WEBHOOK_URL",
  "FE_REPO_URL": "REPLACE_WITH_FE_GITHUB_REPO_URL",
  "BE_REPO_URL": "REPLACE_WITH_BE_GITHUB_REPO_URL"
}
```
