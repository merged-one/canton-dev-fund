## Development Fund Proposal

**Author:** Merged One
**Status:** Draft
**Created:** 2026-03-31
**Repository:** https://github.com/merged-one/cantonctl

---

## Abstract

cantonctl is a unified CLI toolchain that gives developers a Hardhat/Foundry-like experience for building on Canton. It eliminates the #1 pain point identified in the Q1 2026 Developer Experience Survey — environment setup and node operations — by providing a single command-line tool that scaffolds, builds, tests, and deploys Daml applications without requiring developers to become infrastructure engineers first.

Today, getting a Canton dev environment running means orchestrating Docker Compose files, multi-node topologies, Keycloak auth, and observability stacks (cn-quickstart). cantonctl replaces this with `cantonctl init`, `cantonctl dev`, and `cantonctl deploy` — commands that feel familiar to the 71% of Canton developers coming from EVM ecosystems.

**Current status:** The CLI framework, foundation libraries, project scaffolding, and 5 Daml project templates are implemented and tested. The repository is public at [merged-one/cantonctl](https://github.com/merged-one/cantonctl).

---

## Specification

### 1. Objective

**Problem:** 41% of surveyed Canton developers said environment setup took the longest to "get right." The current path from zero to a running Daml app requires:
- Cloning cn-quickstart and understanding its Docker Compose orchestration
- Configuring multi-node topologies manually
- Setting up authentication (Keycloak / shared-secret)
- Managing .dar builds, package IDs, and deployment artifacts by hand
- Debugging blind deployments with no resource/cost profiling

**Intended Outcome:** A single CLI tool (`cantonctl`) that reduces time-to-first-transaction from hours to minutes, with:
- Zero-config project scaffolding with templates for common DeFi patterns
- A lightweight local dev environment (single Canton node, hot-reload)
- Integrated build, test, and deploy pipeline
- EVM-familiar ergonomics and terminology mapping

### 2. Implementation Mechanics

**Technology Stack (validated by research across 16 blockchain CLI toolchains):**
- **oclif v4 (TypeScript)** — chosen over Go/Cobra and Rust/Clap for its production-proven npm-based plugin system (used by Salesforce CLI, Heroku CLI, Twilio CLI) and alignment with the 71% EVM developer audience
- **execa v9** for subprocess management (dpm/daml wrapping)
- **Zod** for runtime config validation with developer-friendly error messages
- **picocolors** for terminal output (14x smaller, 2x faster than chalk)
- Wraps `dpm` under the hood — does not replace the Daml SDK, orchestrates it

**Core Commands:**

| Command | Description | Status |
|---------|-------------|--------|
| `cantonctl init [template]` | Scaffold a new project from a template | Implemented |
| `cantonctl dev` | Start a lightweight local Canton node with hot-reload | Framework ready |
| `cantonctl build` | Compile Daml to .dar, extract package IDs, generate TypeScript bindings | Framework ready |
| `cantonctl test` | Run Daml Script tests with structured output | Framework ready |
| `cantonctl deploy [network]` | Deploy .dar to devnet/testnet/mainnet with guided auth flow | Framework ready |
| `cantonctl console` | Interactive REPL connected to local or remote Canton node | Framework ready |
| `cantonctl status` | Show node health, deployed packages, active parties | Framework ready |

**Project Templates (5 implemented):**

| Template | Target | Daml Contracts Included |
|----------|--------|------------------------|
| `basic` | First-time Canton developer | Hello with UpdateMessage choice |
| `token` | DeFi builder starting with tokens | Token with Mint, Transfer, Burn + 4 Daml Script tests |
| `defi-amm` | AMM / liquidity pool development | LiquidityPool with AddLiquidity, Swap (constant-product formula) |
| `api-service` | Backend service consuming Ledger API | Basic contract + service scaffold |
| `zenith-evm` | EVM developer building via Zenith | Basic contract (Zenith integration planned) |

**Generated Project Structure:**
```
my-canton-app/
├── cantonctl.yaml              # Project config (Zod-validated schema)
├── daml/
│   ├── daml.yaml               # Daml SDK config
│   └── Main.daml               # Template-specific entry contract
├── test/
│   └── Main.test.daml          # Template-specific Daml Script tests
├── frontend/                   # (token, defi-amm, zenith-evm templates)
│   └── src/hooks/              # Pre-wired Canton connection hooks
├── scripts/
└── .gitignore
```

**Foundation Libraries (implemented with full test coverage):**

| Module | Purpose | Tests |
|--------|---------|-------|
| `errors.ts` | Structured error codes (E1xxx–E8xxx), CantonctlError class with code/suggestion/docsUrl | 14 tests |
| `output.ts` | Dual-mode output (human + JSON), respects NO_COLOR, wraps ora/cli-table3 | 18 tests |
| `process-runner.ts` | ProcessRunner interface wrapping execa for dependency-injected subprocess management | 9 tests |
| `config.ts` | cantonctl.yaml loader with Zod schema validation and directory traversal | Implemented |

**Local Dev Environment (`cantonctl dev` — design complete, implementation in progress):**

Architecture uses four coordinated components sharing an AbortController:
- **SandboxManager** — starts `dpm sandbox`, polls health endpoint, provisions parties, uploads DARs
- **HotReloader** — chokidar file watcher with build queue (prevents concurrent `dpm build` processes)
- **KeyboardHandler** — raw stdin shortcuts: `o`=console, `s`=status, `r`=rebuild, `q`=quit
- **StatusDisplay** — ANSI status block (human mode) or NDJSON events (--json mode)

**Interactive Console (`cantonctl console` — design complete, implementation in progress):**

Hand-written recursive descent parser for a focused command grammar:
```
submit <party> createCmd <template> with <key>=<value>, ...
submit <party> exerciseCmd <contract>#<id>.<choice> with <key>=<value>, ...
query <template> [--party <party>]
parties | packages | status | help | quit
```

Tab completion for commands, party names, template names, and choice names.

### 3. Architectural Alignment

- **Builds on existing tools:** Uses `dpm` for package management, wraps the Canton sandbox, interfaces with JSON Ledger API V2 (`/v2/dars`, `/v2/commands/submit-and-wait`, `/v2/state/active-contracts`, `/v2/parties`)
- **Aligns with CIP-0082/CIP-0100:** Directly serves the Development Fund's mission to strengthen developer tooling and ecosystem growth
- **Supports the DeFi pivot:** Templates and ergonomics specifically target DeFi builders transitioning from EVM ecosystems
- **Open-source, community-extensible:** oclif plugin system allows npm-based extensions; template system supports `--from <github-url>` for community templates; MIT-licensed
- **Zenith-aware:** Template system includes `zenith-evm` template for EVM developers using Canton's Zenith integration

### 4. Backward Compatibility

*No backward compatibility impact.* cantonctl is a new tool. Projects generated by cantonctl produce standard .dar artifacts and use standard Ledger API / JSON API interfaces. Developers can eject from cantonctl at any time and use raw `dpm` / Canton tools directly.

---

## Design Evidence

All design decisions are justified by primary research (included in the repository):

| Research | Scope | Key Finding |
|----------|-------|-------------|
| [16 Blockchain CLI Toolchains](https://github.com/merged-one/cantonctl/blob/main/docs/research/blockchain-cli-toolchain-research.md) | Hardhat, Foundry, Anchor, Sui, Ignite, NEAR, Starknet Foundry, Aztec, and 8 more | Speed wins markets; plugin systems are competitive moats; only 3/16 toolchains have plugins |
| [Canton Ecosystem Deep Dive](https://github.com/merged-one/cantonctl/blob/main/docs/research/CANTON_ECOSYSTEM_RESEARCH.md) | Architecture, SDK, cn-quickstart, all existing tools, developer pain points | The #2 most-requested tool in the survey is exactly a "Unified CLI framework" |
| [7 AI Documentation Platforms](https://github.com/merged-one/cantonctl/blob/main/docs/research/AGENTIC_DOCS_RESEARCH.md) | Mintlify, Swimm, GitBook, ReadMe, Fern, Copilot, Cursor | MCP + llms.txt + executable doc tests represent the documentation frontier |
| [10 Design Decisions](https://github.com/merged-one/cantonctl/blob/main/docs/DESIGN_DECISIONS.md) | Framework choice, plugin arch, config format, local dev approach, testing, distribution | Each decision backed by competitive analysis and survey data |

---

## Milestones and Deliverables

### Milestone 1: Core CLI + Local Dev Environment
- **Estimated Delivery:** T+6 weeks
- **Focus:** Ship `init`, `dev`, `build`, and `test` commands with all 5 templates
- **Deliverables / Value Metrics:**
  - Published npm package (`cantonctl`)
  - `cantonctl init` scaffolds working projects from any of 5 templates (basic, token, defi-amm, api-service, zenith-evm)
  - `cantonctl dev` starts a local Canton sandbox with hot-reload on Daml changes
  - `cantonctl build` compiles Daml, extracts package IDs, generates TypeScript bindings
  - `cantonctl test` runs Daml Script tests with structured pass/fail output
  - All commands support `--json` flag for CI/automation
  - All errors include error codes (E1xxx–E8xxx) with troubleshooting links
  - Time-to-first-transaction: under 5 minutes from install
  - Test suite with 280+ tests (unit, integration, e2e)
  - Documentation: quickstart guide, command reference, architecture docs

**Already completed toward this milestone:**
- CLI framework with all 7 commands registered (oclif)
- 5 project templates with real Daml contracts and test files
- Structured error system (14 tests)
- Dual-mode output system (18 tests)
- Process runner abstraction (9 tests)
- Zod-validated config system
- vitest infrastructure with oclif compatibility

### Milestone 2: Templates + Deploy Pipeline + Console
- **Estimated Delivery:** T+12 weeks
- **Focus:** Ship `deploy`, `console`, and `status` commands; guided auth flow; community template support
- **Deliverables / Value Metrics:**
  - `cantonctl deploy` supports local/devnet/testnet with 6-step pipeline (validate→build→auth→preflight→upload→verify)
  - `cantonctl console` provides interactive REPL with tab completion
  - `cantonctl status` shows node health, parties, and packages
  - Community template support (`cantonctl init --from <github-url>`)
  - JWT auth helper for remote network deployment
  - Integration test suite covering all commands end-to-end
  - Video walkthrough demonstrating full DeFi dApp development cycle

### Milestone 3: Documentation System, Plugins, and Ecosystem Integration
- **Estimated Delivery:** T+16 weeks
- **Focus:** Agentic documentation system, plugin architecture, community growth
- **Deliverables / Value Metrics:**
  - [Agentic documentation system](https://github.com/merged-one/cantonctl/blob/main/docs/AGENTIC_DOCS_SYSTEM.md): auto-generated reference docs from code, executable doc tests in CI, error-indexed troubleshooting, MCP server for AI consumption, llms.txt
  - Plugin system for extending CLI with custom commands (`@cantonctl/plugin-*`)
  - GitHub Actions / CI recipe for Canton projects
  - Integration with Build-on-Canton MCP for AI-assisted development
  - 3+ community-contributed templates or plugins
  - Developer satisfaction survey targeting cantonctl users (target: >70% would recommend)
  - Homebrew tap and standalone binary distribution

---

## Acceptance Criteria

The Tech & Ops Committee will evaluate completion based on:

- Deliverables completed as specified for each milestone
- Demonstrated functionality or operational readiness
- Documentation and knowledge transfer provided
- Alignment with stated value metrics
- **Time-to-first-transaction benchmark:** A developer with no prior Canton experience can go from `npm install -g cantonctl` to executing a transaction on a local node in under 5 minutes
- **Template quality:** Each template compiles, tests pass, and frontend (where applicable) renders without errors
- **Ecosystem compatibility:** Generated projects work with current Canton devnet/testnet infrastructure
- **Test coverage:** 80%+ statement coverage across the codebase
- **CI/automation support:** Every command produces valid JSON with `--json` flag

---

## Funding

**Total Funding Request:** <!-- XX CC -->

### Payment Breakdown by Milestone
- Milestone 1 (Core CLI + Local Dev): XX CC upon committee acceptance
- Milestone 2 (Deploy + Console + Templates): XX CC upon committee acceptance
- Milestone 3 (Docs System + Plugins + Community): XX CC upon final release and acceptance

### Volatility Stipulation
Project duration is estimated at 16 weeks (under 6 months). Should the project timeline extend beyond 6 months due to Committee-requested scope changes, any remaining milestones must be renegotiated to account for significant USD/CC price volatility.

---

## Co-Marketing

Upon release, the implementing entity will collaborate with the Foundation on:

- Launch announcement across Canton social channels
- "Getting Started with cantonctl" technical blog post
- Video tutorial series (3 videos: quickstart, DeFi template, deployment)
- Presentation at next Canton community call
- Integration into official Canton documentation as recommended dev path

---

## Motivation

The Q1 2026 Developer Experience Survey made it clear: **environment setup is the biggest barrier to Canton adoption.** 41% of developers cited it as the task that took longest to get right, and "Local Development Frameworks" was rated as the single most critical tooling gap.

Canton is competing for mindshare with ecosystems that offer `npx create-eth-app`, `forge init`, and `anchor init`. The 71% of Canton developers coming from EVM backgrounds expect this level of tooling. Without it, Canton risks losing builders at the first hurdle — before they ever write a line of Daml.

cantonctl directly converts the survey's top pain point into a solved problem, reducing time-to-productivity from days to minutes and making Canton the easiest institutional DeFi chain to build on.

---

## Rationale

**Why a CLI (not a browser IDE, not extending cn-quickstart)?**

Our research across 16 blockchain CLI toolchains established clear patterns:

- **CLI-first matches the DeFi dev workflow.** Hardhat, Foundry, and Anchor all prove that professional DeFi developers prefer local CLI tooling over browser IDEs. Remix serves tutorials; CLIs serve production builders. Among the 16 toolchains analyzed, the 5 most successful (Hardhat, Foundry, Anchor, Sui CLI, Ignite) are all CLI-first.
- **cn-quickstart is infrastructure, not DX.** It solves "how do I run Canton nodes" with Docker Compose orchestration (8GB+ RAM, Nix, Gradle, JDK 21). cantonctl solves "how do I build a Daml app" with developer-friendly abstractions. They're complementary: `cantonctl dev --full` can delegate to cn-quickstart for multi-node setups while `cantonctl dev` provides a lightweight sandbox-first default.
- **oclif/TypeScript over Go/Cobra.** Only 3 of 16 toolchains have plugin systems. Hardhat's plugin ecosystem (hundreds of community plugins) is its primary competitive moat — and it's built on JavaScript. Canton's small but growing community needs a plugin system to enable community-contributed extensions (Zenith EVM support, CCView integration, ChainSafe MCP) without forking the core tool. oclif is the only TypeScript framework with a production-proven plugin architecture.
- **Templates accelerate the DeFi pivot.** Canton's move into DeFi means builders need opinionated starting points for AMMs, tokens, and lending protocols — not blank canvases. Our 5 templates include real Daml contracts with working test suites.

**Alternatives considered:**
- *Extending DPM* — DPM is a package manager, not a dev framework. Bolting scaffolding and dev servers onto it would violate its single responsibility.
- *Go/Cobra CLI* — Faster startup (<5ms vs 85ms) but no plugin system. Infrastructure-grade tools (kubectl, terraform) use Cobra, but developer experience tools (Hardhat, Shopify CLI, Heroku CLI) use oclif.
- *VS Code Extension* — Editor-specific; excludes vim, JetBrains, and terminal-native devs. Better as a future complement.
- *Browser-based IDE* — Lower priority per survey; serves onboarding but not day-to-day development. Could be built on top of cantonctl later.
