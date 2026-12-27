# Getting started

## Prerequisites

Docker with Compose, python3 and Node.js.

```bash
make doctor
make install
```

## Build

```bash
make build   # Docker images for web and backend
```

## Run

```bash
make run    # database, API, gateway and web
make stop
make db-down
```

## Test

```bash
make test          # needs make install and a running database
make docker-test   # runs in containers
```

## Troubleshooting

`make stop` leaves the database containers running; use `make db-down` to stop them.
