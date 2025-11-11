# Bespoke Orchestrator

A research and learning project comparing Kubernetes orchestration with a custom-built orchestration solution.

## Project Overview

This project implements two identical mini-rack deployments running the same application stacks, orchestrated by different systems:

1. **Kubernetes Rack** - Standard Kubernetes cluster implementation
2. **Bespoke Orchestrator Rack** - Custom orchestration solution built from scratch
3. **Load Balancer/Gateway** - Third server acting as a unified entry point and proxy for both racks. Doubles down as a gateway server as well as house the lab where the benchmarks and comparisons are run from.

Both racks deploy identical stacks via CI/CD pipelines, enabling direct comparison of the orchestration approaches in real-world scenarios. Ill generally end up creating a mock microservices application stack to deploy to both racks. just enough to stress a single worker node.

## Architecture

```
                    ┌─────────────────────┐
                    │  Load Balancer &    │
                    │  Gateway Server     │
                    └──────────┬──────────┘
                               │
                ┏━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━┓
                ┃                             ┃
        ┌───────▼────────┐            ┌───────▼────────┐
        │  Kubernetes    │            │    Bespoke     │
        │     Rack       │            │  Orchestrator  │
        │                │            │      Rack      │
        └────────────────┘            └────────────────┘
         (same stacks)                 (same stacks)
```

## Goals

- **Master Kubernetes** by implementing production-grade deployments
- **Understand orchestration fundamentals** by building a custom solution from scratch
- **Compare approaches** through real-world deployment of identical workloads
- **Learn advanced concepts** in container orchestration, networking, and distributed systems

## Project Structure

```
.
├── kubernetes/           # Kubernetes cluster configuration and manifests
├── bespoke/             # Custom orchestrator implementation
├── load-balancer/       # Gateway and proxy configuration
├── stacks/              # Application stacks deployed to both racks
├── ci-cd/               # CI/CD pipeline definitions
└── docs/                # Additional documentation
```

## Getting Started

(To be implemented)

## Technology Stack

- **Kubernetes Stack**: Kubernetes, kubectl, Helm
- **Bespoke Stack**: (To be defined - custom implementation)
- **Load Balancer**: (To be defined - HAProxy, Nginx, or custom)
- **CI/CD**: (To be defined)
- **Containerization**: Docker

## Roadmap

- [ ] Design custom orchestrator architecture
- [ ] Set up Kubernetes cluster
- [ ] Implement bespoke orchestrator core
    - [ ] Design Core Orchestration Engine
    - [ ] Design, architect and define the core technologies
        - [ ] Define the rendered down Spec/Feature set
        - [ ] Choose programming language and frameworks
        - [ ] Define data storage and state management approach
    - [ ] Design scheduling, networking, and storage components
    - [ ] Implement core features, APIs, and controllers. B-line for a minimum viable product.
- [ ] Set up load balancer/gateway server
    - [ ] We dont want to overcomplicate this, but it needs to be functional enough to proxy traffic to both racks and provide a unified entry point. Just enough to run benchmarks from.
- [ ] Define initial application stacks
    - [ ] The second we have something working, Ill adapt some of my compose+makefile based stacks to deploy to both racks.
    - [ ] Focus on simple microservices apps that can stress a single worker node.

- [ ] Set up CI/CD pipelines
- [ ] Deploy and test both systems
- [ ] Performance and behavior comparison

## License

MIT License. See `LICENSE` file for details.
