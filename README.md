# Exec Leverage MCP server

Exec Leverage is an Advisory OS for independent business advisors. This is the public home of its remote MCP server, listed in the official MCP Registry as `com.execleverage/advisory-os`.

Connect it to the AI assistant you already use and work your client book in plain language: list your clients, run a business valuation, read the business score, check lender readiness, build the growth plan, prep for the next meeting and log your notes. Every answer is read from your own Exec Leverage workspace, live.

This repository holds documentation only. The server is hosted by Exec Leverage; there is nothing to install or run.

## Connect

| | |
| --- | --- |
| Server URL | `https://app.execleverage.com/api/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1: authorization code with PKCE (S256) and dynamic client registration |
| Scopes | `plan:read` `plan:write` `financials:read` `financials:write` |
| Account | A paid Exec Leverage advisor account, or an owner account invited by an advisor |

Your assistant discovers the sign in by itself from the server's OAuth metadata. You sign in to Exec Leverage once in the browser window it opens and approve the access. There is no client id to register and no secret to copy.

What the connection can do: https://execleverage.com/connect-ai

### VS Code with GitHub Copilot

Add this to `.vscode/mcp.json` in a workspace, or to your user `mcp.json`:

```json
{
  "servers": {
    "exec-leverage": {
      "type": "http",
      "url": "https://app.execleverage.com/api/mcp"
    }
  }
}
```

Or from a terminal:

```sh
code --add-mcp '{"name":"exec-leverage","type":"http","url":"https://app.execleverage.com/api/mcp"}'
```

Start the server from the `mcp.json` file or the MCP Servers list, choose **Allow** when VS Code asks to sign in, and sign in to Exec Leverage. The tools then show up in Copilot Chat in agent mode.

### Claude (web and desktop)

1. Open **Settings**, then **Connectors**, then **Add custom connector**.
2. Name: `Exec Leverage`. URL: `https://app.execleverage.com/api/mcp`.
3. Choose **Add**, then **Connect**, and sign in to Exec Leverage.

### Claude Code

```sh
claude mcp add --transport http exec-leverage https://app.execleverage.com/api/mcp
```

Then run `/mcp` inside Claude Code and choose **Authenticate**.

### Other MCP clients

Any client that speaks Streamable HTTP and the MCP authorization spec can connect: point it at `https://app.execleverage.com/api/mcp` and it will find the authorization server through `/.well-known/oauth-protected-resource`.

```json
{
  "mcpServers": {
    "exec-leverage": {
      "url": "https://app.execleverage.com/api/mcp"
    }
  }
}
```

## What you can ask

- "List my clients and tell me which ones I have not met in a month."
- "What is Harbourview Plumbing worth today, and what moved it since the last report?"
- "Prep me for tomorrow's call with Northline Dental."
- "How would a bank read Cedar Ridge Landscaping's books? Are they ready for an SBA loan?"
- "Give me the three growth moves worth the most for this client, with the dollars behind each."
- "I just got off the phone with them. Here are my notes; file them and draft a recap email."
- "Which of the free valuations I sent this month were finished?"

Client names above are examples.

## Tools for advisors

**Your book**
- `list_clients`: every client you can open, with the id the other tools need
- `whats_waiting`: what has come in across your clients, unread first
- `meeting_prep`: a brief for your next call with one client
- `client_notes`, `add_note`: your private notes and logged meetings
- `client_plan`, `journey_action`, `value_journey`, `lift_timeline`: the client's plan, progress and how the value has moved

**Valuation and diagnostics**
- `business_valuation`: what the business is worth today, with the range and its inputs
- `valuation_report`, `report_link`: the published report's words, and the link to share it
- `business_score`: one score out of 100 across money, market and location
- `lender_readiness`: six banking measures, a grade and an SBA 7(a) approval probability
- `unit_economics`, `cac`, `price_position`, `service_pricing`, `owner_addbacks`
- `risk_profile`, `market_structure`, `local_market_scan`, `location_quality`, `whitespace_opportunity`
- `latest_result`, `tool_analyst`: read a saved result without running it again, in plain words

**Growth**
- `growth_plan`: a ranked list of next moves, each with the dollars it is worth
- `marketing_strategist`, `referral_builder`, `expense_cut`, `ai_automation`

**The numbers**
- `numbers_on_file`, `numbers_history`, `set_numbers`, `pick_source`
- `upload_statement`: reads a profit and loss, balance sheet or bank statement PDF

**Prospects**
- `list_prospects`, `prospect`, `prospect_pitch`, `log_prospect_activity`
- `sent_valuations`, `referral_leads`

**Your firm**
- `firm_setup`, `firm_profile`, `firm_brand`, `firm_documents`, `firm_host`, `firm_email_domain`, `firm_white_label`, `cim_link`
- `firm_valuation_link`: your free valuation link, website button and email signature
- `friends_family_link`: your friends and family referral link
- `help_guide`: how any part of Exec Leverage works, and best practice
- `flag_issue`: leaves a note for the support team when two records disagree; changes nothing on file

The server also ships ready prompts: `my-week`, `client-brief`, `after-the-call`, `valuation-cover-email`, `prospect-outreach`, `cut-costs-client` and `set-up-my-firm`.

### For business owners

An owner invited by their advisor can connect the same URL. Their assistant then sees only that one business: the plan, the documents on file, the setup questions and the numbers, and it can draft answers for the owner to accept and send questions to their advisor.

## How it handles your data

- Every call runs as the person who signed in, and sees only the clients that person can open in the app.
- The firm setup tools show what would change first and wait for your confirmation.
- What a tool returns is shared with the assistant you connected, under that provider's own terms.
- Emails to clients and prospects come back as drafts for you to send from your own mail. The one invite the server can send, your friends and family link, goes only after you confirm.

Privacy policy: https://execleverage.com/privacy
Terms of service: https://execleverage.com/terms

## Support

- About the connection: https://execleverage.com/connect-ai
- Book a call: https://execleverage.com/book-a-call

## License

The contents of this repository (this README and the configuration snippets) are released under the MIT License. The Exec Leverage service itself is proprietary and governed by its terms of service.
