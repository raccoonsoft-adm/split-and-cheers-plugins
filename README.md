# Split & Cheers

Use Claude Code or Codex to find a trip, see who is in the group, check your balances and log an expense in [Split & Cheers](https://split.bazaro.me/). This is the publisher's marketplace maintained by ELIS SOFT DOO. It contains one plugin, one skill and a remote MCP connection. There are no install scripts, local servers or API keys to copy.

## Claude Code

Run in a terminal with Claude Code installed.

```sh
claude plugin marketplace add raccoonsoft-adm/split-and-cheers-plugins
claude plugin install split-and-cheers@split-and-cheers
```

## Codex

Run in a terminal with Codex installed.

```sh
codex plugin marketplace add raccoonsoft-adm/split-and-cheers-plugins
codex plugin add split-and-cheers@split-and-cheers
```

## Connect your groups

Open a new session. Choose the Split & Cheers connection in your client's MCP settings and sign in at **https://split.bazaro.me**. Check the return address before approving. Check the account shown. Choose individual groups or allow all current and future groups. Enable “Read balances” separately to ask about debts. You can change permissions in Profile → Connect your AI. Decline an unexpected request, especially a local connection you did not start.

For a client that supports remote HTTP MCP with OAuth, the server URL is `https://split.bazaro.me/mcp`. Use the client's own authorization flow. Never paste a sign-in code, token, approval link or secret into a terminal or chat.

Try these requests after connecting a group named Alps.

- “Which Split & Cheers groups did I connect?”
- “Who is in Alps?”
- “How much do I owe in Alps?”
- “Add a €42 lunch I paid for in Alps and split it equally among everyone.”

## Access and safety

The assistant can see the connected groups and their participant names. With balance access it also sees your outstanding amounts and suggested repayments by currency in those groups. Results cover only permitted groups. If you see demo data, disconnect and sign back in with your own account. It can propose an expense. Check the group, amount, payer and shares in Split & Cheers and approve the draft yourself. A pending draft is not a saved expense. If you explicitly enable quick entry for a supported connection, eligible expenses can be saved immediately. No tool moves money or reads receipt images.

Revoke the connection in your Split & Cheers profile to stop future access. Uninstalling the plugin alone may leave a grant active. Data already sent to your AI provider is subject to that provider's policies.

[Privacy](https://split.bazaro.me/privacy) · [Terms](https://split.bazaro.me/terms) · [Help and security reports](https://split.bazaro.me/support)
