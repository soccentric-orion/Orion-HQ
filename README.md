# Orion-HQ

Fleet management application for Orion devices (ST STM32MP157F-DK2).

Orion-HQ is a web application with a Python API, a gRPC gateway for devices and a Vue front end. Operators use it to pair devices and to see their status, telemetry, alarms and logs. It runs on a Linux PC or server, not on the device.

## Features

- Device list with online status, and one-time pairing tokens
- Telemetry, faults, alarms and alarm rules
- Log bundles, uploaded to S3 storage
- Users with roles, sign-in through Keycloak (OpenID Connect)
- Separate data per tenant, and an audit log

## Status

The development setup, described below, is the only complete way to run Orion-HQ. There are automated tests for the API, gateway and web app. No test with a real device is recorded.

Known gaps:

- **No Orion device software connects yet.** No client of the gateway protocol was found in the other Orion repositories. Only the test client here uses it.
- Updates and rollouts are not implemented. Backup code exists, but the API does not offer it.
- The Compose stack in `docker/` is not usable as delivered: it has no Keycloak and no migration step, and the web proxy and database settings do not match the API. Use the development setup.
- The gateway has no TLS of its own.

Do not use it in production in this state.

## Quick start

You need:

- A Linux PC with Docker and Docker Compose, usable without `sudo`
- Python 3.12 or later
- Node.js 22.18 or later in the 22 series, or 24.12 or later
- GNU Make, Git and curl

```bash
git clone https://github.com/soccentric-orion/Orion-HQ.git
cd Orion-HQ
make doctor
make install
make run
make seed EMAIL=admin@example.com
```

`make run` starts the containers, applies the migrations and starts the API, gateway and web app in the background. It then prints the addresses and the development login. `make seed` links that account to a tenant; run it once.

Open the web address that `make run` prints. Use this address, not `localhost`, because sign-in returns to it. `make stop` stops the services and `make db-down` stops the containers.

## Services and ports

| Port | Service |
|---|---|
| 5173 | Web app (development server) |
| 8000 | REST API |
| 50051 | Agent gateway (gRPC) |
| 5432 | PostgreSQL |
| 9000, 9001 | MinIO (S3 storage) and its console |
| 6379 | Redis |
| 8081 | Keycloak |

All these ports are open on every network address of the PC. Use the setup only on a trusted network.

## Pairing a device

1. Sign in to the web app and create a device. HQ shows a pairing token once; it is valid for 15 minutes.
2. The device connects to the gateway on port 50051 and sends the token.
3. HQ returns a device ID and a long-lived credential. HQ stores only a hash of it.
4. The device sends the credential with each heartbeat. It counts as offline after two missed heartbeats (30 seconds apart by default).

An administrator can rotate a credential, which gives a new pairing token, or revoke it.

To try pairing without a device, use the test client with the token from the web app:

```bash
cd agent-gateway
../.venv/bin/python -m test_client.client pair localhost:50051 <pairing-token>
```

It prints a device ID and a credential. Use `heartbeat` with both to make the device appear online.

## Configuration

The API and gateway read environment variables with the prefix `ORIONHQ_`. The definitions are in `api/app/config.py` and `agent-gateway/gateway/config.py`.

| Variable | Meaning |
|---|---|
| `ORIONHQ_ENV` | Environment name |
| `ORIONHQ_DATABASE_URL` | PostgreSQL address |
| `ORIONHQ_OIDC_ISSUER`, `ORIONHQ_OIDC_CLIENT_ID`, `ORIONHQ_OIDC_CLIENT_SECRET` | Sign-in service |
| `ORIONHQ_SESSION_SECRET_KEY` | Signs browser sessions. Use your own random value |
| `ORIONHQ_S3_*` | Storage address, keys, bucket and region |
| `ORIONHQ_PAIRING_TOKEN_TTL_SECONDS` | Life of a pairing token (900) |
| `ORIONHQ_HEARTBEAT_INTERVAL_S`, `ORIONHQ_HEARTBEAT_MISSED_THRESHOLD` | Offline detection (30, 2) |
| `ORIONHQ_CORS_ALLOW_ORIGINS` | Allowed web addresses, as a JSON list |
| `ORIONHQ_GATEWAY_GRPC_PORT` | Gateway port (50051) |

Set your own value for every password, key and secret before any use outside your own PC. Put a TLS proxy in front of the gateway and the API.

## API

FastAPI serves interactive documentation at `http://localhost:8000/docs`. The development web server passes `/api/...` to the API without the prefix.

| Area | Paths |
|---|---|
| Sign-in and users | `/auth`, `/users` |
| Devices and credentials | `/devices` |
| Telemetry, faults, logs | `/devices/{id}/telemetry`, `/faults`, `/logs` |
| Alarms | `/alarms`, `/alarm-rules` |
| Audit | `/audit-log` |
| Live device status | `/ws/devices` (WebSocket) |
| Health | `/healthz` |

## Commands

| Command | What it does |
|---|---|
| `make doctor` | Check that Docker, Python and Node are installed |
| `make install` | Install the Python and web dependencies |
| `make run` | Start everything in the background |
| `make seed EMAIL=<email>` | Create the first tenant and administrator |
| `make logs` | Follow the logs of the background services |
| `make stop` | Stop the API, gateway and web app |
| `make db-down` | Stop the containers; data is kept |
| `make migrate` | Apply the database migrations |
| `make test` | Run the API, gateway and web tests |
| `make lint` | Check the Python and web code |
| `make docker-test`, `make docker-lint` | The same checks in containers |
| `make build` | Build the backend and web images (same as `make`) |
| `make setup` | Check Docker and add missing plugins |
| `make ci` | Setup, image build, tests and lint in containers |
| `make clean` | Remove dependencies, caches and logs |
| `make help` | List all targets |

## Testing

`make test` needs the development containers (`make db-up`). `make docker-test` needs only Docker: it starts its own temporary PostgreSQL and MinIO. The tests cover pairing, roles, tenant separation, telemetry, alarms and the gateway frames.

## Repository layout

| Path | Contents |
|---|---|
| `api/` | FastAPI service and tests |
| `agent-gateway/` | gRPC gateway for devices, test client and tests |
| `web/` | Vue web app |
| `proto/` | Device protocol (`agent.proto`) |
| `migrations/` | Alembic database migrations |
| `infra/` | Compose file for development services |
| `docker/` | Image files and the incomplete Compose stack |
| `docs/` | Overview and diagram |

## How it fits

![How Orion-HQ fits in](docs/diagrams/system.drawio.svg)

The gateway exposes its own `AgentLink` protocol for devices. No Orion repository was confirmed to implement the client side, so it appears unconnected in the diagram.

## Documentation

- [Overview](docs/overview.md)
- [Getting started](docs/getting-started.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
