<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/architecture-pattern</h1>
  <p>An agent skill with the architecture rules of a Turystack product that hold whatever the stack.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/architecture-pattern"><img src="https://img.shields.io/npm/v/@turystack/architecture-pattern" alt="npm version" /></a>
    <a href="https://github.com/turystack/architecture-pattern-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/architecture-pattern-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/architecture-pattern-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/architecture-pattern">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/architecture-pattern">npm</a> ·
    <a href="https://github.com/turystack/architecture-pattern-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Architecture constitution skill — the law that survives a change of stack: topology, layers, contracts, consistency, delivery boundaries, cross-stack seams, idempotency, resilience and observability. Installed into .claude/skills and/or .codex/skills via the turystack CLI.

- **Topology and layers:** what a project is made of, and what each layer may import.
- **Contracts and consistency:** how parts talk to each other, and what happens when a write reaches more than one of them.
- **Failure:** errors, idempotency and resilience at every boundary that leaves the process.
- **Security, observability, testing and data lifecycle**, one file each, so an agent opens only the one it needs.

## Installation

```bash
pnpm add -D @turystack/architecture-pattern
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills architecture --claude --yes   # .claude/skills
npx @turystack/cli skills --skills architecture --codex --yes    # .codex/skills
```

It lands as `turystack-architecture-pattern` and is rewritten on every install: a project reads it and never edits it. `turystack create` installs it into `.claude/skills` by itself.

## Contents

- [Architecture Constitution](00-overview.md)
- [Topology](01-topology.md)
- [Layers and boundaries](02-layers.md)
- [Contracts](03-contracts.md)
- [Consistency](04-consistency.md)
- [Delivery boundaries](05-delivery.md)
- [Errors](06-errors.md)
- [Structural security](07-security.md)
- [Observability](08-observability.md)
- [Idempotency](09-idempotency.md)
- [Resilience](10-resilience.md)
- [Testing](11-testing.md)
- [Data lifecycle](12-data-lifecycle.md)
- [Skill manifest](SKILL.md)

## Documentation

**https://tury.dev/libs/architecture-pattern**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/architecture-pattern-skill/blob/main/LICENSE) © Turystack
