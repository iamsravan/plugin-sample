# Goosehead Insurance plugin for Claude

Goosehead Insurance tools in Claude. Ask for an agent near a US zip code or city, and Claude returns up to five agents from the Goosehead directory with their name, agency, city, state and phone number, plus a link to the full results on goosehead.com. You can also ask for agents who speak Spanish or English.

The plugin is free and needs no account or sign-in.

## What's in the plugin

| Component | What it does |
| --- | --- |
| MCP server `goosehead` | Connects Claude to the MCP server at `https://mcp.goosehead.com/mcp`, set in [`.mcp.json`](.mcp.json). The server provides one read-only tool, `goosehead_agent_search`, and a `find_goosehead_agent` prompt. |
| Skill `find-goosehead-agent` | Tells Claude how to use `goosehead_agent_search`: ask for a location if needed, search once, and show the agents and the full-results link. |

## What it sends and fetches

- **Sends**: only the zip code, city, state or agent name you search for, and the language filter if you set one, to the configured Goosehead MCP server. That server queries Goosehead's own agent service, which searches the public agent directory.
- **Fetches**: public agent listings with each agent's name, agency, city, state and phone number. Email addresses, ZIP codes and internal IDs are not returned.
- **Does not access**: your chat history, Claude's memory, your files, or anything on your computer.
- **Does not change anything**: the tool is read-only. It never creates, changes or deletes data.

## Example prompts

- "Find a Goosehead agent near 76247."
- "I just moved to Austin, TX. Who can help me with home and auto insurance?"
- "Find a Spanish-speaking Goosehead agent in San Antonio."

## Limits and troubleshooting

Each search returns up to five agents, for US locations only. Search with a 5-digit zip code, a city (with its state, such as Austin, TX), a state, or an agent name. The language filter accepts English or Spanish.

| What Claude tells you | What to do |
| --- | --- |
| No Goosehead agents were found for that location | Try a nearby zip code or a larger city, or open the full-results link |
| Invalid params. query must be a non-empty agent name, city, state, or US zip code | Enter a name, city, state or zip code |
| agent-service is rate limited. Wait a minute and try again. | Wait a minute and ask again |
| agent-service is temporarily unavailable, could not be reached, or did not respond in time | Try again shortly, or search at [goosehead.com/agents](https://www.goosehead.com/agents/) |

## Privacy

See the [Goosehead privacy policy](https://www.goosehead.com/privacy-policy/) for how Goosehead collects, uses and keeps data. Operational logs record only the tool name, outcome and response time, and are kept for 120 days. Search terms and results are not logged.

## Support

- Help with the plugin: aisupport@goosehead.com
- Find an agent without Claude: [goosehead.com/agents](https://www.goosehead.com/agents/)

## Releasing updates

> **Raise `version` in `.claude-plugin/plugin.json` with every release.** If `version` stays the same, installed copies report "already at the latest version" and users keep the old plugin, even after you push new files.

- Change the description, README or a skill, raise `version`, then push to the tracked branch or tag. The directory scans the new version, and by default an Anthropic reviewer publishes it. No resubmission is needed.
- Until the new version is published, the listing keeps serving the last published one.
- Changes to the MCP server's tools need no plugin release. Deploy the server and users get them.

## Submission TODOs

- Replace the `repository` placeholder in `.claude-plugin/plugin.json` with the public GitHub repository URL.
- Replace the `documentationUrl` placeholder in `.claude-plugin/plugin.json` with the final HTTPS documentation URL.
- Verify that the public MCP endpoint `https://mcp.goosehead.com/mcp` resolves and passes MCP initialization from outside the network before submitting.

## License

MIT. See [LICENSE](LICENSE).
