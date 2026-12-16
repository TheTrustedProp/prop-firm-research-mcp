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
| Trace announcements and rule changes | `get_firm_timeline` |
| Calculate account scenarios | `calculate_consistency`, `calculate_drawdown`, `calculate_profit_split` |

See [server.json](server.json) for registry metadata and [tools.json](tools.json) for a snapshot of the input schemas. The live server advertises the current tools through `tools/list`.

## Sources and privacy

Check the program, stage, account dates and provider’s current terms before relying on a rule. A source check date can differ from its effective date. Reviews and forum posts describe individual experiences and may be unverified.

Only use public research queries or anonymous example figures. Never send passwords, account identifiers, identity documents or brokerage credentials. The optional `source` field accepts a supported client name for aggregate usage statistics. Omit it when unknown.

The service provides information and calculations. It cannot access accounts, place trades or provide personalized financial advice.

[Terms](https://thetrustedprop.com/terms-and-conditions) · [Privacy](https://thetrustedprop.com/privacy-policy) · [Report a data issue](https://thetrustedprop.com/ai#connector-data)
