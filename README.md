# Agent Skills

English | [한국어](README.ko.md)

A collection of skills for working with AI coding agents.

Each skill provides guidance for a specific task. Choose the skills that fit your project and workflow.

## Available Skills

### Architecture

| Skill | Focus |
| --- | --- |
| [React Page-first Architecture](architecture/react-page-first-architecture/SKILL.md) | Page-based ownership, shared modules, UI and model hooks, state, API calls, caching, and Effects |
| [NestJS Feature-first Architecture](architecture/nestjs-feature-first-architecture/SKILL.md) | Business modules, Features, UseCases, Resources, dependency injection, public APIs, transactions, and external interactions |
| [Rust Feature-first Architecture](architecture/rust-feature-first-architecture/SKILL.md) | Feature areas, actions and resources, file organization, public APIs, and platform-specific implementations |

## Usage

You can make these skills available across projects by symlinking individual
skill folders into your agent's global skills directory, where supported.
Keep each folder's `SKILL.md` and `references/` directory together.

You can also apply a skill to an individual task by providing its `SKILL.md`
and asking the agent to follow it.

For example:

> Use react-page-first-architecture to add filtering to the orders page.
> Follow the existing data-fetching approach and limit changes to this feature.

> Review the payment cancellation flow using nestjs-feature-first-architecture.
> Check code ownership and dependency boundaries, and include the location
> and concrete impact of each finding.

Each skill starts with `SKILL.md` and links to reference documents for specific decisions.

## Architecture Design Philosophy

Start with a focused scope, then separate responsibilities within it.

Organize code around a page, feature, or business capability so the agent can
understand and change related behavior within a clear boundary. Within that
boundary, separate UI, application flow, state, and external interactions
according to the needs of the technology.

This keeps related changes close together and gives the agent a smaller,
more coherent area to work in. Shared code and cross-boundary changes remain
available when the task requires them, with explicit ownership and dependencies.
