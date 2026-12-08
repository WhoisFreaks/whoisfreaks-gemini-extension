# WhoisFreaks tools

The `whoisfreaks` MCP server gives you 28 read-only tools for domain, DNS, IP and SSL intelligence. Every call except `apiKeyUsage`, `databaseFileStatus` and `snapshotStatus` uses credits from the user's WhoisFreaks API key, so pick the cheapest tool that answers the question and fetch only the pages you need.

## Pick the right tool

- Who owns a domain now, its registrar or expiry: `liveWhoisLookup`. Past owners and transfers: `whoisHistory`.
- Every domain of a person, email, company or keyword: `reverseWhoisLookup`. Use `mode=mini` when only the list of domains is needed.
- Who an IP block belongs to, its abuse contact: `ipWhoisLookup`. The network behind an AS number: `asnWhoisLookup`.
- Current DNS records: `dnsLookup`; pass `type` (for example `mx,txt`) to keep the result small. Past records: `dnsHistory`. Domains that point to an IP, mail server or name server: `reverseDnsLookup`.
- Where an IP is and its ISP: `ipGeolocation`. VPN, proxy, Tor, bot or attacker signals: `ipSecurity`.
- Can a name be registered: `domainAvailability`; across many names or extensions: `bulkDomainAvailability`.
- Known subdomains of a domain: `subdomainLookup`. Look-alike domains of a brand: `domainDiscovery`. Look-alike subdomains on other domains: `subdomainTyposquatting`.
- Is a domain risky: `domainReputation`. Its certificate: `sslLookup`.
- Emails and phone numbers a website publishes: `contactDetails`. Is a signup likely fake: `signupFraudCheck`.
- A day's newly registered or dropped domains: `newlyRegisteredDomains`, `droppedDomains` (these need a data subscription; check dates with `databaseFileStatus`).
- For two or more domains or IPs, use the `bulk...` tool instead of repeated single calls (up to 100 items per call).

Pass bare domains (`example.com`), not URLs.

## What tools cost

| Credits | Tools |
|---------|-------|
| 0 | `apiKeyUsage`, `databaseFileStatus`, `snapshotStatus` |
| 1 | `liveWhoisLookup`, `ipWhoisLookup`, `asnWhoisLookup`, `ipGeolocation`; `sslLookup` and `domainAvailability` (more with a chain or suggestions) |
| 1 per item | `bulkWhoisLookup`, `bulkDnsLookup`, `bulkIpGeolocation`, `bulkIpSecurity` |
| 1 or more | `dnsLookup` (more when following CNAME chains) |
| 2 | `whoisHistory`, `contactDetails` (free when nothing is found) |
| 2 per page | `dnsHistory`, `subdomainLookup` |
| 5 | `domainReputation`, `signupFraudCheck` |
| 5 per page | `reverseWhoisLookup`, `reverseDnsLookup`, `domainDiscovery`, `subdomainTyposquatting` |

`ipSecurity` also uses credits per lookup, and `bulkDomainAvailability` per domain checked. The [credit usage page](https://whoisfreaks.com/documentation/credit-usage) has the exact current prices.

Before a large job, such as a bulk list or many result pages, run `apiKeyUsage` and tell the user what it will cost. Ask before fetching more than a few pages.

## When a call fails

- "No WhoisFreaks API key was sent": tell the user to run `gemini extensions config whoisfreaks` and restart Gemini CLI.
- Key refused, or plan or credits used up: run `apiKeyUsage` and show the user what is left.
- "No data found" or "not supported": the domain, IP or extension has no data; check the input before retrying.
