# Orion-HQ

## Overview

Orion-HQ is the cloud control plane for Orion fleet operations. It has a FastAPI/PostgreSQL API, a Python gRPC agent gateway and a Vue web frontend, supported by Docker Compose infrastructure.

## How it fits

![How Orion-HQ fits in](docs/diagrams/system.drawio.svg)

The gateway exposes its own `AgentLink` protocol for devices. No Orion repository was confirmed to implement the client side, so it appears unconnected in the diagram.

## Getting started

See [Getting started](docs/getting-started.md).

Background: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
