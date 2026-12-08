---
name: find-goosehead-agent
description: Find a Goosehead Insurance agent by US ZIP code, city, state or agent name, optionally filtered to agents who speak English or Spanish. Use when the user asks for a Goosehead agent, an insurance agent near a ZIP code or city, or a Spanish-speaking insurance agent for home, auto or other personal insurance in the US.
---

# Find a Goosehead agent

Use the plugin's `goosehead_agent_search` tool for requests to find or contact a Goosehead agent.

1. Get a US location first: a five-digit ZIP code (for example `76247`), a city, preferably with its state (for example `Austin, TX`), a state, or an agent name. If the user says only "near me" or gives no location, ask for it rather than guessing.
2. Pass that location or name as `query`. Set `language` to `English` or `Spanish` only when the user asks for that language; otherwise omit it.
3. Search once. Present only agents the tool returned, in its order. Include each agent's name, agency, city, state, and phone number.
4. Include the tool's `resultsUrl` as the full-results link on goosehead.com. If no agents are returned, say so, suggest a nearby ZIP code or larger city, and share the link.

The directory can return agents outside the requested city or ZIP area. Do not call an agent nearby solely because they appeared in search results. Show their actual city and state and let the user judge the location.

The tool only reads the public agent directory. It cannot provide an insurance quote, recommend coverage, buy a policy, or contact an agent for the user; the user reaches out to the agent directly. Explain those limits when relevant.
