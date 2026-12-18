# The Trusted Prop · Prop firm research MCP
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-thetrustedprop-prop-firm-research-mcp-2982eb7e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-thetrustedprop-prop-firm-research-mcp-2982eb7e)


Compare prop trading challenges, follow changes in payout rules and calculate best-day consistency, drawdown and profit splits. The Trusted Prop maintains this public, read-only connector. This repository contains its connection details, tool schemas and examples. The service runs at The Trusted Prop.

[Connect in Claude](https://claude.ai/directory/the-trusted-prop) · [Setup and examples](https://thetrustedprop.com/ai) · [Current tool definitions and sources](https://thetrustedprop.com/ai/sources.json)

## Connect

In an MCP client that supports remote servers, choose **Streamable HTTP**, set authentication to **None**, and paste the endpoint below.

```text
https://thetrustedprop.com/mcp
```

The public research tools are free to use. No account, API key, local installation or brokerage connection is required. Client plans and workspace permissions may vary.

## Verified rule changelog

Ask “What changed for Alpha Capital Group this week? Show the previous and new terms, affected programs and provider links.”

Use `get_rule_changelog` with an empty object for the latest published changes across all firms. For one firm, use the exact slug in its [public profile](https://thetrustedprop.com/prop-firms/alpha-capital-group).

```json
{"firm":"alpha-capital-group","query":"drawdown","limit":5}
```

Optional `since` and `until` select inclusive UTC verification dates in YYYY-MM-DD format. Copy `nextOffset` into `offset` with the same filters to continue. A null effective date means the date is unknown. [Open the public tracker](https://thetrustedprop.com/prop-firm-rule-changes).

### Migrating to version 2

Run `tools/list` again. Discover the firm by name with `search`. The firm result’s `id` is the bare slug in `/prop-firms/{slug}`. Pass it unchanged as `fetch.id`, in every `firm` field and in each comparison selection. Display names, numeric firm IDs, URLs and the old `firm:` prefix are rejected. Other document types retain their typed references.

## Questions to try

- **Check a rule change.** “How does the FTMO 1-Step best-day rule depend on the account order or merge date? Show the original notice, effective date and when the source was checked.”
- **Check consistency.** “Using net profit as the basis and a 35% limit, calculate my best-day percentage for +300, −100, +200 and +400 dollars. Show the math.”
- **Research payout reports.** “Compare published payout terms with recent dated trader reports for WeMasterTrade. Link each source and flag unverified claims.”

For the second example, the net profit is $800. The $400 best day represents 50% of that total and exceeds the example limit. A calculation alone cannot establish payout eligibility.

## Tools

| Task | Tools |
| --- | --- |
| Find and read public sources | `search`, `fetch` |
| Check rules and primary evidence | `get_firm_rules`, `find_rule_sources` |
| Find and compare challenges | `find_challenges`, `compare_challenges` |
| Research community experiences | `find_forum_discussions`, `get_trader_reviews` |
| Track verified before and after terms | `get_rule_changelog` |
| Trace announcements and rule changes | `get_firm_timeline` |
| Calculate account scenarios | `calculate_consistency`, `calculate_drawdown`, `calculate_profit_split` |

See [server.json](server.json) for registry metadata and [tools.json](tools.json) for a snapshot of the input schemas. The live server advertises the current tools through `tools/list`.

## Sources and privacy

Check the program, stage, account dates and provider’s current terms before relying on a rule. A source check date can differ from its effective date. Reviews and forum posts describe individual experiences and may be unverified.

Only use public research queries or anonymous example figures. Never send passwords, account identifiers, identity documents or brokerage credentials. The optional `source` field accepts a supported client name for aggregate usage statistics. Omit it when unknown.

The service provides information and calculations. It cannot access accounts, place trades or provide personalized financial advice.

[Terms](https://thetrustedprop.com/terms-and-conditions) · [Privacy](https://thetrustedprop.com/privacy-policy) · [Report a data issue](https://thetrustedprop.com/ai#connector-data)
