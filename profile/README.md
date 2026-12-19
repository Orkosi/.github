<p align="center">
  <a href="https://orkosi.com">
    <img src="https://raw.githubusercontent.com/Orkosi/.github/main/profile/banner.png" alt="Two pixel-art agents ride a blue pixel wave on surfboards, each working on a laptop. Headline: The only infrastructure for AI agents." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://orkosi.com"><b>Website</b></a> ·
  <a href="https://orkosi.com/docs"><b>Docs</b></a> ·
  <a href="https://orkosi.com/docs/public-api"><b>API</b></a> ·
  <a href="https://orkosi.com/build-with"><b>Build with your assistant</b></a> ·
  <a href="https://orkosi.com/pricing"><b>Pricing</b></a> ·
  <a href="https://status.orkosi.com"><b>Status</b></a>
</p>

## Everything an agent needs to run a product

Orkosi builds, hosts and maintains websites, apps and SaaS products from a written brief. The same account then does the work around the product: it publishes to social networks, runs ad campaigns, reads the analytics, takes bookings and watches what is said about the brand.

All of it is reachable from code and from an AI assistant, three ways:

- a **REST API** described by an [OpenAPI 3.1 document](https://orkosi.com/api/v1/public/openapi.json);
- an **MCP server** at `https://orkosi.com/api/v1/public/mcp`, for Claude, ChatGPT, Cursor, Gemini and any other client that speaks the protocol;
- a **client library** in eight languages, all with the same methods.

## Quick start

```bash
npm install @orkosi/node
```

```js
import Orkosi from '@orkosi/node';

const orkosi = new Orkosi(); // reads ORKOSI_API_KEY

// Create a product, then ask for work on it in plain words.
const { data: product } = await orkosi.products.createProduct({
  name: 'Harbour Notes',
  description: 'A booking site for a small sailing school.',
});

const { data: task } = await orkosi.tasks.createTask({
  product_id: product.id,
  title: 'Add a pricing page with three plans',
});

// Announce it on the social accounts connected in the app.
await orkosi.social.createSocialPost({
  content: 'Harbour Notes is open for the season.',
  platforms: ['linkedin', 'instagram'],
});
```

How to get an API key: [orkosi.com/docs/ai-agents](https://orkosi.com/docs/ai-agents). An assistant can also create the account itself: signing up is one call that answers with a key.

## Client libraries

Every library is written from the same API document, so a method has the same name and the same arguments in each language, and none of them needs anything beyond what its language ships with (Java adds Jackson; Rust adds `serde_json` and `ureq`).

| Language | Repository                                               | Install                                           |
| -------- | -------------------------------------------------------- | ------------------------------------------------- |
| Node.js  | [orkosi-node](https://github.com/Orkosi/orkosi-node)     | `npm install @orkosi/node`                        |
| Python   | [orkosi-python](https://github.com/Orkosi/orkosi-python) | `pip install orkosi`                              |
| Go       | [orkosi-go](https://github.com/Orkosi/orkosi-go)         | `go get github.com/Orkosi/orkosi-go`              |
| Ruby     | [orkosi-ruby](https://github.com/Orkosi/orkosi-ruby)     | `gem install orkosi`                              |
| PHP      | [orkosi-php](https://github.com/Orkosi/orkosi-php)       | `composer require orkosi/orkosi-php`              |
| Rust     | [orkosi-rust](https://github.com/Orkosi/orkosi-rust)     | `cargo add orkosi`                                |
| .NET     | [orkosi-dotnet](https://github.com/Orkosi/orkosi-dotnet) | `dotnet add package Orkosi`                       |
| Java     | [orkosi-java](https://github.com/Orkosi/orkosi-java)     | `mvn install` from the repository: see its README |

Each library is on the registry of its language, except Java, which installs from its repository until it is on Maven Central.

## For AI assistants and automation

| What                 | Repository                                                                   | For                                                            |
| -------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Command line         | [orkosi-cli](https://github.com/Orkosi/orkosi-cli)                           | The `orkosi` command, for a terminal, a script or CI           |
| Claude Code plugin   | [orkosi-claude-plugin](https://github.com/Orkosi/orkosi-claude-plugin)       | The MCP server and a skill, installed from the plugin menu     |
| Cursor plugin        | [orkosi-cursor-plugin](https://github.com/Orkosi/orkosi-cursor-plugin)       | The MCP server and the rule that tells the agent how to use it |
| Gemini CLI extension | [orkosi-gemini-extension](https://github.com/Orkosi/orkosi-gemini-extension) | The MCP server and its instructions for Gemini                 |
| Agent Skill          | [orkosi-skill](https://github.com/Orkosi/orkosi-skill)                       | A skill for Claude and any agent that reads Agent Skills       |
| MCP server           | [orkosi-mcp](https://github.com/Orkosi/orkosi-mcp)                           | The remote address and how any MCP client adds it              |
| Agent plugin         | [orkosi-plugin](https://github.com/Orkosi/orkosi-plugin)                     | The MCP server and a skill for Copilot CLI, Hermes and Kiro    |
| n8n node             | [n8n-nodes-orkosi](https://github.com/Orkosi/n8n-nodes-orkosi)               | Products, tasks, social posts and free tools in a workflow     |

Any other client connects to the MCP server directly: `https://orkosi.com/api/v1/public/mcp`.

## What the API covers

| Area                         | What an agent does with it                                                      |
| ---------------------------- | ------------------------------------------------------------------------------- |
| Products                     | Create a site, an app or a SaaS product; read its status, analytics and revenue |
| Tasks                        | Ask for work in plain words, follow it, approve it, read the report             |
| Social                       | Write, schedule and publish posts on the connected accounts; read their numbers |
| Ads                          | Campaigns, ad sets, ads and creatives, put live on Meta; budgets and results    |
| Brand radar                  | What is said about a business on the web, Reddit, X and elsewhere               |
| Bookings                     | Services, team, free times, appointments and clients of a product               |
| Agents, templates, protocols | The team that does the work, and the repeatable procedures it runs              |
| Companies                    | Workspaces and their members                                                    |
| Billing                      | Costs, credits and payment links                                                |
| Free tools                   | SEO, text, data and developer utilities that use no credits                     |

The full list, method by method, is in each library's `API.md`.

## Support and security

- Questions and problems: [orkosi.com/support](https://orkosi.com/support)
- Reporting a vulnerability: [orkosi.com/bounty](https://orkosi.com/bounty)
- Service state: [status.orkosi.com](https://status.orkosi.com)

The repositories here are published from the Orkosi platform. Each one is a complete copy you can read, install and fork; a change to a library is made at its source and published again.
