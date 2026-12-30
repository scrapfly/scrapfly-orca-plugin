# Scrapfly for Orca

![Scrapfly for Orca: web scraping for your coding agents](images/cover.png)

Web scraping for the coding agents you run in [Orca](https://orca.dev). This plugin connects them to
[Scrapfly](https://scrapfly.io)'s hosted MCP server, so they can read web pages, take screenshots,
extract data and use cloud browsers.

It only adds the connection: no code runs on your computer and no API key is stored in the plugin.

## Install

1. In Orca, open **Settings → Plugins**, search for **Scrapfly** and install it. It needs Orca 1.4.276 or newer.
2. Open **Settings → MCP servers**. Under **From plugins**, sign in to Scrapfly and choose which
   agents and workspaces can use it.
3. Start a new agent session.

You need a Scrapfly account. [Create one](https://scrapfly.io/register) if you don't have it yet.

## Try it

```text
Use Scrapfly to read https://web-scraping.dev/products and list the products with their prices.
```

```text
Use Scrapfly to take a screenshot of https://web-scraping.dev at phone size.
```

## Credits and data

Your agents spend API credits from your Scrapfly plan. See [pricing](https://scrapfly.io/pricing) and
[what each tool does](https://scrapfly.io/docs/mcp/tools).

The addresses your agents ask for go to Scrapfly, and the page content comes back into the agent's
session. Web pages can contain text written to mislead agents, so review what an agent does with them.

Scrapfly's [terms of service](https://scrapfly.io/terms-of-service) and
[privacy policy](https://scrapfly.io/privacy-policy) apply.

## Development

```sh
orca plugin validate .
orca plugin dev watch .
```

## License

[MIT](LICENSE)
