<p align="center">
  <img src="https://raw.githubusercontent.com/grafite-audio/.github/aabe26ed279988179a41feec856d4526bb9e32b2/profile/assets/components/studio.svg" alt="grafite-studio component icon" width="120">
</p>

# grafite-studio

Part of the [GRAFITE Audio](https://github.com/grafite-audio) ecosystem.

Visual graph editor, audio routing and monitoring environment.

> **Status: Planned — not yet implemented.**
>
> This repository reserves a place in the GRAFITE ecosystem. It contains
> no implementation, buildable package or release. Active development
> remains in the core repository.

## Purpose

A future graphical environment for composing, configuring and inspecting GRAFITE processing systems.

## Intended scope

- Visual graph editing and routing.
- parameter control.
- signal monitoring through explicit data interfaces.
- session management.

## Architectural direction

The frontend should use the shared control model rather than accessing mutable DSP node memory. The GUI toolkit, transport and visualization interfaces remain open.

The scope is provisional and depends on the maturity of the core interfaces.
Package licensing, versioning and dependencies will be defined before
implementation.

## Related resources

- [GRAFITE Audio](https://github.com/grafite-audio)
- [Core framework](https://github.com/grafite-audio/grafite)
- [Architecture](https://github.com/grafite-audio/grafite/blob/develop/docs/ARCHITECTURE.md)
- [Roadmap](https://github.com/grafite-audio/grafite/blob/develop/docs/ROADMAP.md)
