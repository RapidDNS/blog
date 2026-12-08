+++
date = '2026-08-17T08:45:00+08:00'
lastmod = '2026-12-08T00:00:00+08:00'
draft = false
title = 'RapidDNS Pro: A Practical Guide to Advanced Search'
description = 'Use RapidDNS advanced search to filter DNS records by domain, hostname, record type and value, with practical query examples.'
tags = ["RapidDNS", "Bug Bounty", "Recon", "Search"]
images = ["/images/rapiddns-advanced-search-form.jpg"]
+++

When a domain has thousands of records, scrolling through the results gets old quickly. Often you already know what you want: CNAME records, names starting with `dev`, or just the IPv4 and IPv6 addresses.

[RapidDNS advanced search](https://rapiddns.io/advanced) lets you put those conditions in a query. It is available on **Pro, Pro Plus and Max** plans. Here are the fields and examples I would start with.

![RapidDNS Advanced Search interface with a field-based query and syntax examples](/images/rapiddns-advanced-search-form.jpg)

## The fields you need

Queries use Lucene-style `field:value` syntax. These fields cover most everyday searches:

| Field | What it searches | Example |
| --- | --- | --- |
| `domain` | The registered domain label without its suffix | `domain:example` |
| `tld` | The domain suffix, including multi-part suffixes | `tld:com` or `tld:co.uk` |
| `subdomain` | The hostname as analyzed text | Use for text searches; use `.keyword` for full-name matching |
| `subdomain.keyword` | The complete hostname for exact or wildcard matching | `subdomain.keyword:"api.example.com"` |
| `type` | The DNS record type | `type:CNAME` |
| `value` | The stored record value, such as an IP address or target hostname | `value:192.0.2.10` |
| `is_root` | Whether the hostname is the registered root domain | `is_root:true` |

Combine `domain` and `tld` when you want one particular registered domain. For example, `domain:example AND tld:com` covers `example.com` and its subdomains. Using `domain:example` alone can also match other suffixes.

The examples below use `example.com` as a placeholder; replace it with the domain you are researching.

Use uppercase `AND`, `OR` and `NOT`, and parentheses to group conditions. The [search syntax reference](https://rapiddns.io/help/advanced_search) covers the full set of supported fields and rules.

## Three useful queries

### 1. Inspect CNAME records

```text
domain:example AND tld:com AND type:CNAME
```

This narrows the results to CNAME records for `example.com` and its subdomains. It is a useful way to review aliases and dependencies on third-party services.

A CNAME result alone does not establish a subdomain takeover vulnerability. You still need to check the destination and the service's ownership requirements. Treat the search results as leads for investigation.

### 2. Find hostnames starting with dev, test or uat

```text
domain:example AND tld:com AND (subdomain.keyword:dev* OR subdomain.keyword:test* OR subdomain.keyword:uat*)
```

The `*` matches the rest of the hostname. This query finds names that **begin with** one of those strings, such as `dev.example.com` or `test-api.example.com`. It will not match `api.dev.example.com`, because that full hostname begins with `api`.

Use `subdomain.keyword` here so the wildcard applies to the complete hostname. A development-looking name is worth checking, but the name itself tells you nothing about whether a service is exposed or vulnerable.

### 3. Keep only address records

```text
domain:example AND tld:com AND (type:A OR type:AAAA)
```

This returns IPv4 and IPv6 address records. Explicitly selecting A and AAAA avoids including other record types such as NS or MX.

For a concrete example, I ran the same filter against RapidDNS's own domain:

```text
domain:rapiddns AND tld:io AND (type:A OR type:AAAA)
```

![RapidDNS Advanced Search results for rapiddns.io, filtered to A and AAAA records, with 21 total results](/images/rapiddns-advanced-search-results.jpg)

*The query returned 21 indexed records when this screenshot was taken. The first four are shown here, alongside the full query and record types.*

You can also exclude a specific value or type with `NOT`. Keep the domain conditions in the query so an exclusion does not accidentally broaden your search to the whole dataset.

## Search limits and exports

Result browsing and CSV exports have different limits. Anonymous visitors can view up to 100 records, registered free users up to 1,000, and paid users up to 10,000 through ordinary result pagination. Advanced search itself requires a paid plan.

When you need more than the browsing window, use CSV export. Current per-export limits are **100,000 records on Pro**, **300,000 on Pro Plus**, and **1,000,000 on Max**. Check the [membership plans](https://rapiddns.io/pricing) for current allowances and request-rate limits.

The returned records are indexed observations. A stored IP address or CNAME target is not a fresh DNS lookup, and the recorded date should not be read as the exact time DNS changed.

## Put the same queries into your workflow

For automation, paid memberships also include API and [rapiddns-cli](https://github.com/RapidDNS/rapiddns-cli) access. Start with a query in the web interface, check that it matches what you intended, then use the [API documentation](https://rapiddns.io/help/api) to move it into a script or export workflow.

If you are generating candidate hostnames as well as searching indexed records, the [RapidDNS ranked subdomain wordlists](https://github.com/RapidDNS/ranked-subdomain-wordlists) are available in TXT and CSV, from Top 100 to one million entries.

[Open RapidDNS](https://rapiddns.io/) and try a query against a domain you know. If the results behave differently from what you expected, [send feedback](https://rapiddns.io/feedback) with the query so I can take a look.
