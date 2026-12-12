# The Super Prime MCP server

[![The Super Prime MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.thesuperprime/property-search/badges/score.svg)](https://glama.ai/mcp/connectors/com.thesuperprime/property-search)

<!-- mcp-name: com.thesuperprime/property-search -->

The official MCP (Model Context Protocol) server for [The Super Prime](https://thesuperprime.com), an international publication on prime and super-prime real estate.

Use it to search prime homes for sale, local area data and market research from inside Claude, ChatGPT, Gemini and any other MCP client.

- **Free and read-only.** No sign-in and no API key.
- **Remote server.** Nothing to install.
- **Transport:** Streamable HTTP

```
https://thesuperprime.com/wp-json/tsp/v1/mcp
```

The Super Prime is not the selling agent. Enquiries go to the agent marketing each home.

## Connect

| App | How |
|---|---|
| Claude | Add [The Super Prime from the Claude directory](https://claude.ai/directory/the-super-prime) |
| ChatGPT | Add [The Super Prime in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ae7996a53c48191b60d9b563b4a9b64) |
| Gemini | Settings → Connected Apps → Add a custom app, then paste the server URL |
| Any other MCP client | Add a remote server with the URL above. No auth headers needed. |

Example config for MCP clients that use a JSON file:

```json
{
  "mcpServers": {
    "the-super-prime": {
      "url": "https://thesuperprime.com/wp-json/tsp/v1/mcp"
    }
  }
}
```

Full setup steps for each app: <https://thesuperprime.com/ai/>

## Tools

| Tool | What it does |
|---|---|
| `search_properties` | Search homes by area, postcode, street or building, agency, price (any currency), bedrooms, property type and features such as a pool or garden. In England and Wales, filter by what is nearby: schools, transport times, flood risk, road noise, air quality, broadband, mobile signal, listed status, conservation areas, Green Belt, golf, Michelin-starred restaurants, private members' clubs, parks, heliports and private jet airports. |
| `get_property` | Full details of one home, including local area data. |
| `similar_properties` | Homes similar to a given home. |
| `get_agent_contact` | The marketing agent's name, phone number and enquiry link for a home. |
| `list_areas` | Areas that have listings. |
| `list_agencies` | Agencies that have listings. |
| `search_articles` | Search The Super Prime's news and market research. |
| `get_article` | Read one article. |
| `list_knowledge` | List area guides and guides to the app. |
| `get_knowledge` | Read one area guide or app guide. |

## Example questions

- "Show me houses in Belgravia over £10m"
- "Flats in Kensington with low flood risk and a quiet street"
- "Country houses near a golf club"
- "Which home in Knightsbridge is closest to Harrods?"
- "What did The Super Prime write about the Savills prime central London index?"

## Rules

- Asking prices only. No previous prices, price-cut amounts or sold prices.
- Read-only. The server does not book viewings, send enquiries or take payments.
- Local data comes from public sources and is a guide only. Distances are straight-line. Always check with the agent.

## More for AI agents

- llms.txt: <https://thesuperprime.com/llms.txt>
- Knowledge bundle (Open Knowledge Format): <https://thesuperprime.com/okf/index.md> ([zip](https://thesuperprime.com/okf/okf.zip))
- App guide: <https://thesuperprime.com/okf/guides/tsp-app.md>
- Official MCP Registry: `com.thesuperprime/property-search`

## Contact

Questions or problems: <https://thesuperprime.com/contact-us/>

Privacy policy: <https://thesuperprime.com/privacy-policy/> · Terms: <https://thesuperprime.com/terms-and-conditions/>

This repository documents the hosted server. The server code is not published here.
