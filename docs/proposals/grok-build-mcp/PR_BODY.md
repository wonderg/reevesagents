*PR description draft for a future patch. Issue #395 still needs maintainer approval.*

## Summary

[Issue #395](https://github.com/mertkayacs/reevesagents/issues/395) proposes Grok Build as an MCP host. ReevesAgents can already start Grok as a worker. The proposed change would let a Grok session use the agent-control tools.

## Scope

- [x] Stable CLI/TUI
- [x] Web UI
- [x] Docs or release packaging

The proposal covers host status, attach and detach in both ReevesAgents packages. Each package would use Grok's own MCP commands and its existing server name. The Web UI would pick up Grok through the shared host registry.

## Checks

The offline baseline used Grok `2.0.15` (`f5c6f2a85b5a`, public `1.0.106`) on arm64 macOS.

- Native add, list and user-scoped remove passed for both registration names. Project entries shadowed user entries and survived removal. An unrelated entry also survived.
- Grok's MCP doctor and tool listing passed against the existing root server with spaces in its launcher paths. Grok found 40 tools by default and 8 with `--tools core`.

The Windows registration used a placeholder command. Native Windows execution and the minimum compatible Grok release remain unverified.

### Future patch

- [ ] `pnpm typecheck`
- [ ] `pnpm lint`
- [ ] `pnpm test`
- [ ] `pnpm build`
- [ ] `pnpm smoke:cli`
- [ ] `pnpm check:package`
- [ ] `pnpm check:install-matrix`

## Notes

- Target branch: `master`
- Risk: Grok can have user and project registrations with the same name. Detach must target user scope so the project entry survives.
