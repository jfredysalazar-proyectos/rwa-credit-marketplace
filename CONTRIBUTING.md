# Contributing to RWA Credit Marketplace

Thank you for your interest in contributing to RWA Credit Marketplace. This project combines Soroban smart contracts, a Node.js/Express API, a Next.js frontend, and Docker-based local services, so contributors should make small, well-tested changes and document any setup assumptions in their pull requests.

## Prerequisites

Install the following tools before working on the project locally.

| Tool | Recommended version | Purpose |
|---|---:|---|
| Rust | Stable toolchain | Builds and tests the Soroban smart contracts in `contracts/`. |
| Node.js | 20.x | Runs the backend API and frontend application. |
| npm | Bundled with Node.js 20 | Installs JavaScript dependencies and runs project scripts. |
| Docker and Docker Compose | Current stable release | Starts PostgreSQL, backend, and frontend services from `docker-compose.yml`. |
| Stellar CLI | Current stable release | Creates and funds testnet identities and supports Soroban contract workflows. |

The smart contracts use the Soroban SDK, and the application is configured for the Stellar testnet by default. Keep local secrets in `.env`; never commit private keys, seed phrases, wallet exports, or production credentials.

## Local setup

Start from a fresh clone of your fork or local checkout.

```bash
git clone https://github.com/<your-username>/rwa-credit-marketplace.git
cd rwa-credit-marketplace
cp .env.example .env
```

The default `.env.example` points to Stellar testnet services and local Docker service names. Review the values before running the application, especially if you are not using Docker for every component.

### Run with Docker Compose

The fastest way to run the full stack is Docker Compose from the repository root.

```bash
docker compose up --build
```

This starts PostgreSQL, the backend API on port `4000`, and the frontend on port `3000`. If your Docker installation still uses the legacy command, `docker-compose up --build` is also acceptable.

### Run services manually

If you prefer to run services outside Docker, install dependencies in each JavaScript workspace and provide a reachable PostgreSQL database through `DATABASE_URL`.

```bash
cd backend
npm install
npm run dev
```

In a second terminal, run the frontend.

```bash
cd frontend
npm install
npm run dev
```

When running manually, make sure `NEXT_PUBLIC_API_URL` points to the backend API and that the backend can connect to PostgreSQL.

## Contract development and tests

The Soroban contracts live in the Rust workspace under `contracts/`. Run contract checks from that directory.

```bash
cd contracts
cargo test
```

For a broader local validation pass, run the relevant checks for the area you changed.

| Area changed | Suggested validation |
|---|---|
| `contracts/` | `cd contracts && cargo test` |
| `backend/` | `cd backend && npm install && npm run start` or `npm run dev` for local development |
| `frontend/` | `cd frontend && npm install && npm run build` |
| Docker or environment files | `docker compose up --build` from the repository root |

If a command cannot be run in your environment, explain why in the pull request and describe any alternative validation you performed.

## Funding a Stellar testnet account with Friendbot

Use testnet accounts only for local development and testing. With Stellar CLI installed, create or select a testnet identity and fund it through Friendbot.

```bash
stellar keys generate alice --network testnet
stellar keys fund alice --network testnet
```

You can also fund a testnet public key directly through the Stellar Laboratory Friendbot page or the Friendbot endpoint. Never use a production secret key or mainnet account when testing local changes.

After funding, keep any local account configuration outside version control and avoid pasting private keys into issues, pull requests, screenshots, or logs.

## Branch naming

Create focused branches from `main`. Use a short prefix that describes the type of change.

| Change type | Branch format | Example |
|---|---|---|
| Documentation | `docs/<short-description>` | `docs/contributing-guide` |
| Bug fix | `fix/<short-description>` | `fix/listing-validation` |
| Feature | `feat/<short-description>` | `feat/investment-flow` |
| Chore or maintenance | `chore/<short-description>` | `chore/docker-env-cleanup` |

Keep one logical change per branch. If you notice unrelated issues while working, open a separate issue or pull request instead of expanding the scope.

## Pull request conventions

Before opening a pull request, update your branch with the latest `main`, run the checks relevant to your change, and review the final diff for secrets, generated files, and unrelated formatting changes.

A good pull request should include a clear summary, the issue it closes, validation evidence, and any known follow-up work. Use the following template as a guide.

```markdown
## Summary
- Describe the change in one or two concise bullets.

## Validation
- [ ] `cd contracts && cargo test`
- [ ] `cd frontend && npm run build`
- [ ] `docker compose up --build`

## Notes
- Mention any checks that were not run and why.

Closes #<issue-number>
```

Prefer small pull requests that are easy to review. For changes touching contracts, backend behavior, or wallet/testnet flows, include enough detail for maintainers to reproduce your validation locally.

## Documentation standards

Use concise Markdown, keep instructions consistent with the repository layout, and update documentation whenever commands, environment variables, ports, or setup assumptions change. Documentation-only pull requests should still be reviewed for accuracy against the current codebase.
