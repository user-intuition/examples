# User Intuition examples

Add qualitative research with real people to an AI agent or product: plan a study, recruit participants, conduct AI-moderated interviews, retrieve source-linked results, and search previous research. Your application owns the broader reasoning and customer experience.

[API documentation](https://docs.userintuition.ai/api-reference/introduction) · [MCP setup](https://docs.userintuition.ai/mcp-server/overview) · [Skills](https://github.com/user-intuition/skills) · [Pricing](https://www.userintuition.ai/pricing/) · [Research infrastructure](https://www.userintuition.ai/platform/research-infrastructure/)

| Example | What you learn | Command |
| --- | --- | --- |
| [Conduct a study](examples/conduct-a-study/) | Create, customize, review, estimate, launch, monitor, and retrieve | `npm run study` |
| [Retrieve study results](examples/retrieve-study-results/) | Read report sections and follow references to interviews | `npm run results` |
| [Search research](examples/search-research/) | Find indexed evidence and retrieve sources | `npm run search` |

Using an agent such as Claude Code, Codex or Cursor instead of writing code? The [User Intuition skills](https://github.com/user-intuition/skills) package the same workflows as Agent Skills, with the hosted MCP server.

## Run without an account or spending

Requires Node.js 22.18 or later. The examples use native TypeScript support; dependencies are needed only for type checking.

```sh
git clone https://github.com/user-intuition/examples.git
cd examples
npm run demo
```

The default is fixture mode: no credentials, network calls, invitations, or recruitment (see [Limits](#limits)).

For agent frameworks, see the [OpenAI Agents SDK, LangChain, and Vercel AI SDK examples](toolkits/README.md). They connect to the authenticated read-only MCP profile.

For signed webhook verification and bounded job polling in TypeScript and Python,
see the [SDK companion helpers](docs/sdk-helpers.md). They stay outside generated
API clients so regeneration preserves them.

## Connect a live account

Create an organization-scoped API key in Manage Account → API Keys. Supply it through your shell or secret manager, never browser-side application code or source control.

```sh
# Set USERINTUITION_API_KEY securely in your environment first.
npm run results -- --live --study YOUR_STUDY_ID
```

`--live` is explicit. Read-only examples do not generate reports or start studies. The study example exposes separate commands for writes and requires an additional approval flag for paid panel launch. Follow its guide before running it. Platform interview charges and recruitment costs are separate; use the actual estimate for your audience, country, and study.

## API, MCP, or CLI?

Use REST for direct application code. Use MCP when an agent should discover and call research operations. Use CLI for shell workflows. The runnable examples in this repository call REST. The [MCP and CLI walkthrough](docs/mcp-cli.md) shows how to run the same workflows from an agent or shell. The default hosted `/mcp` connection advertises 38 tools. The walkthrough also explains how to add `/full/mcp` when you need the full 80-tool catalog.

The research workflow returns evidence. Your agent decides whether it answers the question, compares it with other information, and makes recommendations. Keep sample context and cite original sources when reusing findings.

## Development

```sh
npm ci
npm run typecheck
npm test
npm run demo
npm run check:release -- /path/to/released-openapi.json
```

Tests cover reference resolution, explicit launch approval, invalid inputs, and failure handling. [CI](.github/workflows/ci.yml) runs `npm ci`, typecheck, tests and the demo in fixture mode on every pull request. The release check detects missing paths and fields; the recorded staging calls provide the separate live check.

## Limits

### Fixture mode

Fixtures are fictional. They demonstrate control flow and data handling; they are not real interviews, measured product performance, or a hosted sandbox.

### Compatibility

The report and search examples were reconciled with the staging and production OpenAPI schemas on October 5, 2026, and their read-only calls were checked against a staging study. See [release-contract.json](release-contract.json) and the [verification record](docs/release-check.md). Authenticated production behavior was not tested by this check.

The public API reference remains authoritative as the service evolves. This repository is an example integration, not an official SDK or a guarantee of compatibility with every version.

## Support and contributions

For product/API support: [support@userintuition.ai](mailto:support@userintuition.ai). For an example defect, open an issue with the example name, Node version, and a sanitized reproduction. Never include API keys, participant identities, private transcripts, or account exports.

Examples are licensed under MIT. The service has its own [terms](https://www.userintuition.ai/terms/).

## Agent discovery and source snippets

Fetch [examples.json](https://raw.githubusercontent.com/user-intuition/examples/main/examples.json) for per-workflow commands, inputs, outputs, side effects, and raw source URLs. The source files run inside this repository and import shared helpers; clone the repository before running them.

Documentation pages include the complete TypeScript file and are generated from executable source:

```sh
npm run docs:sync -- --docs /path/to/userintuition-docs
```

Run this after source changes, then run the example tests and demos. Do not independently edit the generated code snippets.

## Published evaluations

See [historical client results and coverage limits](evaluations/2026-10-03-mcp-0.16.5/README.md). Published extracts use anonymized identifiers and identify missing recordings explicitly. They are not a fresh certification of the current release.

See [observed tool context and measurement limits](evaluations/2026-10-07-tool-context/README.md) before using wire-size estimates to slim schemas.
