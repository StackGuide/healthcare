# WorkFlow

Care access platform. Requirements: [requirement.md](docs/requirement.md). Database: [docs/database.md](docs/database.md). Choices: [docs/decisions.md](docs/decisions.md).

## Progress

| Step                                                              | Status                                                       |
| ----------------------------------------------------------------- | ------------------------------------------------------------ |
| [Phase 0: database](docs/notes/phase-0-database.md)               | Built and tested; not yet run in Docker                      |
| [B1: backend foundation](docs/notes/b1-backend-foundation.md)     | Built and tested; Docker, RabbitMQ, Redis and CI not yet run |
| [B2: sign-in](docs/notes/b2-sign-in.md)                           | Built and tested; Docker, RabbitMQ, Redis and CI not yet run |
| [W1: design tokens and Storybook](docs/notes/w1-design-tokens.md) | Built and tested; CI not yet set up for it                   |
| W2: atoms and molecules                                           | Next                                                         |
| B3: directory and search                                          | After the sign-in screens                                    |

The whole backend so far, step by step: [backend-phase.md](docs/notes/backend-phase.md).

## Run it

Needs Node 26, pnpm and Docker.

```sh
pnpm install
pnpm env:setup   # creates .env with local passwords and signing keys
pnpm stack:up    # builds and starts everything
pnpm db:seed     # synthetic data
pnpm admin:create admin@clinic.example   # prints the first admin's link
```

The API is at http://localhost:4000/graphql and Grafana at http://localhost:3300. Emails are fake; read them at http://localhost:4010/dev/inbox.

## Work on it

```sh
pnpm browsers:install   # once: the browser used by the design system tests
pnpm storybook   # the design system, at http://localhost:6006
pnpm tokens      # after changing a design token
pnpm verify      # lint, type check and tests; needs PostgreSQL (pnpm db:up)
pnpm codegen     # after changing a .graphql file
pnpm db:migrate && pnpm db:types   # after adding a migration
```

Tests use temporary databases, never your development data. Once a migration has been shared, add a new one instead of editing it.
