# Orion-Dashboard

## Overview

Orion-Dashboard is the operator web console for the Orion IV&V workflow. It is a Next.js and TypeScript application in `webui/`, run locally or in Docker on port 3010.

## How it fits

![How Orion-Dashboard fits in](docs/diagrams/system.drawio.svg)

It talks to Orion-Server over its REST API and Server-Sent Events. It does not link Orion-HAL.

## Getting started

See [Getting started](docs/getting-started.md).

Background: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
