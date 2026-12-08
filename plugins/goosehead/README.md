# Goosehead Insurance plugin

Find Goosehead Insurance agents from Claude or ChatGPT. Ask for an agent near a US ZIP code or city, and the assistant returns up to five agents from the Goosehead directory with their name, agency, city, state and phone number, plus a link to the full results on goosehead.com. You can also ask for agents who speak Spanish or English.

The plugin is free and needs no account or sign-in.

## What's in the plugin

| Component | What it does |
| --- | --- |
| MCP server `goosehead` | Connects to the MCP server at `https://mcp.goosehead.com/mcp`. The server provides one read-only tool, `goosehead_agent_search`, and a `find_goosehead_agent` prompt. |
| Skill `find-goosehead-agent` | Tells the assistant how to use `goosehead_agent_search`: ask for a location if needed, search once, and show only the returned agents and the full-results link. |

## What it sends and fetches

- **Sends**: only the ZIP code, city, state or agent name you search for, and the language filter if you set one, to the Goosehead MCP server. That server queries Goosehead's own agent service, which searches the public agent directory.
- **Fetches**: public agent listings with each agent's name, agency, city, state and phone number. Email addresses, ZIP codes and internal IDs are not returned.
- **Does not access**: your chat history, the assistant's memory, your files, or anything on your computer.
- **Does not change anything**: the tool is read-only. It never creates, changes or deletes data.

## Example prompts

- "Find a Goosehead agent near 76247."
- "I just moved to Austin, TX. Who can help me with home and auto insurance?"
- "Find a Spanish-speaking Goosehead agent in San Antonio."

## Limits and troubleshooting

Each search returns up to five agents, for US locations only. Search with a 5-digit ZIP code, a city (with its state, such as Austin, TX), a state, or an agent name. The language filter accepts English or Spanish. Results can include agents outside the requested city, so check each agent's city and state.

The plugin finds agents. It does not produce insurance quotes, recommend coverage, sell policies, or contact an agent for you.

| What the assistant tells you | What to do |
| --- | --- |
| No Goosehead agents were found for that location | Try a nearby ZIP code or a larger city, or open the full-results link |
| Invalid params. query must be a non-empty agent name, city, state, or US zip code | Enter a name, city, state or ZIP code |
| agent-service is rate limited. Wait a minute and try again. | Wait a minute and ask again |
| agent-service is temporarily unavailable, could not be reached, or did not respond in time | Try again shortly, or search at [goosehead.com/agents](https://www.goosehead.com/agents/) |

## Privacy

See the [Goosehead privacy policy](https://www.goosehead.com/privacy-policy/) for how Goosehead collects, uses and keeps data. Operational logs record only the tool name, outcome and response time, and are kept for 120 days. Search terms and results are not logged.

## Support

- Help with the plugin: aisupport@goosehead.com
- Find an agent without an AI assistant: [goosehead.com/agents](https://www.goosehead.com/agents/)

## License

MIT. See [LICENSE](LICENSE).
