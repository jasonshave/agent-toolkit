# Why the toolkit keeps shipit

Reviewed on November 29, 2026, against Anthropic's
[November 23 Claude Ship announcement](https://claude.com/resources/articles/introducing-claude-ship),
the [Claude Code command documentation](https://code.claude.com/docs/en/ship-command), and
[skill name precedence](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name).
These describe the product at review time; consult the linked documentation for subsequent changes.

The workflows overlap in creating PRs and addressing feedback, checks and conflicts. The toolkit
keeps its workflow because it covers implementation, mandatory local validation, merge ownership
and cleanup across assistants. Version 2.2 renames it to `shipit` and removes the old command.

| Behavior | Claude Code's bundled `/ship` | Toolkit `shipit` |
|---|---|---|
| Starting point | A finished change | A requested feature or fix, including implementation |
| Before pushing | Can commit, push and open the PR before reviewing | Requires all affected local checks, including full client tests, lint, types and production build for client changes |
| Review and fixes | Runs Code Review and watches findings, feedback, checks and conflicts | Inspects the diff and owns corrections, local revalidation and conflicts under repository rules |
| Merge ownership | Normal flow leaves merging to the user; unattended watch blocks merge and auto-merge commands | Enables and verifies authorized auto-merge, respects branch protections and verifies the actual merge |
| Native Windows | No unattended watch starts | Uses available host tools and short status checks |
| Host scope | Claude Code | Shared workflow for Claude Code, Codex, Copilot and Grok |
| Cleanup | The cited command guide does not promise task worktree/build cleanup | Requires verified cleanup of task-owned services, worktrees and outputs |

An already-enabled auto-merge can complete while Claude watches a PR. The distinction is that the
toolkit explicitly owns enabling it and verifying completion. This is a workflow instruction,
not an additional hosted review or approval service.

The separately administered Claude Ship service combines Code Review, PR Steward and Claude
Approvals, with repository approval policies. The toolkit does not replace those services.

Claude Code gives its bundled `/ship` precedence over a personal or project skill named `ship`;
plugin skills have qualified names. Renaming avoids both the direct-install collision and
ambiguity in the plugin's command list. Use `/shipit` for direct installs,
`/jason-toolkit:shipit` in the Claude plugin, or `$shipit` in Codex.

For direct-install migration commands, see [Update and uninstall](../README.md#update-and-uninstall).
