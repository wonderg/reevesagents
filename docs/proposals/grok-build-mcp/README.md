# Grok Build MCP host proposal

Proposal for [issue #395](https://github.com/mertkayacs/reevesagents/issues/395). This branch contains the proposed plan and a [PR description draft](PR_BODY.md). Feature code and new tests await maintainer approval under the contribution guide.

## Scope

Grok Build already works as a worker. Add it as an MCP host so a Grok session can use the existing ReevesAgents tools. Cover the root package and the Windows sibling, using their existing server names and launchers. The shared host registry supplies the CLI, TUI, Web UI and MCP host actions.

Use Grok's native MCP management commands rather than editing its TOML. No new dependencies or release configuration changes are proposed.

## Proposed behavior

- Read status through the JSON list command and match the exact package server name.
- Register the resolved stdio launcher in user scope on explicit attach. Preserve separate argument boundaries and the root package's core/full tool selection.
- Leave an existing effective registration intact during normal or bulk attach. Refuse to overwrite when the status probe fails or returns malformed records.
- Use native add/update for an explicit forced replacement. Do not remove the existing registration first.
- Remove only the user registration on detach. Preserve project registrations, unrelated servers and the sibling package's server.
- Report scope and write failures through existing error handling without exposing serialized server settings.

A same-name project registration can shadow a user registration. It can remain visible after a successful user detach. A sequential status check cannot prevent another Grok process from changing the config concurrently.

## Implementation sequence after approval

1. Refresh issue feedback, contribution rules and overlapping work. Confirm the supported Grok CLI version.
2. Add failing tests to the existing installer suites for both packages. Cover exact names, scopes, malformed probes, repeat and bulk attach, force, refusal, and paths containing spaces.
3. Extend the existing installers with a Grok host entry and focused list/update handling. Keep other hosts on their existing paths.
4. Update host tables, CLI help and MCP documentation, including scope precedence.
5. Run focused tests, root and sibling verification, and installation-matrix checks. Use disposable homes and fake CLIs for deterministic checks.
6. Repeat the live Grok checks with the feature patch. Check native Windows executable and command-shim behavior through the sibling's command runner. Record untested versions and platforms.
7. Review the final patch and replace the draft's unchecked items with actual results before opening a PR against master.

## Baseline and limits

At upstream commit `c144598b21ef0e454271f118fafe5fe64c8e6ecc`, the root build passed. The host list omitted Grok, and attach/detach rejected it as an unknown CLI. The existing installer suites passed 38 root tests and 13 sibling tests on macOS.

Grok `2.0.15` (`f5c6f2a85b5a`, public `1.0.106`) passed offline checks on arm64 macOS with disposable user and project configs.

- `grok mcp add --scope user` and `grok mcp list --json` registered both names and preserved the launch arguments. Repeating `add` updated the root entry in place.
- A same-name project entry took precedence for each name. `grok mcp remove <name> --scope user` left the project config byte-for-byte intact and preserved the unrelated user entry.
- `grok mcp doctor --json reevesagents` completed a stdio handshake with the existing root server. `grok mcp list-tools reevesagents` found 40 tools in full mode and 8 with `--tools core`. Both the executable and entry point paths contained spaces.

The `reevesagents-win` registration used a placeholder command. The Windows launcher, interactive Grok sessions and the minimum compatible Grok release remain unverified. Restoring a forced replacement requires its previous settings.

## References

- [Contribution guide](../../../.github/CONTRIBUTING.md)
- [Grok Build MCP documentation](https://docs.grok.com/build/features/mcp-servers)
- [Reviewed Grok MCP command source](https://github.com/xai-org/grok-build/blob/2bdd1d6a6369de0e8c68132ea4539e9abd9e14a8/crates/codegen/xai-grok-pager/src/mcp_cmd.rs)
