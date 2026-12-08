+++
date = '2026-12-08T00:00:00+08:00'
draft = false
title = 'Ranked Subdomain Wordlists, Built from RapidDNS Data'
description = 'Download frequency-ranked subdomain wordlists from RapidDNS data, with Top 100 to 1M lists in TXT and CSV.'
tags = ["RapidDNS", "Subdomains", "Wordlists", "Recon"]
images = ["/images/rapiddns-ranked-subdomain-wordlists.png"]
+++

I've published a set of **ranked subdomain wordlists built from [RapidDNS](https://rapiddns.io/) data**. There are five sizes, from 100 entries to one million, with a plain-text list for enumeration and a CSV file showing the counts behind each ranking.

**[Download the wordlists on GitHub](https://github.com/RapidDNS/ranked-subdomain-wordlists)**

![RapidDNS Ranked Subdomain Wordlists: built from RapidDNS data, Top 100 to 1M, TXT and CSV](/images/rapiddns-ranked-subdomain-wordlists.png)

The smaller lists give you a manageable starting point. The larger ones let you work further down the frequency ranking when you have the time and query budget. You can choose a size without having to download the whole repository.

## Pick a list

Each TXT file contains one complete subdomain prefix per line, ordered by how often it occurs in the source data. The matching CSV has three columns: `rank`, `sub`, and `count`.

| Entries | Wordlist | Counts |
| ---: | --- | --- |
| 100 | [TXT](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-100.txt) | [CSV](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-100.csv) |
| 1,000 | [TXT](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-1000.txt) | [CSV](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-1000.csv) |
| 10,000 | [TXT](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-10000.txt) | [CSV](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-10000.csv) |
| 100,000 | [TXT](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-100000.txt) | [CSV](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-100000.csv) |
| 1,000,000 | [TXT](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-1000000.txt) | [CSV](https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-1000000.csv) |

For a quick first pass, start with Top 1,000 or Top 10,000. Move to a larger list if you need more candidates. A longer list means more work; it does not guarantee more useful results for a particular target.

For example, to download Top 10,000:

```bash
curl -fL \
  https://raw.githubusercontent.com/RapidDNS/ranked-subdomain-wordlists/main/top-10000.txt \
  -o rapiddns-top-10000.txt
```

## What the ranking tells you

The first few rows of the published CSV look familiar:

```csv
rank,sub,count
1,www,152378071
2,mail,50197718
3,webmail,13568696
```

These are frequencies in the input data used for this release. They describe how often a complete prefix appeared, not how many organizations use it or how likely it is to resolve under your target domain.

The release preserves case, and repeated input rows count separately. Keep that in mind when comparing it with a list that normalizes names or counts only unique domains. The CSV is there so you can inspect the ranking yourself.

## Why some entries contain dots

The lists retain the complete prefix before the registered domain. For example:

```text
www.example.com      -> www
api.dev.example.com  -> api.dev
```

When using the list with `example.com`, the second entry becomes `api.dev.example.com`. It is not split into two separate entries, `api` and `dev`.

One entry that caught my attention during the review was `hostmaster.hostmaster`. I checked it against the RapidDNS index and found matching stored domain names. It came from the source data; the counting process had not invented it. That check does not establish whether every associated hostname still resolves, so it should be treated as a candidate like any other entry.

If you want a list containing only single-label prefixes, you can make one locally:

```bash
awk 'index($0, ".") == 0 && index($0, "*") == 0' \
  rapiddns-top-10000.txt > rapiddns-single-label.txt
```

This keeps the existing order and removes multi-label and wildcard entries. The filtered file will contain fewer than 10,000 lines. For workflows that support multi-label prefixes, keep the original list. Wildcard patterns need separate handling from ordinary hostname candidates.

## Use the lists alongside RapidDNS

The wordlists give you names to try. For records already indexed for a domain, start with a [RapidDNS search](https://rapiddns.io/). You can inspect DNS record values, discover additional subdomains, or follow an IP address to other associated domains.

The GitHub downloads do not require a RapidDNS membership. If you also need API or CLI access, larger CSV exports, IP history, or domain/IP monitoring, those features are covered by the [RapidDNS membership plans](https://rapiddns.io/pricing). The plans page has the current limits.

If you try the lists and find a formatting problem or have a suggestion for a useful variant, [open an issue on GitHub](https://github.com/RapidDNS/ranked-subdomain-wordlists/issues). I'd like to hear what works in your workflow and what would make the next release more useful.
