# Getting started

## Prerequisites

Docker for image builds; Node.js and npm for local development.

```bash
make setup
make install   # npm install
```

## Build

```bash
make build   # Docker image
```

## Run

```bash
make run          # development server (alias for dev)
make docker-run   # production container
```

## Test

```bash
make test
make lint
cd webui && npm run typecheck
```

## Troubleshooting

- The repository audit records two lint errors in the AI assistant page.
- The overview mentions `make contract-test`, but the Makefile has no such target.
