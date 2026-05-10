# Pi Architecture Diagrams

This directory contains Mermaid diagrams derived from `pi.dev` and the repository docs.

## Diagram Set

- `01-system-architecture.mmd`: Top-level system architecture and package layering
- `02-pi-ai-principles.mmd`: `pi-ai` provider and model abstraction
- `03-agent-core-principles.mmd`: `pi-agent-core` execution loop and event flow
- `04-coding-agent-principles.mmd`: `pi-coding-agent` runtime assembly and modes
- `05-session-compaction-principles.mmd`: session tree, compaction, and branch summaries
- `06-web-ui-principles.mmd`: browser-side UI integration around `pi-web-ui`

## Source Basis

Website summaries:
- `https://pi.dev`
- `https://pi.dev/docs/latest`

Repository docs and code:
- `README.md`
- `packages/coding-agent/README.md`
- `packages/coding-agent/docs/index.md`
- `packages/coding-agent/docs/sdk.md`
- `packages/coding-agent/docs/rpc.md`
- `packages/coding-agent/docs/compaction.md`
- `packages/coding-agent/docs/session-format.md`
- `packages/coding-agent/docs/extensions.md`
- `packages/agent/README.md`
- `packages/web-ui/README.md`
- `packages/coding-agent/src/core/agent-session-services.ts`
- `packages/coding-agent/src/core/resource-loader.ts`

## Notes

- The diagrams focus on documented runtime relationships, not undocumented deployment topology.
- The repository is a publishable toolchain monorepo, not a service-infrastructure repository.
- Mermaid syntax should be checked with `mmdc` after editing.
