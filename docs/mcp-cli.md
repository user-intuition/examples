# Use the same workflow through MCP and CLI

See the [public docs](https://docs.userintuition.ai/mcp-server/overview) for client setup. The runnable TypeScript examples use REST. The prompts below use hosted MCP.

## Hosted MCP

Add `https://mcp.userintuition.ai/mcp` as a remote connector in an OAuth-capable client and complete browser sign-in. This is the default 38-tool catalog. `/research/mcp` advertises the same tools.

For webhooks, external-panel administration, advanced exports, or advanced Research Hub operations, add `https://mcp.userintuition.ai/full/mcp` as a separate remote connector, for example **User Intuition (Full)**. Complete browser sign-in for that URL and select the new connection to discover all 80 tools. Your workspace permissions still apply.

Keep real credentials out of source control. Ask the agent to list your studies to verify authorized access.

Try these workflows with the default connection:

| Workflow | Prompt | Tools |
| --- | --- | --- |
| Conduct a study | Help me plan interviews about why customers hesitate before trying our product. Ask for missing audience details. Show the saved plan and recruitment estimate before launching anything. | `create_study`, `customize_study`, `get_job` for queued planning, `get_study`, `review_study`, and `estimate_panel` for panel recruitment. After explicit approvals, `launch_panel` and `approve_panel_launch` when required. Track fielding with `get_fielding_progress`. |
| Retrieve study results | Show this study's report overview, check evidence coverage and freshness, then open an interview cited in the report. | `get_study_report` with `overview`, `evidence_coverage`, and `references`, then `get_interview`. |
| Search research | Search these studies for price objections. Return relevant evidence with sources and sample context. | `search_research` with the selected IDs in `filters.study_ids`. Follow report or interview sources with `get_study_report` or `get_interview`. |

## Local stdio

Local stdio uses the full catalog by default and authenticates with an API key.

```json
{
  "mcpServers": {
    "userintuition": {
      "command": "npx",
      "args": ["-y", "@userintuition-ai/mcp"],
      "env": {"USERINTUITION_API_KEY": "ui_sk_your_key_here"}
    }
  }
}
```

## CLI

```sh
npx -y @userintuition-ai/mcp login
npx -y @userintuition-ai/mcp list
npx -y @userintuition-ai/mcp describe get_study_report
npx -y @userintuition-ai/mcp get_study_report --study_id YOUR_STUDY_ID
npx -y @userintuition-ai/mcp get_interview --interview_id YOUR_INTERVIEW_ID
```

Use the current command schema for exact options. CLI and REST field shapes may differ.

Paid panel launch and invitations require the same plan, recruitment, and cost review whichever transport you use. If a command fails or a write response is lost, inspect the output and current state before retrying.
