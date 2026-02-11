# gitlab-issue-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-blue.svg)](https://github.com/weiting-tw/gitlab-issue-skills)

AI-powered GitLab Issue management skills for Claude Code. Automate issue creation, splitting, analysis, organization, and Draft MR generation with intelligent AI assistance.

## Features

This plugin provides 7 powerful skills to streamline your GitLab workflow:

- **`/issue-init`** — Interactive setup wizard for `.issue-config.json` configuration
- **`/issue-create`** — Smart issue creation with discussion and command modes
- **`/issue-split`** — AI-powered issue decomposition into manageable sub-issues
- **`/issue-discuss`** — Convert conversations to structured GitLab issues
- **`/issue-organize`** — Batch organize and label existing issues
- **`/issue-analyze`** — Cross-repo impact analysis with confidence scoring
- **`/issue-to-mr`** — Auto-generate Draft MRs with pipeline self-verification

## Prerequisites

Before using this plugin, ensure you have:

- **Claude Code CLI** installed and configured
- **GitLab MCP Server** configured in `~/.claude/.mcp.json`
- **GitLab Personal Access Token** with `api` scope

### GitLab MCP Server Configuration

Add the following to your `~/.claude/.mcp.json`:

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-gitlab"],
      "env": {
        "GITLAB_PERSONAL_ACCESS_TOKEN": "your-token-here",
        "GITLAB_API_URL": "https://gitlab.com/api/v4"
      }
    }
  }
}
```

## Installation

```bash
# Add marketplace
claude plugin marketplace add weiting-tw/gitlab-issue-skills

# Install plugin
claude plugin install gitlab-issue-skills
```

## Quick Start

1. **Initialize configuration:**
   ```
   /issue-init
   ```
   This creates a `.issue-config.json` file in your project with interactive prompts.

2. **Create your first issue:**
   ```
   /issue-create
   ```
   Follow the guided workflow to create a well-structured GitLab issue.

3. **Split a complex issue:**
   ```
   /issue-split
   ```
   Let AI decompose a large issue into manageable sub-tasks.

## Configuration

The plugin uses `.issue-config.json` to store project-specific settings. Example configuration:

```json
{
  "gitlab": {
    "groupPath": "your-group",
    "defaultProjectId": "123",
    "defaultProjectPath": "your-group/your-project"
  },
  "defaults": {
    "labels": ["from-claude"],
    "confidential": false,
    "dryRun": true
  }
}
```

See [`.issue-config.json.example`](./.issue-config.json.example) for a complete configuration template.

## Skills Reference

| Skill | Trigger | Description |
|-------|---------|-------------|
| **issue-init** | `/issue-init` | Interactive setup wizard for project configuration |
| **issue-create** | `/issue-create` | Create issues with discussion or command mode |
| **issue-split** | `/issue-split` | AI-powered decomposition of complex issues |
| **issue-discuss** | `/issue-discuss` | Convert conversations to structured issues |
| **issue-organize** | `/issue-organize` | Batch organize and label existing issues |
| **issue-analyze** | `/issue-analyze` | Cross-repo impact analysis (observer mode) |
| **issue-to-mr** | `/issue-to-mr` | Auto-generate Draft MRs with pipeline verification |

### Detailed Skill Documentation

Each skill includes comprehensive inline documentation. Use `/help <skill-name>` in Claude Code for detailed usage instructions.

## Known Issues & Workarounds

### `create_issue_note` returns 404 "Discussion Not Found"

**Workaround:** The plugin automatically uses GraphQL `createNote` mutation via `execute_graphql` instead of the REST API.

### `get_repository_tree` recursive parameter

**Note:** The `recursive` parameter must be boolean `true`, not string `"true"`. The plugin handles this automatically.

### Parallel MCP Calls

When one MCP call errors in a batch, sibling calls may fail. The plugin implements automatic retry logic for failed operations.

## Advanced Features

### Pipeline Self-Verification (`/issue-to-mr`)

The `issue-to-mr` skill includes intelligent pipeline monitoring:

1. Creates Draft MR with all necessary changes
2. Monitors GitLab CI/CD pipeline execution
3. Analyzes job failures and automatically applies fixes
4. Retries up to 3 times before reporting to user
5. Common fixes: missing imports, type mismatches, namespace issues

### Cross-Repo Impact Analysis (`/issue-analyze`)

Uses a three-layer funnel approach:

1. **Domain Classification** — Identifies relevant repositories
2. **Repository Tree Scan** — Finds potentially affected files
3. **Deep File Analysis** — Evaluates actual impact

Generates confidence scores (HIGH/MEDIUM/LOW/INSUFFICIENT) and complexity estimates (S/M/L/XL).

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

Built for the Claude Code ecosystem with GitLab MCP Server integration.

---

**Note:** This plugin is in active development. Features and APIs may change. Please report issues on the [GitHub repository](https://github.com/weiting-tw/gitlab-issue-skills/issues).
