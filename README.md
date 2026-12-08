# WhoisFreaks for Gemini CLI

The official WhoisFreaks extension gives Gemini CLI 28 tools. They cover:

- live, historical and reverse WHOIS
- IP and ASN WHOIS
- DNS lookups and history
- subdomains and SSL certificates
- IP geolocation and reputation
- domain availability and reputation, and typosquatting
- website contact details and signup fraud checks
- newly registered and dropped domains

The extension connects to the hosted [WhoisFreaks MCP server](https://github.com/WhoisFreaks/whoisfreaks-mcp-server) at `https://mcp.whoisfreaks.com/mcp`. There is nothing to run locally. Its `GEMINI.md` tells Gemini which tool fits which question and what each one costs.

Install the extension:

```bash
gemini extensions install https://github.com/WhoisFreaks/whoisfreaks-gemini-extension
```

During installation, Gemini prompts for your WhoisFreaks API key as a sensitive setting, and Gemini CLI stores it in your system keychain. You can [get a key for free](https://billing.whoisfreaks.com/signup).

To install without a key, add `--skip-settings` to the install command. To set or change the key later:

```bash
gemini extensions config whoisfreaks
```

The key is sent to the server in the `Authorization` header. Without a key, the server still connects and lists its tools, but every tool call returns an error that explains how to add one.

Tools cost the same credits as calling the [WhoisFreaks API](https://whoisfreaks.com/documentation) directly; the [credit usage page](https://whoisfreaks.com/documentation/credit-usage) lists them. `apiKeyUsage`, `databaseFileStatus` and `snapshotStatus` cost nothing.

Install the server through one method only, to avoid duplicate tool entries.

## Try it

After installing, restart Gemini CLI and ask, for example:

- `Who owns whoisfreaks.com, and when does it expire?`
- `Show the WHOIS history of example.com.`
- `Which domains point to the IP 8.8.8.8?`
- `Find registered lookalike domains of my brand acme.`
- `What emails and phone numbers does cloudflare.com publish?`
- `How many credits have I used on my WhoisFreaks key?`

## Data and privacy

Tool calls send their inputs to WhoisFreaks, and API usage is billed to the key you send. Gemini CLI manages its own configuration and logs.

See the [privacy policy](https://whoisfreaks.com/privacy-policy), the [tool reference](https://github.com/WhoisFreaks/whoisfreaks-mcp-server#tools-reference) and the [setup guide](https://whoisfreaks.com/integrations/third-party/mcp-server). Contact [support@whoisfreaks.com](mailto:support@whoisfreaks.com) for help. License: [MIT](LICENSE).
