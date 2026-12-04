---
name: find-goosehead-agent
description: Find a local Goosehead insurance agent for someone who wants help with home, auto or other personal insurance in the US. Use when the user asks for a Goosehead agent, an insurance agent near a zip code or city, or a Spanish-speaking insurance agent.
---

# Find a Goosehead agent

Use the `goosehead_agent_search` tool from the Goosehead connector that this plugin adds.

1. Get a location or an agent name. The tool accepts a 5-digit US zip code (for example `76247`), a city, ideally with its state (for example `Austin, TX`), a state, or an agent name. If the user hasn't given one, ask for it before searching.
2. Set `language` to `Spanish` or `English` when the user explicitly asks for that language. Otherwise leave it out.
3. Call `goosehead_agent_search` once with the location or name as `query`.
4. Show the agents in the order the tool returns them. For each one give the name, agency, city, state and phone number. Results may include agents outside the requested city, so use each agent's listed location rather than describing every result as nearby.
5. End with the `resultsUrl` the tool returns, so the user can see more agents on goosehead.com.

If no agents are found, suggest a nearby zip code or a larger city, and share the full-results link.

The tool only reads the public agent directory. It can't get quotes, buy policies or contact an agent; the user reaches out to the agent directly.
