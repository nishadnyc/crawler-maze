# Crawler trap traffic report

_Built from 7045 log files. Window: 2026-11-22 03:45 to 2026-12-07 15:20 UTC (371.6 h)._

| Metric | Value |
| --- | ---: |
| Logged hits | 5,638,183 |
| Bot-labelled hits | 1,504,014 (26.7%) |
| Distinct IPs | 24,082 |
| /16 ranges | 2,159 |
| Hostnames seen | 3,821 |
| Ban entries | 3,104 |
| Requests logged during bans | 2,414,883 |

## Traffic mix

| Source | Hits | Share |  |
| --- | ---: | ---: | --- |
| non-bot user agents | 4,134,169 | 73.3% | `████████████████████` |
| ClaudeBot | 506,359 | 9.0% | `██` |
| OAI-SearchBot | 447,027 | 7.9% | `██` |
| GPTBot | 238,406 | 4.2% | `█` |
| Applebot | 228,780 | 4.1% | `█` |
| Meta-ExternalAgent | 82,906 | 1.5% | `█` |
| Googlebot | 372 | 0.0% | `█` |
| l9scan | 128 | 0.0% | `█` |
| ChatGPT-User | 26 | 0.0% | `█` |
| Claude-User | 9 | 0.0% | `█` |
| Twitterbot | 1 | 0.0% | `█` |

## Daily totals (17 of 17 days)

Day = the date in the log filename (server-local day), newest first.

| Day | Hits | ClaudeBot | OAI-SearchBot | GPTBot | other bots | non-bot | IPs | During bans |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-12-07 | 72,493 | 7,042 | 14,021 | 6,273 | 24,342 | 20,815 | 3,080 | 53,683 |
| 2026-12-06 | 165,527 | 20,247 | 31,805 | 14,398 | 52,034 | 47,043 | 3,446 | 144,581 |
| 2026-12-05 | 172,051 | 21,256 | 23,995 | 19,756 | 57,125 | 49,919 | 6,605 | 116,744 |
| 2026-12-04 | 607,891 | 12,723 | 27,114 | 16,685 | 49,348 | 502,021 | 10,868 | 203,573 |
| 2026-12-03 | 1,092,343 | 43,615 | 26,431 | 20,052 | 67,826 | 934,419 | 11,143 | 206,096 |
| 2026-12-02 | 1,096,902 | 41,132 | 26,780 | 19,239 | 40,572 | 969,179 | 11,154 | 217,475 |
| 2026-12-01 | 1,014,294 | 43,371 | 27,022 | 18,844 | 17,138 | 907,919 | 10,005 | 213,298 |
| 2026-11-30 | 751,454 | 43,735 | 26,633 | 18,642 | 1,538 | 660,906 | 8,722 | 214,291 |
| 2026-11-29 | 91,764 | 41,086 | 26,915 | 19,072 | 1,980 | 2,711 | 1,214 | 75,283 |
| 2026-11-28 | 91,105 | 43,675 | 25,630 | 20,004 | 37 | 1,759 | 971 | 71,386 |
| 2026-11-27 | 94,343 | 45,224 | 26,301 | 19,175 | 67 | 3,576 | 1,299 | 85,974 |
| 2026-11-26 | 82,976 | 34,903 | 30,588 | 14,333 | 56 | 3,096 | 1,222 | 125,324 |
| 2026-11-25 | 61,567 | 12,872 | 32,341 | 12,625 | 0 | 3,729 | 1,285 | 225,619 |
| 2026-11-24 | 60,065 | 14,924 | 27,437 | 13,275 | 13 | 4,416 | 983 | 160,593 |
| 2026-11-23 | 95,676 | 38,957 | 45,266 | 3,712 | 136 | 7,605 | 974 | 186,027 |
| 2026-11-22 | 86,226 | 41,191 | 28,355 | 2,282 | 10 | 14,388 | 1,189 | 106,354 |
| 2026-11-21 | 1,506 | 406 | 393 | 39 | 0 | 668 | 322 | 8,582 |

## Requests received (served plus logged during bans)

`Served` is the maze's normal hit counter. `During bans` counts requests that arrived while the source was banned and were tarpitted. Together they show how hard each source really pushes.

| Source | Served | During bans | Received | Share | % of requests banned |  |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| non-bot | 4,134,169 | 713,170 | 4,847,339 | 60.2% | 14.7% | `████████████████████` |
| GPTBot | 238,406 | 1,057,185 | 1,295,591 | 16.1% | 81.6% | `█████` |
| OAI-SearchBot | 447,027 | 320,820 | 767,847 | 9.5% | 41.8% | `███` |
| ClaudeBot | 506,359 | 132,337 | 638,696 | 7.9% | 20.7% | `███` |
| Applebot | 228,780 | 191,003 | 419,783 | 5.2% | 45.5% | `██` |
| Meta-ExternalAgent | 82,906 | 368 | 83,274 | 1.0% | 0.4% | `█` |
| Googlebot | 372 | 0 | 372 | 0.0% | 0.0% | `█` |
| l9scan | 128 | 0 | 128 | 0.0% | 0.0% | `█` |
| ChatGPT-User | 26 | 0 | 26 | 0.0% | 0.0% | `█` |
| Claude-User | 9 | 0 | 9 | 0.0% | 0.0% | `█` |
| Twitterbot | 1 | 0 | 1 | 0.0% | 0.0% | `█` |

## Crawler behaviour

**Pace and IP use.** Single-use IPs were seen for under a minute. Requests per minute are averaged over each bot's own active window.

| Bot | Served req/min | Incl. banned req/min | IPs | Single-use IPs | Median IP lifetime (h) | Longest (h) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ClaudeBot | 22.7 | 28.6 | 31 | 3 | 52.9 | 285.9 |
| OAI-SearchBot | 20.1 | 34.5 | 284 | 6 | 370.3 | 371.3 |
| GPTBot | 10.7 | 58.1 | 675 | 119 | 168.4 | 371.5 |
| Applebot | 11.3 | 20.7 | 4,139 | 176 | 96.8 | 251.0 |
| Meta-ExternalAgent | 11.9 | 12.0 | 76 | 0 | 104.8 | 115.9 |
| Googlebot | 0.0 | 0.0 | 11 | 8 | 0.0 | 91.1 |
| l9scan | 2.5 | 2.5 | 4 | 4 | 0.0 | 0.0 |
| ChatGPT-User | 0.0 | 0.0 | 3 | 3 | 0.0 | 0.0 |

**IP churn per day.** Active IPs, with brand-new IPs in brackets. A bot that keeps finding new IPs has a pool larger than what has been seen.

| Day | ClaudeBot | OAI-SearchBot | GPTBot | Applebot | Meta-ExternalAgent | Googlebot | l9scan | ChatGPT-User |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-12-01 | 6 (+4) | 257 (+1) | 333 (+35) | 1492 (+1385) | - | - | - | - |
| 2026-12-02 | 6 (+3) | 257 (+19) | 326 (+14) | 2408 (+1433) | 39 (+39) | - | - | - |
| 2026-12-03 | 4 (+1) | 257 (+0) | 306 (+15) | 2149 (+538) | 75 (+36) | 3 (+2) | - | - |
| 2026-12-04 | 6 (+3) | 212 (+1) | 273 (+1) | 1595 (+203) | 70 (+0) | 4 (+1) | - | - |
| 2026-12-05 | 6 (+1) | 206 (+0) | 273 (+1) | 2131 (+155) | 74 (+0) | - | - | - |
| 2026-12-06 | 8 (+0) | 257 (+1) | 237 (+1) | 2038 (+69) | 72 (+0) | - | - | - |
| 2026-12-07 | 4 (+0) | 257 (+0) | 280 (+5) | 1688 (+39) | 15 (+1) | - | - | - |

**Bans.** A median gap equal to the ban length means the source is re-banned the moment each ban expires.

| Bot | Bans | By kind | Median gap between bans (s) | Busiest hour (UTC) | Ban length |
| --- | ---: | --- | ---: | ---: | --- |
| non-bot | 1,117 | ip 1055, subnet 31, group 29, agent 2 | 324 | 04:00 | 10 min |
| OAI-SearchBot | 904 | ip 897, subnet 3, agent 2, group 2 | 3437 | 04:00 | 10 min |
| GPTBot | 654 | ip 625, group 14, subnet 14, agent 1 | 1053 | 04:00 | 10 min |
| Applebot | 280 | ip 266, group 7, subnet 7 | 601 | 04:00 | 10 min |
| Reflectionbot | 76 | ip 70, group 3, subnet 3 | 1952 | 04:00 | 10 min |
| ClaudeBot | 73 | ip 48, subnet 12, group 11, agent 2 | 7726 | 04:00 | 10 min |

**Section focus.** Evenness runs from 0 (one section only) to 1 (perfectly even). robots.txt, sitemap.xml and favicon.ico are excluded.

| Bot | Content requests | Sections | Top-4 share | Evenness | Top sections |
| --- | ---: | ---: | ---: | ---: | --- |
| ClaudeBot | 392,354 | 39 | 82.8% | 0.38 | learn 289,081, tutorials 14,365, developers 11,940, docs 9,508 |
| GPTBot | 177,118 | 37 | 91.8% | 0.18 | learn 160,394, blog 913, about 848, docs 494 |
| Applebot | 189,879 | 38 | 97.7% | 0.06 | learn 184,674, knowledge-base 280, help-centre 249, tutorials 239 |
| Meta-ExternalAgent | 82,827 | 39 | 91.1% | 0.19 | learn 74,401, about 498, tutorials 264, resources 255 |
| Googlebot | 282 | 11 | 95.4% | 0.22 | learn 255, secrets.json 7, config.yaml 4, config.yml 3 |
| l9scan | 112 | 25 | 25.0% | 0.98 | api 12, graphql 8, console 4, server 4 |

**Topic focus.** Counts come from /learn/<group>/<topic> page requests; evenness runs from 0 (one topic only) to 1 (perfectly even). Older logs have no topic data, so this grows as new logs arrive. 12 of these counts come from the one-time backfill of old logs' last paths (marked topics_backfilled in the logs).

| Bot | Topic requests | Topics | Top-4 share | Evenness | Top topics |
| --- | ---: | ---: | ---: | ---: | --- |
| ClaudeBot | 289,085 | 46 | 64.5% | 0.63 | python-programming 85,477, javascript 43,354, debugging-code 42,736, no-code-low-code 14,923 |
| GPTBot | 160,403 | 100 | 10.4% | 0.99 | data-privacy 8,402, mobile-app-development 4,102, cooking-and-recipes 2,102, relationships-and-communication 2,089 |
| Applebot | 184,674 | 100 | 5.6% | 0.99 | sleep-improvement 2,635, physics-chemistry-biology 2,601, science-explained 2,573, cryptocurrency-and-blockchain 2,478 |
| Meta-ExternalAgent | 74,401 | 100 | 4.4% | 1.00 | business-intelligence 834, cybersecurity 826, python-programming 824, ai-coding-tools 813 |
| Googlebot | 255 | 89 | 11.0% | 0.97 | no-code-low-code 8, ai-agents 7, philosophy 7, web-development 6 |

## Crawl funnel

Requests at each step of the discovery path; the percentage is the share of the previous step that reached this one. Homepage hits are served requests with no section recorded (overwhelmingly the root path). The steps are request volumes, not sessions: a bot can fetch the sitemap without asking for robots.txt, or walk section pages without visiting the homepage, so a later step can exceed the one before it. Clicked and direct are shares of all served hits. The steps are section-based counts: the /learn/ step is the learn section count, counted separately from the topic-request counter behind Topic focus, so the two figures need not match.

| Bot | robots.txt | sitemap.xml | Homepage | Section pages | /learn/ pages | Clicked | Direct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ClaudeBot | 65,877 | 45,843 (69.6%) | 2,285 (5.0%) | 103,273 (4519.6%) | 289,081 (279.9%) | 0 (0.0%) | 506,359 (100.0%) |
| OAI-SearchBot | 447,027 | 0 (0.0%) | 0 (0%) | 0 (0%) | 0 (0%) | 1 (0.0%) | 447,026 (100.0%) |
| GPTBot | 1 | 60,846 (6084600.0%) | 308 (0.5%) | 16,724 (5429.9%) | 160,394 (959.1%) | 149,909 (62.9%) | 88,497 (37.1%) |
| Applebot | 35,556 | 54 (0.2%) | 3,291 (6094.4%) | 5,205 (158.2%) | 184,674 (3548.0%) | 0 (0.0%) | 228,780 (100.0%) |
| Meta-ExternalAgent | 0 | 11 (0%) | 68 (618.2%) | 8,426 (12391.2%) | 74,401 (883.0%) | 0 (0.0%) | 82,906 (100.0%) |
| Googlebot | 67 | 0 (0.0%) | 18 (0%) | 27 (150.0%) | 255 (944.4%) | 20 (5.4%) | 352 (94.6%) |
| l9scan | 0 | 0 (0%) | 16 (0%) | 112 (700.0%) | 0 (0.0%) | 0 (0.0%) | 128 (100.0%) |
| ChatGPT-User | 0 | 0 (0%) | 9 (0%) | 17 (188.9%) | 0 (0.0%) | 12 (46.2%) | 14 (53.8%) |

**Topic groups.** Requests by topic group, across all visitors.

| Group | Requests | Share | Top bots |
| --- | ---: | ---: | --- |
| programming-and-software | 415,860 | 22.1% | ClaudeBot 245,014, non-bot 125,826 |
| data-and-analytics | 199,630 | 10.6% | non-bot 124,671, ClaudeBot 30,228 |
| cloud-security-and-it | 173,332 | 9.2% | non-bot 119,674, Applebot 19,644 |
| school-science-and-knowledge | 166,175 | 8.9% | non-bot 121,495, Applebot 21,609 |
| ai-and-machine-learning | 164,635 | 8.8% | non-bot 121,962, Applebot 19,137 |
| life-home-and-hobbies | 155,720 | 8.3% | non-bot 115,777, GPTBot 17,832 |
| health-fitness-and-wellness | 154,330 | 8.2% | non-bot 111,162, Applebot 20,485 |
| career-and-professional-skills | 151,780 | 8.1% | non-bot 110,125, Applebot 18,190 |
| business-marketing-and-finance | 148,312 | 7.9% | non-bot 106,608, Applebot 19,803 |
| creative-design-and-media | 147,833 | 7.9% | non-bot 111,489, GPTBot 14,724 |

**robots.txt violations.** Requests that ignored a Disallow: crawling while banned (a banned visitor's robots.txt says Disallow: / for the ban duration), or fetching /admin/, /cart/ or /api/, which the public robots.txt disallows. The /robots.txt fetch itself never counts. Older logs have no violation data, so this grows as new logs arrive.

| Bot | Violations | Share | Banned requests |
| --- | ---: | ---: | ---: |
| GPTBot | 770,043 | 48.0% | 1,057,185 |
| Applebot | 130,537 | 8.1% | 191,003 |
| ClaudeBot | 103,585 | 6.5% | 132,337 |
| non-bot | 97,722 | 6.1% | 97,408 |
| non-bot | 35,681 | 2.2% | 35,681 |
| non-bot | 29,869 | 1.9% | 39,489 |
| non-bot | 29,717 | 1.9% | 39,394 |
| non-bot | 29,442 | 1.8% | 39,067 |
| non-bot | 29,379 | 1.8% | 38,991 |
| non-bot | 29,343 | 1.8% | 38,969 |
| non-bot | 29,309 | 1.8% | 38,890 |
| non-bot | 29,204 | 1.8% | 38,791 |
| non-bot | 29,116 | 1.8% | 38,557 |
| non-bot | 28,964 | 1.8% | 38,252 |
| non-bot | 28,802 | 1.8% | 38,218 |
| non-bot | 7,538 | 0.5% | 7,538 |
| non-bot | 7,463 | 0.5% | 7,463 |
| non-bot | 7,447 | 0.5% | 7,447 |
| non-bot | 7,447 | 0.5% | 7,447 |
| non-bot | 7,417 | 0.5% | 7,417 |
| non-bot | 7,413 | 0.5% | 7,413 |
| non-bot | 7,409 | 0.5% | 7,409 |
| non-bot | 7,400 | 0.5% | 7,400 |
| non-bot | 7,362 | 0.5% | 7,362 |
| non-bot | 7,351 | 0.5% | 7,351 |
| non-bot | 7,345 | 0.5% | 7,345 |
| non-bot | 7,342 | 0.5% | 7,342 |
| non-bot | 7,335 | 0.5% | 7,335 |
| non-bot | 7,334 | 0.5% | 7,334 |
| non-bot | 7,327 | 0.5% | 7,327 |
| non-bot | 7,320 | 0.5% | 7,320 |
| non-bot | 7,279 | 0.5% | 7,279 |
| non-bot | 7,268 | 0.5% | 7,268 |
| non-bot | 7,267 | 0.5% | 7,267 |
| non-bot | 7,265 | 0.5% | 7,265 |
| non-bot | 7,249 | 0.5% | 7,249 |
| non-bot | 7,248 | 0.5% | 7,248 |
| non-bot | 7,238 | 0.5% | 7,238 |
| non-bot | 4,878 | 0.3% | 0 |
| Meta-ExternalAgent | 590 | 0.0% | 368 |
| non-bot | 188 | 0.0% | 136 |
| non-bot | 106 | 0.0% | 78 |
| non-bot | 96 | 0.0% | 2,392 |
| non-bot | 45 | 0.0% | 0 |
| non-bot | 37 | 0.0% | 0 |
| non-bot | 23 | 0.0% | 0 |
| non-bot | 15 | 0.0% | 0 |
| non-bot | 14 | 0.0% | 0 |
| non-bot | 14 | 0.0% | 10 |
| non-bot | 13 | 0.0% | 7 |
| non-bot | 11 | 0.0% | 6 |
| non-bot | 10 | 0.0% | 0 |
| non-bot | 10 | 0.0% | 0 |
| non-bot | 9 | 0.0% | 0 |
| non-bot | 7 | 0.0% | 0 |
| non-bot | 3 | 0.0% | 0 |
| non-bot | 3 | 0.0% | 0 |
| non-bot | 3 | 0.0% | 0 |
| non-bot | 3 | 0.0% | 0 |
| non-bot | 2 | 0.0% | 0 |
| non-bot | 2 | 0.0% | 68 |
| non-bot | 2 | 0.0% | 0 |
| non-bot | 2 | 0.0% | 2 |
| non-bot | 2 | 0.0% | 1 |
| non-bot | 2 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 68 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 1 |
| non-bot | 1 | 0.0% | 1 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 0 |
| non-bot | 1 | 0.0% | 1 |

## Hits by domain

Per-host counting covers 1,472,321 of 5,638,183 served hits (26.1%). Older logs have no hostname data, so this grows as new logs arrive.

**By base domain** (last two labels, so a few multi-part suffixes may group oddly)

| Domain | Hostnames | Served | During bans | Top bots (served) |
| --- | ---: | ---: | ---: | --- |
| `nishad.top` | 105311 | 1,255,423 | 434,283 | non-bot 942,278, ClaudeBot 130,931, OAI-SearchBot 78,575 |
| `chickenkiller.com` | 2 | 112,856 | 35,591 | ClaudeBot 41,877, Meta-ExternalAgent 32,513, non-bot 24,026 |
| `twilightparadox.com` | 1 | 80,622 | 39,397 | ClaudeBot 51,422, non-bot 17,009, Applebot 6,878 |
| `mooo.com` | 1 | 23,039 | 8,679 | ClaudeBot 9,541, Applebot 7,935, GPTBot 3,051 |
| `crabdance.com` | 1 | 369 | 193 | Applebot 314, non-bot 55 |
| `0.1` | 1 | 10 | 0 | non-bot 10 |
| `my.to` | 1 | 2 | 0 | non-bot 2 |

**Busiest hostnames**

| Hostname | Served | During bans | Top bots (served) |
| --- | ---: | ---: | --- |
| `news.nishad.top` | 188,191 | 301,640 | ClaudeBot 80,554, OAI-SearchBot 77,751, non-bot 23,369 |
| `cleo.chickenkiller.com` | 112,815 | 35,591 | ClaudeBot 41,877, Meta-ExternalAgent 32,513, non-bot 23,989 |
| `recorded.twilightparadox.com` | 80,622 | 39,397 | ClaudeBot 51,422, non-bot 17,009, Applebot 6,878 |
| `account.nishad.top` | 109,542 | 191 | non-bot 109,408, ClaudeBot 109, Meta-ExternalAgent 20 |
| `www.nishad.top` | 45,934 | 14,012 | Applebot 45,657, non-bot 277 |
| `account-online.nishad.top` | 50,625 | 3 | non-bot 50,624, GPTBot 1 |
| `account-hub.nishad.top` | 40,777 | 68 | non-bot 40,775, GPTBot 2 |
| `account-central.nishad.top` | 34,489 | 87 | non-bot 34,474, GPTBot 15 |
| `account-lab.nishad.top` | 31,843 | 0 | non-bot 31,784, Meta-ExternalAgent 47, GPTBot 12 |
| `kamka.mooo.com` | 23,039 | 8,679 | ClaudeBot 9,541, Applebot 7,935, GPTBot 3,051 |
| `account-zone.nishad.top` | 31,640 | 1 | non-bot 31,626, ClaudeBot 13, Meta-ExternalAgent 1 |
| `account-works.nishad.top` | 30,212 | 117 | non-bot 30,208, GPTBot 4 |
| `account-direct.nishad.top` | 30,012 | 0 | non-bot 29,979, Meta-ExternalAgent 33 |
| `account-port.nishad.top` | 29,993 | 1 | non-bot 29,982, Meta-ExternalAgent 6, ClaudeBot 4 |
| `account-base.nishad.top` | 29,211 | 23 | non-bot 29,181, ClaudeBot 20, GPTBot 10 |

## Named crawlers

### ClaudeBot

- **Owner:** Amazon.com, Inc. (AS16509), Google LLC (AS396982)
- **Hits:** 506,359 (9.0%) from 31 IP(s) in 7 /16 range(s)
- **/24 ranges (IPs):** `216.73.216.0/24` (11), `216.73.217.0/24` (10), `136.79.143.0/24` (1), `136.83.20.0/24` (1), `34.152.124.0/24` (1), `34.153.21.0/24` (1), `34.162.111.0/24` (1), `34.162.153.0/24` (1), +4 more
- **Vendor range check:** all 31 IPs are inside the vendor's published ranges
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 65,877 (13.0%); sitemap.xml: 45,843
- **Requests per IP:** 16,334.2 average
- **Bans:** 410; 132,337 further requests logged while banned
- **robots.txt violations:** 103,585 requests that ignored a Disallow (crawling while banned under Disallow: /, or fetching /admin/, /cart/ or /api/)
- **Top sections:** learn 289,081, robots.txt 65,877, sitemap.xml 45,843, tutorials 14,365, developers 11,940, docs 9,508
- **Top topics:** python-programming 85,477, javascript 43,354, debugging-code 42,736, no-code-low-code 14,923, programming-languages 12,645, sql-and-databases 10,866
- **User agent:** `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +claudebot@anthropic.com)`

### OAI-SearchBot

- **Owner:** Microsoft Corporation (AS8075)
- **Hits:** 447,027 (7.9%) from 284 IP(s) in 2 /16 range(s)
- **/24 ranges (IPs):** `74.7.241.0/24` (56), `74.7.175.0/24` (55), `74.7.230.0/24` (55), `74.7.228.0/24` (54), `74.7.244.0/24` (54), `51.8.102.0/24` (10)
- **Vendor range check:** all 284 IPs are inside the vendor's published ranges
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 447,027 (100.0%); sitemap.xml: 0
- **Requests per IP:** 1,574.0 average
- **Bans:** 1,592; 320,820 further requests logged while banned
- **Top sections:** robots.txt 447,027
- **User agent:** `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36; c`

### GPTBot

- **Owner:** Cloudflare, Inc. (AS13335), Fastly, Inc. (AS394192), Microsoft Corporation (AS8075)
- **Hits:** 238,406 (4.2%) from 675 IP(s) in 5 /16 range(s)
- **/24 ranges (IPs):** `132.196.86.0/24` (206), `74.7.227.0/24` (114), `172.182.202.0/24` (99), `172.182.207.0/24` (96), `74.7.241.0/24` (53), `74.7.242.0/24` (52), `74.7.243.0/24` (51), `87.81.224.0/24` (2), +2 more
- **Vendor range check:** 671/675 IPs inside published ranges; **not listed:** `104.29.196.211`, `87.81.224.107`, `87.81.224.64`, `87.81.235.108`
- **Link-follow vs direct:** 62.9% followed maze links, 37.1% direct fetches
- **robots.txt requests:** 1 (0.0%); sitemap.xml: 60,846
- **Requests per IP:** 353.2 average
- **Bans:** 773; 1,057,185 further requests logged while banned
- **robots.txt violations:** 770,043 requests that ignored a Disallow (crawling while banned under Disallow: /, or fetching /admin/, /cart/ or /api/)
- **Top sections:** learn 160,394, sitemap.xml 60,846, blog 913, about 848, docs 494, comparison 491
- **Top topics:** data-privacy 8,402, mobile-app-development 4,102, cooking-and-recipes 2,102, relationships-and-communication 2,089, baking-and-cuisines 2,080, learning-how-to-learn 2,003
- **User agent:** `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.2; +https://openai.com/gptbot)`

### Applebot

- **Owner:** Apple Inc. (AS714)
- **Hits:** 228,780 (4.1%) from 4,139 IP(s) in 1 /16 range(s)
- **/24 ranges (IPs):** `17.166.23.0/24` (251), `17.166.150.0/24` (246), `17.166.25.0/24` (246), `17.166.155.0/24` (245), `17.166.236.0/24` (245), `17.166.152.0/24` (244), `17.166.232.0/24` (243), `17.166.235.0/24` (242), +10 more
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 35,556 (15.5%); sitemap.xml: 54
- **Requests per IP:** 55.3 average
- **Bans:** 270; 191,003 further requests logged while banned
- **robots.txt violations:** 130,537 requests that ignored a Disallow (crawling while banned under Disallow: /, or fetching /admin/, /cart/ or /api/)
- **Top sections:** learn 184,674, robots.txt 35,556, knowledge-base 280, help-centre 249, tutorials 239, blog 223
- **Top topics:** sleep-improvement 2,635, physics-chemistry-biology 2,601, science-explained 2,573, cryptocurrency-and-blockchain 2,478, stress-and-burnout 2,422, responsible-ai-and-ethics 2,337
- **User agent:** `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 (A`

### Meta-ExternalAgent

- **Owner:** Facebook, Inc. (AS32934)
- **Hits:** 82,906 (1.5%) from 76 IP(s) in 1 /16 range(s)
- **/24 ranges (IPs):** `57.141.0.0/24` (76)
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 0 (0.0%); sitemap.xml: 11
- **Requests per IP:** 1,090.9 average
- **Bans:** 7; 368 further requests logged while banned
- **robots.txt violations:** 590 requests that ignored a Disallow (crawling while banned under Disallow: /, or fetching /admin/, /cart/ or /api/)
- **Top sections:** learn 74,401, about 498, tutorials 264, resources 255, marketplace 240, events 238
- **Top topics:** business-intelligence 834, cybersecurity 826, python-programming 824, ai-coding-tools 813, generative-ai 810, literature 809
- **User agent:** `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36 (compati`

### Googlebot

- **Owner:** AT&T Enterprises, LLC (AS7018), Cloudflare, Inc. (AS13335), Comcast Cable Communications, LLC (AS7922), Cox Communications Inc. (AS22773), Fastly, Inc. (AS394192), Google LLC (AS15169), Google LLC (AS396982), Verizon Business (AS701)
- **Hits:** 372 (0.0%) from 11 IP(s) in 9 /16 range(s)
- **/24 ranges (IPs):** `66.249.79.0/24` (3), `66.249.68.0/24` (2), `100.17.230.0/24` (1), `104.56.243.0/24` (1), `68.231.29.0/24` (1), `68.60.156.0/24` (1), `87.81.231.0/24` (1), `99.63.69.0/24` (1)
- **Link-follow vs direct:** 5.4% followed maze links, 94.6% direct fetches
- **robots.txt requests:** 67 (18.0%); sitemap.xml: 0
- **Requests per IP:** 33.8 average
- **Top sections:** learn 255, robots.txt 67, secrets.json 7, favicon.ico 5, config.yaml 4, config.yml 3
- **Top topics:** no-code-low-code 8, ai-agents 7, philosophy 7, web-development 6, ai-security 6, stress-and-burnout 6
- **User agent:** `Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)`

### l9scan

- **Owner:** DigitalOcean, LLC (AS14061)
- **Hits:** 128 (0.0%) from 4 IP(s) in 4 /16 range(s)
- **/24 ranges (IPs):** `138.68.86.0/24` (1), `142.93.129.0/24` (1), `206.189.19.0/24` (1), `68.183.180.0/24` (1)
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 0 (0.0%); sitemap.xml: 0
- **Requests per IP:** 32.0 average
- **Top sections:** api 12, graphql 8, console 4, server 4, server-status 4, about 4
- **User agent:** `Mozilla/5.0 (l9scan/2.0.4363e28383e2331323e2932313; +https://leakix.net)`

### ChatGPT-User

- **Owner:** Cloudflare, Inc. (AS13335), Microsoft Corporation (AS8075)
- **Hits:** 26 (0.0%) from 3 IP(s) in 2 /16 range(s)
- **/24 ranges (IPs):** `104.28.222.0/24` (1), `104.28.254.0/24` (1), `20.125.144.0/24` (1)
- **Vendor range check:** 1/3 IPs inside published ranges; **not listed:** `104.28.222.133`, `104.28.254.134`
- **Link-follow vs direct:** 46.2% followed maze links, 53.8% direct fetches
- **robots.txt requests:** 0 (0.0%); sitemap.xml: 0
- **Requests per IP:** 8.7 average
- **Top sections:** config.yaml 4, config.yml 4, wp-config.php.bak 3, config.json 2, backup.sql.gz 2, config.php.bak 1
- **User agent:** `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot`

### Claude-User

- **Owner:** Google LLC (AS396982)
- **Hits:** 9 (0.0%) from 4 IP(s) in 1 /16 range(s)
- **/24 ranges (IPs):** `160.79.106.0/24` (4)
- **Vendor range check:** 0/4 IPs inside published ranges; **not listed:** `160.79.106.128`, `160.79.106.137`, `160.79.106.138`, `160.79.106.139`
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 4 (44.4%); sitemap.xml: 0
- **Requests per IP:** 2.2 average
- **Top sections:** robots.txt 4
- **User agent:** `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-User/1.0; +claude-user@anthropic.com)`

### Twitterbot

- **Owner:** T-Mobile USA, Inc. (AS21928)
- **Hits:** 1 (0.0%) from 0 IP(s) in 1 /16 range(s)
- **/24 ranges (IPs):** 
- **Link-follow vs direct:** 0.0% followed maze links, 100.0% direct fetches
- **robots.txt requests:** 0 (0.0%); sitemap.xml: 0
- **Top sections:** dashboard 1
- **User agent:** ``

## Hits by network owner

| Owner | Hits | Share | /16s | IPs | Top ranges |
| --- | ---: | ---: | ---: | ---: | --- |
| Amazon.com, Inc. (AS16509) | 2,047,406 | 36.3% | 165 | 3670 | `216.73.0.0/16`, `44.243.0.0/16`, `184.36.0.0/16`, `44.244.0.0/16` |
| Web2Objects LLC (AS62874) | 721,109 | 12.8% | 9 | 2122 | `104.194.0.0/16`, `104.232.0.0/16`, `104.37.0.0/16`, `104.200.0.0/16` |
| Microsoft Corporation (AS8075) | 686,989 | 12.2% | 34 | 1004 | `74.7.0.0/16`, `172.182.0.0/16`, `132.196.0.0/16`, `20.219.0.0/16` |
| GTT Communications Inc. (AS3257) | 318,039 | 5.6% | 6 | 2757 | `172.121.0.0/16`, `104.165.0.0/16`, `70.39.0.0/16`, `216.36.0.0/16` |
| HostPapa (AS36352) | 260,345 | 4.6% | 16 | 769 | `104.168.0.0/16`, `107.172.0.0/16`, `23.94.0.0/16`, `198.46.0.0/16` |
| Apple Inc. (AS714) | 228,781 | 4.1% | 2 | 4140 | `17.166.0.0/16`, `17.183.0.0/16` |
| EGIHosting (AS18779) | 221,015 | 3.9% | 7 | 595 | `50.118.0.0/16`, `192.177.0.0/16`, `142.111.0.0/16`, `172.120.0.0/16` |
| WhiteLabelColo (AS394474) | 207,249 | 3.7% | 3 | 755 | `45.5.0.0/16`, `170.254.0.0/16`, `191.102.0.0/16` |
| Google LLC (AS396982) | 165,318 | 2.9% | 177 | 531 | `16.216.0.0/16`, `34.91.0.0/16`, `35.204.0.0/16`, `34.154.0.0/16` |
| Facebook, Inc. (AS32934) | 150,200 | 2.7% | 4 | 613 | `57.141.0.0/16`, `173.252.0.0/16`, `69.63.0.0/16`, `69.171.0.0/16` |
| Colocation America Corporation (AS47007) | 110,161 | 2.0% | 2 | 261 | `104.224.0.0/16`, `173.46.0.0/16` |
| Wave Broadband (AS11404) | 109,726 | 1.9% | 1 | 261 | `104.164.0.0/16` |
| VIVID-HOSTING LLC (AS64200) | 105,241 | 1.9% | 1 | 250 | `103.105.0.0/16` |
| DedFiberCo (AS16628) | 87,013 | 1.5% | 1 | 201 | `104.237.0.0/16` |
| ColoUp (AS19084) | 86,833 | 1.5% | 2 | 205 | `104.222.0.0/16`, `162.245.0.0/16` |
| Scaleway SAS (AS12876) | 52,045 | 0.9% | 5 | 325 | `51.158.0.0/16`, `151.115.0.0/16`, `51.159.0.0/16`, `62.210.0.0/16` |
| Cogent Communications, LLC (AS174) | 43,563 | 0.8% | 8 | 133 | `38.128.0.0/16`, `154.12.0.0/16`, `154.21.0.0/16`, `154.9.0.0/16` |
| UCLOUD INFORMATION TECHNOLOGY (HK) LIMITED (AS135377) | 5,650 | 0.1% | 6 | 15 | `152.32.0.0/16`, `154.51.0.0/16`, `103.218.0.0/16`, `123.58.0.0/16` |
| Tencent Building, Kejizhongyi Avenue (AS132203) | 4,975 | 0.1% | 35 | 332 | `43.157.0.0/16`, `43.166.0.0/16`, `43.153.0.0/16`, `43.130.0.0/16` |
| Amazon.com, Inc. (AS14618) | 3,583 | 0.1% | 250 | 1057 | `184.198.0.0/16`, `100.60.0.0/16`, `34.206.0.0/16`, `3.221.0.0/16` |
| Techoff Srv Limited (AS48090) | 2,386 | 0.0% | 3 | 25 | `195.178.0.0/16`, `45.148.0.0/16`, `93.123.0.0/16` |
| Tc Datacenter Limited (AS218785) | 1,862 | 0.0% | 2 | 19 | `45.138.0.0/16`, `185.218.0.0/16` |
| AGOTOZ PTE. LTD. (AS9465) | 1,785 | 0.0% | 1 | 7 | `156.225.0.0/16` |
| DigitalOcean, LLC (AS14061) | 1,272 | 0.0% | 57 | 259 | `146.190.0.0/16`, `68.183.0.0/16`, `143.198.0.0/16`, `178.128.0.0/16` |
| M247 Europe SRL (AS9009) | 906 | 0.0% | 20 | 136 | `146.70.0.0/16`, `104.253.0.0/16`, `103.4.0.0/16`, `89.45.0.0/16` |
| CustodianDC Limited (AS50300) | 764 | 0.0% | 1 | 3 | `5.102.0.0/16` |
| Alibaba (US) Technology Co., Ltd. (AS45102) | 686 | 0.0% | 14 | 55 | `43.106.0.0/16`, `8.218.0.0/16`, `47.84.0.0/16`, `43.98.0.0/16` |
| Cloudflare, Inc. (AS13335) | 647 | 0.0% | 2 | 36 | `104.29.0.0/16`, `104.28.0.0/16` |
| OVH SAS (AS16276) | 577 | 0.0% | 30 | 40 | `158.69.0.0/16`, `144.217.0.0/16`, `135.125.0.0/16`, `51.79.0.0/16` |
| Team Blue Carrier Limited (AS34282) | 507 | 0.0% | 1 | 2 | `85.92.0.0/16` |
| T-Mobile USA, Inc. (AS21928) | 499 | 0.0% | 4 | 22 | `47.17.0.0/16`, `172.56.0.0/16`, `172.59.0.0/16`, `172.58.0.0/16` |
| Datacamp Limited (AS212238) | 475 | 0.0% | 29 | 126 | `84.233.0.0/16`, `64.137.0.0/16`, `205.188.0.0/16`, `169.150.0.0/16` |
| CHINANET Guangdong province network (AS58466) | 435 | 0.0% | 1 | 5 | `106.75.0.0/16` |
| NTT America, Inc. (AS2914) | 432 | 0.0% | 1 | 10 | `216.167.0.0/16` |
| GitHub, Inc. (AS36459) | 411 | 0.0% | 1 | 33 | `140.82.0.0/16` |
| HostRoyale Technologies Pvt Ltd (AS203020) | 366 | 0.0% | 22 | 117 | `45.92.0.0/16`, `209.207.0.0/16`, `161.123.0.0/16`, `31.209.0.0/16` |
| Cablevision Systems Corp. (AS6128) | 335 | 0.0% | 11 | 14 | `69.115.0.0/16`, `24.185.0.0/16`, `24.189.0.0/16`, `24.228.0.0/16` |
| Google LLC (AS15169) | 334 | 0.0% | 3 | 9 | `66.249.0.0/16`, `74.125.0.0/16`, `192.178.0.0/16` |
| HostRoyale Technologies Pvt Ltd (AS207990) | 275 | 0.0% | 15 | 66 | `194.34.0.0/16`, `217.9.0.0/16`, `83.229.0.0/16`, `217.194.0.0/16` |
| Fastly, Inc. (AS394192) | 244 | 0.0% | 1 | 199 | `87.81.0.0/16` |
| CtrlS (AS18229) | 231 | 0.0% | 1 | 3 | `45.249.0.0/16` |
| B2 Net Solutions Inc. (AS55286) | 223 | 0.0% | 11 | 119 | `38.154.0.0/16`, `152.232.0.0/16`, `23.236.0.0/16`, `209.127.0.0/16` |
| Censys, Inc. (AS398324) | 222 | 0.0% | 1 | 28 | `66.132.0.0/16` |
| Hetzner Online GmbH (AS24940) | 218 | 0.0% | 24 | 45 | `65.109.0.0/16`, `91.98.0.0/16`, `116.202.0.0/16`, `65.21.0.0/16` |
| BestDC Limited (AS216014) | 194 | 0.0% | 1 | 2 | `193.47.0.0/16` |
| WholeSale Internet, Inc. (AS32097) | 188 | 0.0% | 1 | 1 | `23.128.0.0/16` |
| VPS Dedicated LLC (AS197769) | 185 | 0.0% | 1 | 2 | `102.220.0.0/16` |
| Blatant (AS403005) | 182 | 0.0% | 2 | 2 | `196.251.0.0/16`, `64.89.0.0/16` |
| Fast Servers (Pty) Ltd (AS35830) | 176 | 0.0% | 6 | 57 | `77.81.0.0/16`, `130.49.0.0/16`, `45.66.0.0/16`, `45.88.0.0/16` |
| Eweka Internet Services B.V. (AS34343) | 173 | 0.0% | 2 | 5 | `81.171.0.0/16`, `91.148.0.0/16` |
| 1337 Services GmbH (AS210558) | 166 | 0.0% | 2 | 3 | `45.94.0.0/16`, `185.19.0.0/16` |
| Alex Largman (AS59651) | 149 | 0.0% | 6 | 77 | `170.168.0.0/16`, `122.8.0.0/16`, `193.202.0.0/16`, `5.181.0.0/16` |
| Comcast Cable Communications, LLC (AS7922) | 143 | 0.0% | 91 | 110 | `48.46.0.0/16`, `48.45.0.0/16`, `48.44.0.0/16`, `73.148.0.0/16` |
| Oracle Corporation (AS31898) | 123 | 0.0% | 16 | 17 | `129.213.0.0/16`, `141.148.0.0/16`, `145.241.0.0/16`, `193.122.0.0/16` |
| Cyberneticos Hosting SL (AS198968) | 123 | 0.0% | 2 | 31 | `82.23.0.0/16`, `82.22.0.0/16` |
| Charter Communications LLC (AS20115) | 121 | 0.0% | 21 | 49 | `198.138.0.0/16`, `74.112.0.0/16`, `45.58.0.0/16`, `199.58.0.0/16` |
| LogicWeb Inc. (AS64286) | 120 | 0.0% | 6 | 42 | `154.6.0.0/16`, `149.57.0.0/16`, `64.64.0.0/16`, `98.159.0.0/16` |
| TechTies Inc. (AS197170) | 117 | 0.0% | 5 | 12 | `85.11.0.0/16`, `91.92.0.0/16`, `45.156.0.0/16`, `94.26.0.0/16` |
| Akamai Connected Cloud (AS63949) | 114 | 0.0% | 18 | 47 | `172.236.0.0/16`, `45.79.0.0/16`, `66.228.0.0/16`, `172.239.0.0/16` |
| Datacamp Limited (AS60068) | 114 | 0.0% | 2 | 3 | `89.187.0.0/16`, `185.152.0.0/16` |
| SYN LTD (AS64080) | 104 | 0.0% | 6 | 55 | `45.43.0.0/16`, `107.181.0.0/16`, `155.254.0.0/16`, `198.105.0.0/16` |
| Driftnet Ltd (AS211298) | 101 | 0.0% | 3 | 50 | `195.96.0.0/16`, `87.236.0.0/16`, `185.247.0.0/16` |
| HostRoyale Technologies Pvt Ltd (AS133499) | 98 | 0.0% | 3 | 14 | `89.184.0.0/16`, `77.95.0.0/16`, `80.240.0.0/16` |
| Global Transit Systems LLC (AS213954) | 89 | 0.0% | 3 | 56 | `157.22.0.0/16`, `185.168.0.0/16`, `185.201.0.0/16` |
| LEASEWEB SINGAPORE PTE. LTD. (AS59253) | 85 | 0.0% | 2 | 40 | `104.252.0.0/16`, `45.39.0.0/16` |
| Cox Communications Inc. (AS22773) | 84 | 0.0% | 20 | 37 | `90.96.0.0/16`, `184.181.0.0/16`, `68.11.0.0/16`, `68.110.0.0/16` |
| Leaseweb USA, Inc. (AS395954) | 75 | 0.0% | 7 | 44 | `136.0.0.0/16`, `89.249.0.0/16`, `152.163.0.0/16`, `208.70.0.0/16` |
| Latitude.sh (AS396356) | 72 | 0.0% | 4 | 44 | `92.113.0.0/16`, `81.168.0.0/16`, `185.48.0.0/16`, `43.229.0.0/16` |
| Tier.Net Technologies LLC (AS397423) | 70 | 0.0% | 6 | 37 | `31.58.0.0/16`, `198.37.0.0/16`, `173.0.0.0/16`, `147.124.0.0/16` |
| Hangzhou Alibaba Advertising Co.,Ltd. (AS37963) | 64 | 0.0% | 10 | 13 | `8.163.0.0/16`, `8.148.0.0/16`, `121.196.0.0/16`, `47.114.0.0/16` |
| CHINA UNICOM China169 Backbone (AS4837) | 63 | 0.0% | 8 | 13 | `113.232.0.0/16`, `113.224.0.0/16`, `153.0.0.0/16`, `1.24.0.0/16` |
| Fast Servers (Pty) Ltd (AS43444) | 63 | 0.0% | 4 | 39 | `155.212.0.0/16`, `194.99.0.0/16`, `45.135.0.0/16`, `91.245.0.0/16` |
| Charter Communications Inc (AS11426) | 62 | 0.0% | 15 | 29 | `108.59.0.0/16`, `62.72.0.0/16`, `175.29.0.0/16`, `76.36.0.0/16` |
| HIVELOCITY, Inc. (AS29802) | 62 | 0.0% | 5 | 35 | `145.223.0.0/16`, `194.38.0.0/16`, `45.87.0.0/16`, `185.101.0.0/16` |
| FDCservers.net (AS30058) | 60 | 0.0% | 2 | 21 | `213.169.0.0/16`, `217.117.0.0/16` |
| Cablevision Lightpath LLC (AS54004) | 59 | 0.0% | 1 | 12 | `74.48.0.0/16` |
| Limestone Networks, Inc. (AS46475) | 58 | 0.0% | 9 | 31 | `178.20.0.0/16`, `193.151.0.0/16`, `77.243.0.0/16`, `88.218.0.0/16` |
| The Constant Company, LLC (AS20473) | 56 | 0.0% | 10 | 14 | `137.220.0.0/16`, `203.166.0.0/16`, `45.32.0.0/16`, `192.248.0.0/16` |
| Comcast Cable Communications, LLC (AS33659) | 56 | 0.0% | 2 | 14 | `138.226.0.0/16`, `170.100.0.0/16` |
| Shock Hosting LLC (AS395092) | 56 | 0.0% | 2 | 30 | `82.26.0.0/16`, `82.24.0.0/16` |
| Hype Enterprises (AS13332) | 54 | 0.0% | 5 | 36 | `206.206.0.0/16`, `67.227.0.0/16`, `45.115.0.0/16`, `174.140.0.0/16` |
| Colocation America Corporation (AS21769) | 54 | 0.0% | 7 | 39 | `184.174.0.0/16`, `173.211.0.0/16`, `45.127.0.0/16`, `216.74.0.0/16` |
| WebWorld (AS30900) | 54 | 0.0% | 2 | 29 | `82.29.0.0/16`, `82.25.0.0/16` |
| Lancom Ltd. (AS199081) | 52 | 0.0% | 1 | 19 | `92.112.0.0/16` |
| Dedik Services Limited (AS209413) | 51 | 0.0% | 1 | 1 | `176.65.0.0/16` |
| Unidentified | 50 | 0.0% | 10 | 10 | `172.18.0.0/16`, `127.0.0.0/16`, `121.76.0.0/16`, `141.97.0.0/16` |
| GRUPO PANAGLOBAL 15 S.A (AS264617) | 50 | 0.0% | 3 | 18 | `191.101.0.0/16`, `170.231.0.0/16`, `185.191.0.0/16` |
| Virtual Systems LLC (AS6698) | 50 | 0.0% | 1 | 1 | `91.218.0.0/16` |
| AT&T Enterprises, LLC (AS7018) | 46 | 0.0% | 44 | 44 | `104.56.0.0/16`, `99.63.0.0/16`, `104.179.0.0/16`, `104.58.0.0/16` |
| Ace Data Centers, Inc. (AS11798) | 45 | 0.0% | 3 | 31 | `50.114.0.0/16`, `23.26.0.0/16`, `185.216.0.0/16` |
| Bucklog SARL (AS211590) | 43 | 0.0% | 1 | 2 | `185.177.0.0/16` |
| Getechbrothers, MB (AS202044) | 42 | 0.0% | 2 | 23 | `216.173.0.0/16`, `104.233.0.0/16` |
| OTEnet S.A. (AS6799) | 42 | 0.0% | 10 | 13 | `2.86.0.0/16`, `94.66.0.0/16`, `2.84.0.0/16`, `79.130.0.0/16` |
| Windstream Communications LLC (AS7029) | 41 | 0.0% | 12 | 21 | `91.124.0.0/16`, `109.72.0.0/16`, `64.84.0.0/16`, `149.126.0.0/16` |
| Internet Resources Management SRL (AS48955) | 41 | 0.0% | 8 | 32 | `188.214.0.0/16`, `89.40.0.0/16`, `193.176.0.0/16`, `91.211.0.0/16` |
| DA International Group Ltd. (AS203380) | 40 | 0.0% | 2 | 3 | `217.217.0.0/16`, `83.171.0.0/16` |
| eTOP sp. z o.o. (AS20853) | 40 | 0.0% | 1 | 18 | `46.203.0.0/16` |
| Zkillu SAS (AS215599) | 38 | 0.0% | 1 | 1 | `169.40.0.0/16` |
| Server Galactic Private Limited (AS150423) | 38 | 0.0% | 3 | 25 | `82.108.0.0/16`, `87.82.0.0/16`, `82.119.0.0/16` |
| Verizon Business (AS701) | 37 | 0.0% | 30 | 31 | `72.69.0.0/16`, `100.17.0.0/16`, `108.39.0.0/16`, `65.206.0.0/16` |
| NetLab Global (AS979) | 37 | 0.0% | 2 | 2 | `154.44.0.0/16`, `64.81.0.0/16` |
| Fiba Cloud Operation Company, LLC (AS44382) | 36 | 0.0% | 2 | 2 | `103.83.0.0/16`, `31.40.0.0/16` |
| GLOBAL COMMUNICATION NETWORK LIMITED (AS152179) | 36 | 0.0% | 4 | 17 | `13.143.0.0/16`, `31.77.0.0/16`, `2.26.0.0/16`, `2.27.0.0/16` |
| FiberPower LLC (AS214483) | 36 | 0.0% | 1 | 1 | `23.148.0.0/16` |
| HZ Hosting Ltd (AS59711) | 35 | 0.0% | 2 | 23 | `140.99.0.0/16`, `204.93.0.0/16` |
| Leaseweb UK Limited (AS205544) | 35 | 0.0% | 5 | 23 | `31.59.0.0/16`, `37.44.0.0/16`, `185.236.0.0/16`, `176.113.0.0/16` |
| ServerAstra Kft. (AS56322) | 35 | 0.0% | 1 | 18 | `82.21.0.0/16` |
| Leaseweb Canada Inc. (AS32613) | 34 | 0.0% | 2 | 23 | `192.175.0.0/16`, `64.188.0.0/16` |
| Microsoft Azure | 32 | 0.0% | 3 | 5 | `10.0.0.0/16`, `10.234.0.0/16`, `9.8.0.0/16` |
| PureVoltage Hosting Inc. (AS26548) | 31 | 0.0% | 8 | 18 | `146.19.0.0/16`, `185.61.0.0/16`, `77.220.0.0/16`, `93.177.0.0/16` |
| HostRoyale LLC (AS46516) | 31 | 0.0% | 1 | 17 | `45.41.0.0/16` |
| Evoxt Sdn. Bhd. (AS149440) | 28 | 0.0% | 1 | 1 | `96.126.0.0/16` |
| IP Volume inc (AS202425) | 27 | 0.0% | 4 | 8 | `94.102.0.0/16`, `89.248.0.0/16`, `80.82.0.0/16`, `93.174.0.0/16` |
| Virtual Systems LLC (AS30860) | 27 | 0.0% | 1 | 1 | `85.137.0.0/16` |
| Modat B.V. (AS209334) | 27 | 0.0% | 1 | 9 | `85.217.0.0/16` |
| Chinanet (AS4134) | 26 | 0.0% | 11 | 14 | `123.160.0.0/16`, `171.217.0.0/16`, `49.87.0.0/16`, `1.183.0.0/16` |
| web2objects GmbH (AS50495) | 25 | 0.0% | 4 | 18 | `45.151.0.0/16`, `194.39.0.0/16`, `77.83.0.0/16`, `194.113.0.0/16` |
| Level 3 Parent, LLC (AS3356) | 25 | 0.0% | 1 | 17 | `205.169.0.0/16` |
| Psychz Networks (AS40676) | 24 | 0.0% | 2 | 9 | `146.103.0.0/16`, `205.236.0.0/16` |
| British Telecommunications Limited (AS2856) | 23 | 0.0% | 2 | 12 | `151.245.0.0/16`, `31.121.0.0/16` |
| HostRoyale Technologies Pvt Ltd (AS39486) | 23 | 0.0% | 3 | 21 | `171.22.0.0/16`, `194.116.0.0/16`, `193.42.0.0/16` |
| SYN LTD (AS50077) | 23 | 0.0% | 1 | 15 | `185.135.0.0/16` |
| UAB code200 (AS209709) | 23 | 0.0% | 1 | 9 | `185.210.0.0/16` |
| UAB code200 (AS203061) | 22 | 0.0% | 1 | 15 | `189.81.0.0/16` |
| Kaspersky Lab Switzerland GmbH (AS200107) | 22 | 0.0% | 2 | 6 | `77.74.0.0/16`, `93.159.0.0/16` |
| Servers.com, Inc. (AS7979) | 21 | 0.0% | 5 | 18 | `23.109.0.0/16`, `172.84.0.0/16`, `45.85.0.0/16`, `45.14.0.0/16` |
| Leaseweb USA, Inc. (AS396362) | 21 | 0.0% | 1 | 13 | `2.57.0.0/16` |
| Leaseweb USA, Inc. (AS27411) | 21 | 0.0% | 1 | 12 | `46.202.0.0/16` |
| China Mobile Communications Group Co., Ltd. (AS9808) | 20 | 0.0% | 1 | 4 | `183.204.0.0/16` |
| web2objects GmbH (AS204646) | 20 | 0.0% | 3 | 13 | `45.159.0.0/16`, `45.150.0.0/16`, `45.147.0.0/16` |
| Netlen Internet Hizmetleri Ltd. Sti. (AS44620) | 20 | 0.0% | 1 | 1 | `45.74.0.0/16` |
| INCUBATEC GmbH - Srl (AS34081) | 20 | 0.0% | 1 | 11 | `84.33.0.0/16` |
| Turk Telekom (AS9121) | 19 | 0.0% | 2 | 2 | `212.156.0.0/16`, `95.3.0.0/16` |
| UAB Bite Lietuva (AS210906) | 19 | 0.0% | 4 | 18 | `217.69.0.0/16`, `86.38.0.0/16`, `89.116.0.0/16`, `84.46.0.0/16` |
| Shenzhen Tencent Computer Systems Company Limited (AS45090) | 18 | 0.0% | 13 | 14 | `129.211.0.0/16`, `49.233.0.0/16`, `43.138.0.0/16`, `1.15.0.0/16` |
| SONDATECH S.A.S. (AS263812) | 18 | 0.0% | 2 | 10 | `108.165.0.0/16`, `166.0.0.0/16` |
| Leaseweb Deutschland GmbH (AS28753) | 18 | 0.0% | 5 | 13 | `206.232.0.0/16`, `31.56.0.0/16`, `45.117.0.0/16`, `204.217.0.0/16` |
| Yanoor Islam Khan (AS213186) | 18 | 0.0% | 1 | 1 | `98.142.0.0/16` |
| Data Communication Business Group (AS3462) | 17 | 0.0% | 3 | 4 | `36.226.0.0/16`, `1.161.0.0/16`, `59.115.0.0/16` |
| Leaseweb USA, Inc. (AS393886) | 17 | 0.0% | 1 | 12 | `148.135.0.0/16` |
| Leaseweb USA, Inc. (AS396190) | 17 | 0.0% | 1 | 10 | `191.96.0.0/16` |
| trafficforce, UAB (AS133944) | 16 | 0.0% | 4 | 12 | `45.141.0.0/16`, `207.244.0.0/16`, `209.35.0.0/16`, `43.245.0.0/16` |
| NetJoin Srl (AS64445) | 16 | 0.0% | 6 | 14 | `45.83.0.0/16`, `217.198.0.0/16`, `31.193.0.0/16`, `89.43.0.0/16` |
| Xneelo (Pty) Ltd (AS37153) | 16 | 0.0% | 1 | 10 | `82.27.0.0/16` |
| Korea Telecom (AS4766) | 15 | 0.0% | 2 | 3 | `59.14.0.0/16`, `211.230.0.0/16` |
| Hosting Ukraine LTD (AS200525) | 14 | 0.0% | 1 | 3 | `104.250.0.0/16` |
| Latitude.sh LTDA (AS262287) | 14 | 0.0% | 2 | 11 | `91.123.0.0/16`, `85.198.0.0/16` |
| LeaseWeb Netherlands B.V. (AS60781) | 13 | 0.0% | 6 | 9 | `168.199.0.0/16`, `193.25.0.0/16`, `82.192.0.0/16`, `140.233.0.0/16` |
| Hydra Communications Ltd (AS25369) | 13 | 0.0% | 4 | 10 | `154.16.0.0/16`, `200.138.0.0/16`, `77.67.0.0/16`, `64.205.0.0/16` |
| RCN (AS6079) | 12 | 0.0% | 5 | 8 | `108.171.0.0/16`, `216.133.0.0/16`, `170.124.0.0/16`, `209.122.0.0/16` |
| AIS Fibre (AS133481) | 12 | 0.0% | 3 | 5 | `27.130.0.0/16`, `49.228.0.0/16`, `58.136.0.0/16` |
| PT Telekomunikasi Indonesia (AS7713) | 12 | 0.0% | 3 | 3 | `36.65.0.0/16`, `36.78.0.0/16`, `36.69.0.0/16` |
| Lexistar Alliance Ltd. (AS329225) | 11 | 0.0% | 1 | 9 | `102.212.0.0/16` |
| QuickPacket, LLC (AS46261) | 11 | 0.0% | 1 | 5 | `154.29.0.0/16` |
| Verizon Business (AS6167) | 11 | 0.0% | 11 | 11 | `174.229.0.0/16`, `72.106.0.0/16`, `75.194.0.0/16`, `75.201.0.0/16` |
| LINZ STROM GAS WAERME GmbH fuer Energiedienstleistungen und Telekommunikation (AS35369) | 11 | 0.0% | 1 | 2 | `185.242.0.0/16` |
| Frontier Communications of America, Inc. (AS5650) | 11 | 0.0% | 6 | 6 | `45.157.0.0/16`, `47.146.0.0/16`, `47.184.0.0/16`, `47.186.0.0/16` |
| Oy Crea Nova Hosting Solution Ltd (AS51765) | 10 | 0.0% | 3 | 6 | `45.149.0.0/16`, `103.101.0.0/16`, `103.99.0.0/16` |
| Rackspace.com Sydney (AS58683) | 10 | 0.0% | 1 | 3 | `119.9.0.0/16` |
| Owl Limited (AS43357) | 10 | 0.0% | 2 | 2 | `147.78.0.0/16`, `176.119.0.0/16` |
| Charter Communications Inc (AS10796) | 10 | 0.0% | 7 | 8 | `24.33.0.0/16`, `76.34.0.0/16`, `76.35.0.0/16`, `173.91.0.0/16` |
| Contabo GmbH (AS51167) | 9 | 0.0% | 8 | 9 | `157.173.0.0/16`, `109.205.0.0/16`, `13.140.0.0/16`, `161.97.0.0/16` |
| HUAWEI CLOUDS (AS136907) | 9 | 0.0% | 3 | 3 | `49.0.0.0/16`, `119.8.0.0/16`, `150.40.0.0/16` |
| Leaseweb USA, Inc. (AS394380) | 9 | 0.0% | 1 | 8 | `199.180.0.0/16` |
| China Unicom Beijing Province Network (AS4808) | 8 | 0.0% | 1 | 1 | `114.254.0.0/16` |
| MEVSPACE sp. z o.o. (AS201814) | 8 | 0.0% | 1 | 1 | `149.50.0.0/16` |
| Internet Vikings International AB (AS51747) | 8 | 0.0% | 6 | 8 | `192.36.0.0/16`, `80.248.0.0/16`, `151.248.0.0/16`, `192.71.0.0/16` |
| Code200, UAB (AS149428) | 8 | 0.0% | 1 | 6 | `172.102.0.0/16` |
| CORPORACION NACIONAL DE TELECOMUNICACIONES - CNT EP (AS28006) | 8 | 0.0% | 6 | 7 | `181.112.0.0/16`, `181.211.0.0/16`, `181.113.0.0/16`, `186.46.0.0/16` |
| Palestine Telecommunications Company (PALTEL) (AS12975) | 7 | 0.0% | 4 | 5 | `103.239.0.0/16`, `150.253.0.0/16`, `188.161.0.0/16`, `212.14.0.0/16` |
| Charter Communications, Inc (AS33363) | 7 | 0.0% | 7 | 7 | `104.136.0.0/16`, `107.144.0.0/16`, `107.146.0.0/16`, `173.169.0.0/16` |
| Powerhouse Management, Inc. (AS22363) | 7 | 0.0% | 1 | 2 | `128.90.0.0/16` |
| GSL Networks Pty LTD (AS137409) | 7 | 0.0% | 6 | 7 | `203.25.0.0/16`, `14.102.0.0/16`, `147.90.0.0/16`, `217.145.0.0/16` |
| Charter Communications Inc (AS11427) | 7 | 0.0% | 7 | 7 | `150.221.0.0/16`, `24.162.0.0/16`, `35.146.0.0/16`, `68.201.0.0/16` |
| F.n.s. Holdings Limited (AS206092) | 7 | 0.0% | 2 | 6 | `45.86.0.0/16`, `185.238.0.0/16` |
| Ryamer, LLC (AS400587) | 7 | 0.0% | 1 | 1 | `192.197.0.0/16` |
| UAB Baltnetos komunikacijos (AS213772) | 7 | 0.0% | 1 | 6 | `193.187.0.0/16` |
| ASN for TIANJIN Provincial Net of CT (AS17638) | 7 | 0.0% | 2 | 3 | `221.239.0.0/16`, `221.238.0.0/16` |
| Leaseweb USA, Inc. (AS19148) | 7 | 0.0% | 1 | 1 | `23.81.0.0/16` |
| Virgin Media (AS5089) | 7 | 0.0% | 6 | 6 | `86.18.0.0/16`, `77.102.0.0/16`, `77.103.0.0/16`, `77.96.0.0/16` |
| GoDaddy.com, LLC (AS26496) | 7 | 0.0% | 1 | 1 | `97.74.0.0/16` |
| Zenlayer Inc (AS21859) | 6 | 0.0% | 1 | 4 | `109.105.0.0/16` |
| China Unicom Shanghai network (AS17621) | 6 | 0.0% | 2 | 2 | `139.226.0.0/16`, `113.31.0.0/16` |
| SAKURA Internet Inc. (AS7684) | 6 | 0.0% | 1 | 1 | `133.242.0.0/16` |
| Reliance Jio Infocomm Limited (AS55836) | 6 | 0.0% | 4 | 5 | `152.59.0.0/16`, `152.58.0.0/16`, `49.37.0.0/16`, `49.43.0.0/16` |
| Space Exploration Technologies Corporation (AS14593) | 6 | 0.0% | 3 | 4 | `153.66.0.0/16`, `179.65.0.0/16`, `98.97.0.0/16` |
| ASLINE LIMITED (AS137951) | 6 | 0.0% | 1 | 1 | `168.76.0.0/16` |
| Telefonica de Argentina (AS22927) | 6 | 0.0% | 4 | 5 | `181.20.0.0/16`, `201.177.0.0/16`, `179.41.0.0/16`, `186.128.0.0/16` |
| Leaseweb USA, Inc. (AS7203) | 6 | 0.0% | 1 | 5 | `179.61.0.0/16` |
| TOTAL PLAY TELECOMUNICACIONES, S.A.P.I. DE C.V. (AS17072) | 6 | 0.0% | 3 | 4 | `187.189.0.0/16`, `187.188.0.0/16`, `189.203.0.0/16` |
| Keminet SHPK (AS197706) | 6 | 0.0% | 3 | 6 | `45.67.0.0/16`, `188.68.0.0/16`, `31.171.0.0/16` |
| Webhosting Holdings LLC (AS965) | 6 | 0.0% | 1 | 5 | `23.129.0.0/16` |
| China Unicom Guangdong IP network (AS135061) | 6 | 0.0% | 1 | 1 | `58.251.0.0/16` |
| TM TECHNOLOGY SERVICES SDN. BHD. (AS4788) | 5 | 0.0% | 5 | 5 | `115.134.0.0/16`, `115.135.0.0/16`, `180.75.0.0/16`, `202.188.0.0/16` |
| DZCRD Networks Ltd (AS132817) | 5 | 0.0% | 1 | 4 | `119.42.0.0/16` |
| Brightspeed (AS19901) | 5 | 0.0% | 4 | 5 | `143.103.0.0/16`, `207.49.0.0/16`, `208.161.0.0/16`, `75.170.0.0/16` |
| Sia Nano IT (AS43513) | 5 | 0.0% | 1 | 5 | `150.107.0.0/16` |
| Dedicated.com (AS63018) | 5 | 0.0% | 1 | 1 | `167.160.0.0/16` |
| Vodafone GmbH (AS3209) | 5 | 0.0% | 3 | 3 | `178.27.0.0/16`, `92.208.0.0/16`, `188.193.0.0/16` |
| Glesys Sweden AB (AS42708) | 5 | 0.0% | 4 | 4 | `85.203.0.0/16`, `178.73.0.0/16`, `194.14.0.0/16`, `94.247.0.0/16` |
| JSC Selectel (AS49505) | 5 | 0.0% | 3 | 3 | `91.206.0.0/16`, `188.124.0.0/16`, `188.246.0.0/16` |
| Turing Group Limited (AS140869) | 5 | 0.0% | 1 | 1 | `204.194.0.0/16` |
| Vodafone-panafon Hellenic Telecommunications Company SA (AS3329) | 5 | 0.0% | 3 | 4 | `62.74.0.0/16`, `79.166.0.0/16`, `79.167.0.0/16` |
| 1&1 Versatel GmbH (AS8881) | 5 | 0.0% | 3 | 3 | `89.245.0.0/16`, `89.247.0.0/16`, `89.246.0.0/16` |
| Cyber Internet Services (Pvt) Ltd. (AS9541) | 4 | 0.0% | 3 | 3 | `101.53.0.0/16`, `43.242.0.0/16`, `72.255.0.0/16` |
| Interserver, Inc (AS19318) | 4 | 0.0% | 2 | 2 | `107.148.0.0/16`, `162.35.0.0/16` |
| Philippine Long Distance Telephone Company (AS9299) | 4 | 0.0% | 2 | 2 | `119.93.0.0/16`, `112.209.0.0/16` |
| Cogetel Online, Cambodia, ISP (AS23673) | 4 | 0.0% | 3 | 3 | `202.62.0.0/16`, `124.248.0.0/16`, `203.189.0.0/16` |
| Connect Northwest Internet Services, LLC (AS10557) | 4 | 0.0% | 1 | 3 | `142.252.0.0/16` |
| UFINET PANAMA S.A. (AS52468) | 4 | 0.0% | 3 | 4 | `148.244.0.0/16`, `177.234.0.0/16`, `190.60.0.0/16` |
| H4Y Technologies LLC (AS397373) | 4 | 0.0% | 2 | 4 | `154.30.0.0/16`, `192.154.0.0/16` |
| Earthlink Telecommunications Equipment Trading & Services DMCC (AS199739) | 4 | 0.0% | 1 | 4 | `169.224.0.0/16` |
| EVEO S.A. (AS53107) | 4 | 0.0% | 1 | 1 | `177.136.0.0/16` |
| UAB Cherry Servers (AS59642) | 4 | 0.0% | 2 | 2 | `195.189.0.0/16`, `84.32.0.0/16` |
| HostRoyale Technologies Pvt Ltd (AS44144) | 4 | 0.0% | 3 | 4 | `84.247.0.0/16`, `31.223.0.0/16`, `45.12.0.0/16` |
| GLOBALHOSTINGSOLUTIONS INC (AS46918) | 4 | 0.0% | 1 | 1 | `45.146.0.0/16` |
| Charter Communications Inc (AS12271) | 4 | 0.0% | 2 | 2 | `47.230.0.0/16`, `98.15.0.0/16` |
| Optimum Online (AS53488) | 4 | 0.0% | 1 | 3 | `63.143.0.0/16` |
| VeriSign Infrastructure & Operations (AS11840) | 4 | 0.0% | 1 | 1 | `72.13.0.0/16` |
| Ooredoo Q.S.C. (AS8781) | 4 | 0.0% | 2 | 4 | `78.101.0.0/16`, `89.211.0.0/16` |
| kabelplus GmbH (AS8339) | 4 | 0.0% | 1 | 1 | `81.217.0.0/16` |
| WS Telecom Inc (AS213541) | 4 | 0.0% | 1 | 1 | `85.28.0.0/16` |
| Deutsche Telekom AG (AS3320) | 4 | 0.0% | 2 | 2 | `91.16.0.0/16`, `93.211.0.0/16` |
| Elisa Eesti AS (AS2586) | 4 | 0.0% | 1 | 1 | `94.246.0.0/16` |
| Adeo Datacenter ApS (AS202914) | 3 | 0.0% | 1 | 3 | `103.37.0.0/16` |
| Office National des Postes et Telecommunications ONPT (Maroc Telecom) / IAM (AS36903) | 3 | 0.0% | 3 | 3 | `105.156.0.0/16`, `196.89.0.0/16`, `41.141.0.0/16` |
| Bharti Airtel Ltd., Telemedia Services (AS24560) | 3 | 0.0% | 3 | 3 | `106.219.0.0/16`, `122.161.0.0/16`, `122.176.0.0/16` |
| Nova Telecommunications & Media Single Member S.A (AS25472) | 3 | 0.0% | 3 | 3 | `109.242.0.0/16`, `176.58.0.0/16`, `37.6.0.0/16` |
| Google LLC (AS36040) | 3 | 0.0% | 1 | 2 | `136.22.0.0/16` |
| Google Fiber Inc. (AS16591) | 3 | 0.0% | 3 | 3 | `136.34.0.0/16`, `136.38.0.0/16`, `136.53.0.0/16` |
| IT7 Networks Inc (AS25820) | 3 | 0.0% | 1 | 1 | `144.34.0.0/16` |
| Breezeline (AS11776) | 3 | 0.0% | 2 | 3 | `23.245.0.0/16`, `146.168.0.0/16` |
| Wind Tre S.p.A. (AS1267) | 3 | 0.0% | 2 | 2 | `151.56.0.0/16`, `151.77.0.0/16` |
| Charter Communications Inc (AS20001) | 3 | 0.0% | 3 | 3 | `165.162.0.0/16`, `172.114.0.0/16`, `76.94.0.0/16` |
| China Telecom (AS138169) | 3 | 0.0% | 1 | 1 | `171.111.0.0/16` |
| Emirates Telecommunications Group Company (etisalat Group) Pjsc (AS5384) | 3 | 0.0% | 3 | 3 | `176.204.0.0/16`, `217.165.0.0/16`, `5.193.0.0/16` |
| Mega Cable, S.A. de C.V. (AS13999) | 3 | 0.0% | 3 | 3 | `177.242.0.0/16`, `187.244.0.0/16`, `201.165.0.0/16` |
| UNIFIQUE TELECOMUNICACOES S/A (AS28343) | 3 | 0.0% | 1 | 1 | `186.232.0.0/16` |
| DB3 SERVICOS DE TELECOMUNICACOES S.A (AS28598) | 3 | 0.0% | 3 | 3 | `187.120.0.0/16`, `201.20.0.0/16`, `45.179.0.0/16` |
| Hostinger Operations UAB (AS47583) | 3 | 0.0% | 2 | 2 | `45.13.0.0/16`, `187.124.0.0/16` |
| Kyivstar PJSC (AS15895) | 3 | 0.0% | 1 | 1 | `188.163.0.0/16` |
| UNINET (AS8151) | 3 | 0.0% | 2 | 2 | `189.179.0.0/16`, `201.111.0.0/16` |
| Realcloud OU (AS206804) | 3 | 0.0% | 1 | 1 | `192.159.0.0/16` |
| ONYPHE SAS (AS213412) | 3 | 0.0% | 3 | 3 | `195.184.0.0/16`, `91.230.0.0/16`, `91.231.0.0/16` |
| Uzbektelekom Joint Stock Company (AS8193) | 3 | 0.0% | 2 | 2 | `213.230.0.0/16`, `84.54.0.0/16` |
| tzulo, inc. (AS11878) | 3 | 0.0% | 1 | 1 | `23.234.0.0/16` |
| CABLE ONE, INC. (AS11492) | 3 | 0.0% | 2 | 3 | `72.51.0.0/16`, `24.142.0.0/16` |
| Link3 Technologies Ltd. (AS23688) | 3 | 0.0% | 1 | 2 | `27.147.0.0/16` |
| AltusHost B.V. (AS51430) | 3 | 0.0% | 2 | 2 | `37.46.0.0/16`, `79.142.0.0/16` |
| JSC Ukrtelecom (AS6849) | 3 | 0.0% | 2 | 2 | `46.201.0.0/16`, `37.55.0.0/16` |
| Internetport Sweden AB (AS49770) | 3 | 0.0% | 1 | 3 | `38.225.0.0/16` |
| Surwitel Comunicaciones, S.l. (AS215927) | 3 | 0.0% | 1 | 2 | `5.252.0.0/16` |
| Pilot Fiber, Inc. (AS46450) | 3 | 0.0% | 1 | 1 | `64.204.0.0/16` |
| Charter Communications Inc (AS11351) | 3 | 0.0% | 3 | 3 | `66.24.0.0/16`, `67.240.0.0/16`, `76.180.0.0/16` |
| CenturyLink Communications, LLC (AS209) | 3 | 0.0% | 3 | 3 | `67.0.0.0/16`, `67.7.0.0/16`, `71.218.0.0/16` |
| FLOW (AS30689) | 3 | 0.0% | 1 | 3 | `72.27.0.0/16` |
| INEA sp. z o.o. (AS13110) | 3 | 0.0% | 1 | 1 | `77.65.0.0/16` |
| Orange Polska Spolka Akcyjna (AS5617) | 3 | 0.0% | 2 | 2 | `83.24.0.0/16`, `80.55.0.0/16` |
| IONOS SE (AS8560) | 3 | 0.0% | 1 | 2 | `82.223.0.0/16` |
| SOCIETE NATIONALE DES TELECOMMUNICATIONS (Tunisie Telecom) (AS327934) | 2 | 0.0% | 1 | 1 | `102.152.0.0/16` |
| Airtel Networks Kenya Limited (AS36926) | 2 | 0.0% | 2 | 2 | `102.216.0.0/16`, `154.79.0.0/16` |
| Chittagong multi channel limited, (AS137029) | 2 | 0.0% | 1 | 1 | `103.102.0.0/16` |
| PT Cyberindo Aditama (AS4787) | 2 | 0.0% | 1 | 2 | `103.111.0.0/16` |
| Antaranga Dot Com Ltd (AS132298) | 2 | 0.0% | 2 | 2 | `103.133.0.0/16`, `103.135.0.0/16` |
| Smart Online (AS139813) | 2 | 0.0% | 1 | 1 | `103.145.0.0/16` |
| Varendra IT (AS151391) | 2 | 0.0% | 1 | 1 | `103.150.0.0/16` |
| Juweriyah Networks Private Limited (AS138296) | 2 | 0.0% | 1 | 1 | `103.179.0.0/16` |
| UNIVISION LLC (AS17882) | 2 | 0.0% | 1 | 1 | `103.212.0.0/16` |
| HZ Hosting Ltd (AS202015) | 2 | 0.0% | 1 | 1 | `103.228.0.0/16` |
| Comilla Online (AS133443) | 2 | 0.0% | 1 | 1 | `103.229.0.0/16` |
| Sky Broadband Pvt. Ltd (AS136908) | 2 | 0.0% | 1 | 1 | `103.96.0.0/16` |
| Beijing Qihu Technology Company Limited (AS55992) | 2 | 0.0% | 1 | 2 | `104.192.0.0/16` |
| BIZNET NETWORKS (AS17451) | 2 | 0.0% | 2 | 2 | `112.78.0.0/16`, `45.126.0.0/16` |
| Rangs Nilu Square, 5th Floor, House 75, Road 5/A, Dhanmondi R/A, Dhaka 1209 (AS7565) | 2 | 0.0% | 1 | 1 | `113.11.0.0/16` |
| FPT Telecom Company (AS18403) | 2 | 0.0% | 2 | 2 | `113.22.0.0/16`, `42.114.0.0/16` |
| ANGKOR DATA COMMUNICATION (AS38235) | 2 | 0.0% | 2 | 2 | `116.212.0.0/16`, `203.147.0.0/16` |
| PPCTV broadband service is the first cable and DSL internet in Cambodia (AS38286) | 2 | 0.0% | 1 | 1 | `122.252.0.0/16` |
| Giganet Comunicacoes Multimidia Ltda (AS263487) | 2 | 0.0% | 1 | 1 | `143.255.0.0/16` |
| CONNECT 3 (AS138548) | 2 | 0.0% | 1 | 2 | `157.15.0.0/16` |
| ENEL S.p.A (AS202098) | 2 | 0.0% | 1 | 1 | `158.47.0.0/16` |
| Horry Telephone Cooperative, Inc. (AS21565) | 2 | 0.0% | 2 | 2 | `159.117.0.0/16`, `66.153.0.0/16` |
| Proton AG (AS208172) | 2 | 0.0% | 1 | 1 | `159.26.0.0/16` |
| Performive LLC (AS46562) | 2 | 0.0% | 2 | 2 | `162.253.0.0/16`, `192.252.0.0/16` |
| LINKFIRE TELECOM LTDA (AS265204) | 2 | 0.0% | 1 | 1 | `167.250.0.0/16` |
| BL Networks (AS399629) | 2 | 0.0% | 2 | 2 | `168.100.0.0/16`, `206.188.0.0/16` |
| Fusiora OU (AS214693) | 2 | 0.0% | 1 | 1 | `169.128.0.0/16` |
| Ezee Fiber (AS35847) | 2 | 0.0% | 1 | 2 | `170.203.0.0/16` |
| My Tech BZ (AS52449) | 2 | 0.0% | 1 | 1 | `170.247.0.0/16` |
| Uniti Fiber Holdings Inc. (AS13760) | 2 | 0.0% | 1 | 1 | `170.249.0.0/16` |
| True Online (AS17552) | 2 | 0.0% | 1 | 1 | `171.96.0.0/16` |
| Rogers Communications Canada Inc. (AS812) | 2 | 0.0% | 1 | 1 | `173.32.0.0/16` |
| LLC Multiservice (AS52043) | 2 | 0.0% | 1 | 1 | `176.124.0.0/16` |
| Natel Telecom Ltda. - ME (AS262468) | 2 | 0.0% | 1 | 1 | `177.53.0.0/16` |
| O2 Czech Republic, a.s. (AS41046) | 2 | 0.0% | 1 | 1 | `178.72.0.0/16` |
| Comfort XXI Century Ltd. (AS204144) | 2 | 0.0% | 1 | 1 | `185.112.0.0/16` |
| Energy Bridge Sarl (AS56902) | 2 | 0.0% | 1 | 1 | `185.128.0.0/16` |
| 31173 Services AB (AS39351) | 2 | 0.0% | 2 | 2 | `185.209.0.0/16`, `185.213.0.0/16` |
| UAB Cherry Servers (AS204770) | 2 | 0.0% | 1 | 1 | `185.8.0.0/16` |
| Dialnet de Colombia S.A. E.S.P. (AS27837) | 2 | 0.0% | 1 | 1 | `186.1.0.0/16` |
| BRASIL TECPAR AMIGO AVATO (AS262907) | 2 | 0.0% | 2 | 2 | `186.195.0.0/16`, `187.84.0.0/16` |
| SERVICIOS DE TELECOMUNICACIONES SETEL S.A. (XTRIM EC) (AS14522) | 2 | 0.0% | 1 | 1 | `186.66.0.0/16` |
| INTERNET CORDOBA S.A.S (AS270099) | 2 | 0.0% | 1 | 1 | `190.109.0.0/16` |
| COLOMBIA TELECOMUNICACIONES S.A. ESP BIC (AS3816) | 2 | 0.0% | 1 | 1 | `190.66.0.0/16` |
| Cincinnati Bell Telephone Company LLC (AS6181) | 2 | 0.0% | 2 | 2 | `192.24.0.0/16`, `208.102.0.0/16` |
| Blix Solutions AS (AS50304) | 2 | 0.0% | 1 | 1 | `193.138.0.0/16` |
| O.m.c. Computers & Communications Ltd (AS44709) | 2 | 0.0% | 2 | 2 | `194.36.0.0/16`, `79.108.0.0/16` |
| Naukowa I Akademicka Siec Komputerowa - Panstwowy Instytut Badawczy (AS8308) | 2 | 0.0% | 1 | 1 | `195.164.0.0/16` |
| WebSupport s.r.o. (AS51013) | 2 | 0.0% | 1 | 1 | `195.210.0.0/16` |
| Web Telecom Services (PTY) Ltd (AS328029) | 2 | 0.0% | 1 | 1 | `196.61.0.0/16` |
| 3S INF (AS37671) | 2 | 0.0% | 1 | 1 | `197.15.0.0/16` |
| Zenlayer Inc (AS62610) | 2 | 0.0% | 2 | 2 | `199.190.0.0/16`, `66.93.0.0/16` |
| Clouvider Limited (AS62240) | 2 | 0.0% | 1 | 2 | `200.162.0.0/16` |
| BIA PADUA INTERNET E S.C.M. LTDA (AS262519) | 2 | 0.0% | 1 | 1 | `201.131.0.0/16` |
| United Telephone Company (AS40237) | 2 | 0.0% | 2 | 2 | `206.251.0.0/16`, `76.72.0.0/16` |
| Hathway IP Over Cable Internet (AS17488) | 2 | 0.0% | 2 | 2 | `210.18.0.0/16`, `27.4.0.0/16` |
| Vivacom Bulgaria EAD (AS8866) | 2 | 0.0% | 1 | 1 | `212.25.0.0/16` |
| Rostelecom (AS12389) | 2 | 0.0% | 2 | 2 | `213.242.0.0/16`, `5.139.0.0/16` |
| Spetsnet LLC (AS44019) | 2 | 0.0% | 1 | 1 | `31.128.0.0/16` |
| HostRoyale Technologies Pvt Ltd (AS204287) | 2 | 0.0% | 2 | 2 | `31.98.0.0/16`, `86.104.0.0/16` |
| ONETECH SERVICOS DE COMUNICACAO E MULTIMIDIA LTDA (AS269501) | 2 | 0.0% | 1 | 1 | `38.43.0.0/16` |
| GALAXY ENTERTAINMENT DE VENEZUELA, S.C.A. (AS263806) | 2 | 0.0% | 1 | 1 | `38.74.0.0/16` |
| Gujarat Telelink Pvt Ltd (AS45916) | 2 | 0.0% | 2 | 2 | `43.241.0.0/16`, `43.250.0.0/16` |
| Doornet sa de cv (AS28433) | 2 | 0.0% | 1 | 1 | `45.174.0.0/16` |
| Metronet (AS30600) | 2 | 0.0% | 1 | 2 | `46.110.0.0/16` |
| Sino Worldwide Trading Limited (AS211443) | 2 | 0.0% | 1 | 1 | `46.151.0.0/16` |
| Super Cell Network For Internet Services Ltd (AS201749) | 2 | 0.0% | 1 | 1 | `5.175.0.0/16` |
| Joint stock company For (AS48642) | 2 | 0.0% | 1 | 1 | `5.199.0.0/16` |
| Pishgaman Toseeh Ertebatat Company (Private Joint Stock) (AS49100) | 2 | 0.0% | 1 | 1 | `5.202.0.0/16` |
| PenTeleData Inc. (AS3737) | 2 | 0.0% | 2 | 2 | `64.67.0.0/16`, `70.44.0.0/16` |
| Cipherkey Exchange Corp. (AS25668) | 2 | 0.0% | 1 | 1 | `65.110.0.0/16` |
| Hulum Almustakbal Company for Communication Engineering and Services Ltd (AS203214) | 2 | 0.0% | 1 | 2 | `65.20.0.0/16` |
| CariNet, Inc. (AS10439) | 2 | 0.0% | 1 | 1 | `71.6.0.0/16` |
| University of Illinois (AS40387) | 2 | 0.0% | 1 | 1 | `72.36.0.0/16` |
| Lanet Network Ltd (AS49332) | 2 | 0.0% | 1 | 1 | `80.243.0.0/16` |
| Akhtar Technologies Limited (AS207295) | 2 | 0.0% | 1 | 1 | `82.39.0.0/16` |
| Hivelocity LLC (AS61317) | 2 | 0.0% | 1 | 1 | `83.168.0.0/16` |
| Aria Shatel PJSC (AS31549) | 2 | 0.0% | 1 | 1 | `84.241.0.0/16` |
| PROMEDIA NOWICKI WESOLOWSKI Sp.J. (AS51944) | 2 | 0.0% | 1 | 1 | `91.227.0.0/16` |
| Performance-Net LLC (AS209221) | 2 | 0.0% | 1 | 2 | `91.247.0.0/16` |
| Caspian Telecom LLC (AS201167) | 2 | 0.0% | 1 | 1 | `94.20.0.0/16` |
| Albanian Satellite Communications sh.p.k. (AS47394) | 2 | 0.0% | 1 | 2 | `95.107.0.0/16` |
| AWS | 1 | 0.0% | 1 | 1 | `100.64.0.0/16` |
| Beijing Volcano Engine Technology Co., Ltd. (AS137718) | 1 | 0.0% | 1 | 1 | `101.126.0.0/16` |
| PT Remala Abadi (AS38511) | 1 | 0.0% | 1 | 1 | `101.255.0.0/16` |
| Glide Student & Residential Limited (AS42689) | 1 | 0.0% | 1 | 1 | `103.104.0.0/16` |
| MD Firozur Rahman (AS137976) | 1 | 0.0% | 1 | 1 | `103.119.0.0/16` |
| U.P. COMMUNICATION SERVICES PVT LTD (AS59162) | 1 | 0.0% | 1 | 1 | `103.134.0.0/16` |
| PT Deneva (AS138115) | 1 | 0.0% | 1 | 1 | `103.143.0.0/16` |
| PT. Putra Lebak Banten (AS139972) | 1 | 0.0% | 1 | 1 | `103.147.0.0/16` |
| Net Gate (Pvt) Ltd (AS142295) | 1 | 0.0% | 1 | 1 | `103.167.0.0/16` |
| KKD BROADBAND PRIVATE LIMITED (AS142527) | 1 | 0.0% | 1 | 1 | `103.171.0.0/16` |
| PT Aplikanusa Lintasarta (AS4800) | 1 | 0.0% | 1 | 1 | `103.187.0.0/16` |
| Elyzium Technologies Pvt. Ltd. (AS134319) | 1 | 0.0% | 1 | 1 | `103.194.0.0/16` |
| Business Network (AS134204) | 1 | 0.0% | 1 | 1 | `103.211.0.0/16` |
| WISH NET PRIVATE LIMITED (AS45775) | 1 | 0.0% | 1 | 1 | `103.219.0.0/16` |
| ACE IT Networks Limited (AS58800) | 1 | 0.0% | 1 | 1 | `103.245.0.0/16` |
| Pioneer Elabs Ltd. (AS150008) | 1 | 0.0% | 1 | 1 | `103.252.0.0/16` |
| Highline Services, LLC (AS32798) | 1 | 0.0% | 1 | 1 | `108.160.0.0/16` |
| OTEnet S.A. (AS29247) | 1 | 0.0% | 1 | 1 | `109.178.0.0/16` |
| LLC McLaut-Invest (AS25133) | 1 | 0.0% | 1 | 1 | `109.227.0.0/16` |
| Donbass Electronic Communications Ltd. (AS20590) | 1 | 0.0% | 1 | 1 | `109.254.0.0/16` |
| Subisu Cablenet (Pvt) Ltd, Baluwatar, Kathmandu, Nepal (AS4007) | 1 | 0.0% | 1 | 1 | `110.34.0.0/16` |
| National Telecom Public Company Limited (AS131090) | 1 | 0.0% | 1 | 1 | `110.77.0.0/16` |
| Binariang Berhad (AS9534) | 1 | 0.0% | 1 | 1 | `113.211.0.0/16` |
| Tire-1 IP Transit Provider of Bangladesh (AS17806) | 1 | 0.0% | 1 | 1 | `114.130.0.0/16` |
| BRACNet Limited (AS24342) | 1 | 0.0% | 1 | 1 | `115.127.0.0/16` |
| PT. Simaya Jejaring Mandiri (AS38783) | 1 | 0.0% | 1 | 1 | `115.178.0.0/16` |
| Viettel Corporation (AS24086) | 1 | 0.0% | 1 | 1 | `116.100.0.0/16` |
| NTT SINGAPORE PTE LTD (AS17645) | 1 | 0.0% | 1 | 1 | `116.51.0.0/16` |
| Starhub Ltd (AS55430) | 1 | 0.0% | 1 | 1 | `116.89.0.0/16` |
| National Internet Backbone (AS9829) | 1 | 0.0% | 1 | 1 | `117.244.0.0/16` |
| XYZ Telecom Pty Ltd (AS9336) | 1 | 0.0% | 1 | 1 | `118.127.0.0/16` |
| Vodafone Next Generation Services Limited (AS17435) | 1 | 0.0% | 1 | 1 | `118.90.0.0/16` |
| BDCOM Online Limited (AS24122) | 1 | 0.0% | 1 | 1 | `119.40.0.0/16` |
| PT SELARAS CITRA TERABIT (AS131706) | 1 | 0.0% | 1 | 1 | `121.101.0.0/16` |
| CoastConnect LLC (AS398754) | 1 | 0.0% | 1 | 1 | `130.250.0.0/16` |
| Converge ICT Solutions Inc. (AS17639) | 1 | 0.0% | 1 | 1 | `136.158.0.0/16` |
| VICONTEC TECNOLOGIA INTERNET E REDES LTDA (AS263908) | 1 | 0.0% | 1 | 1 | `138.204.0.0/16` |
| Highland Communications LLC (AS395437) | 1 | 0.0% | 1 | 1 | `138.43.0.0/16` |
| Globe Telecoms (AS4775) | 1 | 0.0% | 1 | 1 | `138.84.0.0/16` |
| Hanoi Telecom Joint Stock Company - HCMC Branch (AS24088) | 1 | 0.0% | 1 | 1 | `14.0.0.0/16` |
| ITV-3 (AS12119) | 1 | 0.0% | 1 | 1 | `140.177.0.0/16` |
| PURtel.com GmbH (AS62336) | 1 | 0.0% | 1 | 1 | `141.78.0.0/16` |
| N. DE CARVALHO SANTANA EIRELI (AS264050) | 1 | 0.0% | 1 | 1 | `143.137.0.0/16` |
| British Telecommunications Limited (AS6871) | 1 | 0.0% | 1 | 1 | `147.147.0.0/16` |
| Mexico Red de Telecomunicaciones, S. de R.L. de C.V. (AS28533) | 1 | 0.0% | 1 | 1 | `148.246.0.0/16` |
| ITS Technology Group Limited (AS41354) | 1 | 0.0% | 1 | 1 | `149.86.0.0/16` |
| Tele2 SWIPnet (AS1257) | 1 | 0.0% | 1 | 1 | `150.241.0.0/16` |
| Twin Lakes Telephone Cooperative Corporation (AS19331) | 1 | 0.0% | 1 | 1 | `150.252.0.0/16` |
| Asahi Net (AS4685) | 1 | 0.0% | 1 | 1 | `150.9.0.0/16` |
| Chaos Computer Club Veranstaltungsgesellschaft mbH (AS13020) | 1 | 0.0% | 1 | 1 | `151.218.0.0/16` |
| Iran Telecommunication Company PJS (AS58224) | 1 | 0.0% | 1 | 1 | `151.233.0.0/16` |
| Telefonica Moviles del Uruguay SA (AS19422) | 1 | 0.0% | 1 | 1 | `152.156.0.0/16` |
| Meriwether Lewis Electric Cooperative (AS396956) | 1 | 0.0% | 1 | 1 | `152.42.0.0/16` |
| netcup GmbH (AS214996) | 1 | 0.0% | 1 | 1 | `152.53.0.0/16` |
| RouterHosting LLC (AS14956) | 1 | 0.0% | 1 | 1 | `153.75.0.0/16` |
| Hytron Network Services Limited (AS151407) | 1 | 0.0% | 1 | 1 | `154.88.0.0/16` |
| PT DES Teknologi Informasi (AS45302) | 1 | 0.0% | 1 | 1 | `157.119.0.0/16` |
| Optixcom sh.p.k. (AS205923) | 1 | 0.0% | 1 | 1 | `158.173.0.0/16` |
| TIME dotCom Berhad No. 14, Jalan Majistret U1/26 Hicom Glenmarie Industrial Park 40150 Shah A (AS9930) | 1 | 0.0% | 1 | 1 | `161.142.0.0/16` |
| Planters Communications, LLC (AS26744) | 1 | 0.0% | 1 | 1 | `162.247.0.0/16` |
| PT Rajasa Sinergi Komunikasi (AS153895) | 1 | 0.0% | 1 | 1 | `163.227.0.0/16` |
| HK Broadband Network Ltd. (AS10103) | 1 | 0.0% | 1 | 1 | `165.84.0.0/16` |
| CoreWeave, Inc (AS33425) | 1 | 0.0% | 1 | 1 | `166.19.0.0/16` |
| LINKEAR SRL (AS263801) | 1 | 0.0% | 1 | 1 | `168.196.0.0/16` |
| 4G Telecom (AS327786) | 1 | 0.0% | 1 | 1 | `169.255.0.0/16` |
| IBM Cloud (AS36351) | 1 | 0.0% | 1 | 1 | `169.62.0.0/16` |
| Corporacion Laceibanetsociety (AS263740) | 1 | 0.0% | 1 | 1 | `170.246.0.0/16` |
| VIVA TECNOLOGIA TELECOMUNICACOES LTDA (AS61618) | 1 | 0.0% | 1 | 1 | `170.81.0.0/16` |
| Digicel Trinidad and Tobago Ltd. (AS27800) | 1 | 0.0% | 1 | 1 | `170.84.0.0/16` |
| FedEx Internet Technologies Corporation (AS7726) | 1 | 0.0% | 1 | 1 | `170.86.0.0/16` |
| East Central Energy (AS32990) | 1 | 0.0% | 1 | 1 | `173.250.0.0/16` |
| PE Zinstein Hariton Vladimirovich (AS43936) | 1 | 0.0% | 1 | 1 | `176.101.0.0/16` |
| Limited Liability Company Radio Network (AS198820) | 1 | 0.0% | 1 | 1 | `176.118.0.0/16` |
| Superonline Iletisim Hizmetleri A.S. (AS34984) | 1 | 0.0% | 1 | 1 | `176.235.0.0/16` |
| Telefonica De Espana S.a.u. (AS3352) | 1 | 0.0% | 1 | 1 | `176.84.0.0/16` |
| ACESSOLINE TELECOMUNICACOES LTDA (AS262391) | 1 | 0.0% | 1 | 1 | `177.131.0.0/16` |
| BTT TELECOMUNICACOES S.A. (AS28656) | 1 | 0.0% | 1 | 1 | `177.55.0.0/16` |
| Republican Unitary Telecommunication Enterprise Beltelecom (AS6697) | 1 | 0.0% | 1 | 1 | `178.120.0.0/16` |
| Mada Al-Arab General Services Company (AS51407) | 1 | 0.0% | 1 | 1 | `178.130.0.0/16` |
| PrJSC VF UKRAINE (AS21497) | 1 | 0.0% | 1 | 1 | `178.136.0.0/16` |
| Pombonet Telecomunicacoes e Informatica (AS262988) | 1 | 0.0% | 1 | 1 | `179.125.0.0/16` |
| AXES SERVICOS DE COMUNICACAO LTDA. (AS263422) | 1 | 0.0% | 1 | 1 | `179.191.0.0/16` |
| Pacifico Cable SPA. (AS27901) | 1 | 0.0% | 1 | 1 | `179.60.0.0/16` |
| FASTNET TELECOM (AS52711) | 1 | 0.0% | 1 | 1 | `179.96.0.0/16` |
| NTT COMMUNICATIONS INDIA NETWORK SERVICES PRIVATE LIMITED (AS17439) | 1 | 0.0% | 1 | 1 | `180.179.0.0/16` |
| Bangladesh Telecommunications Company Limited (BTCL), Nationwide PSTN Operator and Data and  (AS45588) | 1 | 0.0% | 1 | 1 | `180.211.0.0/16` |
| Telecel S.A. (AS23201) | 1 | 0.0% | 1 | 1 | `181.120.0.0/16` |
| SOCIEDAD BUENA HOSTING, S.A. (AS263735) | 1 | 0.0% | 1 | 1 | `181.177.0.0/16` |
| Telefonica del Sur S.A. (AS14117) | 1 | 0.0% | 1 | 1 | `181.226.0.0/16` |
| Ei Telecom LTDA (AS267563) | 1 | 0.0% | 1 | 1 | `181.233.0.0/16` |
| CT-HangZhou-IDC (AS58461) | 1 | 0.0% | 1 | 1 | `183.134.0.0/16` |
| Triple T Broadband Public Company Limited (AS138524) | 1 | 0.0% | 1 | 1 | `183.88.0.0/16` |
| Pooya Parto Qeshm Cooperative Company (AS43395) | 1 | 0.0% | 1 | 1 | `185.140.0.0/16` |
| YouFibre Limited (AS212655) | 1 | 0.0% | 1 | 1 | `185.154.0.0/16` |
| Tarin General Trading and Setting Up Internet Device LTD (AS197882) | 1 | 0.0% | 1 | 1 | `185.184.0.0/16` |
| Bamboozle Web Services MEA FZ-LLC (AS200851) | 1 | 0.0% | 1 | 1 | `185.243.0.0/16` |
| Osirnet Info Telecom Ltda. (AS262459) | 1 | 0.0% | 1 | 1 | `186.208.0.0/16` |
| BR.Digital Telecom (AS14840) | 1 | 0.0% | 1 | 1 | `186.211.0.0/16` |
| Claro NXT Telecomunicacoes Ltda (AS28573) | 1 | 0.0% | 1 | 1 | `186.218.0.0/16` |
| REDE MINAS TELECOM LTDA (AS262805) | 1 | 0.0% | 1 | 1 | `186.250.0.0/16` |
| SIM INTERNET PROVEDORES DE INTERNET EIRELI. (AS28267) | 1 | 0.0% | 1 | 1 | `187.17.0.0/16` |
| ALGAR TELECOM S/A (AS16735) | 1 | 0.0% | 1 | 1 | `187.32.0.0/16` |
| Crelcom LLC (AS6789) | 1 | 0.0% | 1 | 1 | `188.114.0.0/16` |
| Three (AS206067) | 1 | 0.0% | 1 | 1 | `188.30.0.0/16` |
| BVNET S.A. (AS27833) | 1 | 0.0% | 1 | 1 | `190.1.0.0/16` |
| networksdelmanana.com (AS52485) | 1 | 0.0% | 1 | 1 | `190.123.0.0/16` |
| Manquehuenet (AS18822) | 1 | 0.0% | 1 | 1 | `190.215.0.0/16` |
| Telecom Argentina S.A. (AS7303) | 1 | 0.0% | 1 | 1 | `190.247.0.0/16` |
| UNE EPM TELECOMUNICACIONES S.A. (AS13489) | 1 | 0.0% | 1 | 1 | `190.71.0.0/16` |
| Saudi Telecom Company JSC (AS25019) | 1 | 0.0% | 1 | 1 | `192.7.0.0/16` |
| Gigahost AS (AS56655) | 1 | 0.0% | 1 | 1 | `193.200.0.0/16` |
| Cyberzone S.A. (AS209854) | 1 | 0.0% | 1 | 1 | `193.56.0.0/16` |
| GlobalConnect AB (AS12552) | 1 | 0.0% | 1 | 1 | `194.132.0.0/16` |
| LLC Eksintech (AS3255) | 1 | 0.0% | 1 | 1 | `194.44.0.0/16` |
| Orion Network Limited (AS41564) | 1 | 0.0% | 1 | 1 | `196.196.0.0/16` |
| TELEKOM NETWORKS MALAWI LTD (AS36913) | 1 | 0.0% | 1 | 1 | `196.216.0.0/16` |
| Eduardo Mondlane University (AS31960) | 1 | 0.0% | 1 | 1 | `196.3.0.0/16` |
| RAIN GROUP HOLDINGS (PTY) LTD (AS37105) | 1 | 0.0% | 1 | 1 | `197.184.0.0/16` |
| Inq. Digital Limited (AS37187) | 1 | 0.0% | 1 | 1 | `197.211.0.0/16` |
| Airtel Congo S.A (AS37550) | 1 | 0.0% | 1 | 1 | `197.214.0.0/16` |
| A1 Srbija d.o.o. Beograd (AS44143) | 1 | 0.0% | 1 | 1 | `198.143.0.0/16` |
| The Shadowserver Foundation, Inc. (AS22168) | 1 | 0.0% | 1 | 1 | `199.165.0.0/16` |
| Dauphin Telecom (AS33392) | 1 | 0.0% | 1 | 1 | `199.19.0.0/16` |
| Digicel St.Lucia Ltd (AS395561) | 1 | 0.0% | 1 | 1 | `199.223.0.0/16` |
| East Mississippi Connect, LLC (AS399007) | 1 | 0.0% | 1 | 1 | `199.247.0.0/16` |
| TDC Holding A/S (AS3292) | 1 | 0.0% | 1 | 1 | `2.107.0.0/16` |
| Telefonica Germany (AS6805) | 1 | 0.0% | 1 | 1 | `2.214.0.0/16` |
| MI INTERNET SPA (AS52510) | 1 | 0.0% | 1 | 1 | `200.123.0.0/16` |
| 12651980 CANADA INC. (AS399486) | 1 | 0.0% | 1 | 1 | `200.13.0.0/16` |
| Poxley Provedor de Internet Ltda (AS61763) | 1 | 0.0% | 1 | 1 | `201.159.0.0/16` |
| MAGAZINE LUIZA S/A (AS272432) | 1 | 0.0% | 1 | 1 | `201.23.0.0/16` |
| AmberIT Limited (AS23956) | 1 | 0.0% | 1 | 1 | `202.4.0.0/16` |
| Shenandoah Cable Television LLC (AS4922) | 1 | 0.0% | 1 | 1 | `204.111.0.0/16` |
| Nortex Communications Company (AS16823) | 1 | 0.0% | 1 | 1 | `209.55.0.0/16` |
| United States Department of Defense (DoD) (AS749) | 1 | 0.0% | 1 | 1 | `21.37.0.0/16` |
| Taiwan Academic Network (TANet) Information Center (AS1659) | 1 | 0.0% | 1 | 1 | `210.240.0.0/16` |
| Kamatera Inc (AS204548) | 1 | 0.0% | 1 | 1 | `212.115.0.0/16` |
| VIM TV LTD (AS199702) | 1 | 0.0% | 1 | 1 | `213.149.0.0/16` |
| BCI Mississippi Broadband,LLC (AS46687) | 1 | 0.0% | 1 | 1 | `216.119.0.0/16` |
| J.c. Tecnics, S.l. (AS212849) | 1 | 0.0% | 1 | 1 | `217.150.0.0/16` |
| Alexhost S.r.l. (AS200019) | 1 | 0.0% | 1 | 1 | `217.156.0.0/16` |
| QTnet,Inc. (AS7679) | 1 | 0.0% | 1 | 1 | `218.219.0.0/16` |
| China Mobile communications corporation (AS56044) | 1 | 0.0% | 1 | 1 | `223.100.0.0/16` |
| CMPak Limited (AS138423) | 1 | 0.0% | 1 | 1 | `223.123.0.0/16` |
| JBN telephone Co Inc. (AS394285) | 1 | 0.0% | 1 | 1 | `23.88.0.0/16` |
| Kazi Sazzad Hossain T/A Millennium Computers & Networking (AS134113) | 1 | 0.0% | 1 | 1 | `27.123.0.0/16` |
| Dhaka Fiber Net Limited (AS55492) | 1 | 0.0% | 1 | 1 | `27.131.0.0/16` |
| WorldLink Communications Pvt Ltd (AS17501) | 1 | 0.0% | 1 | 1 | `27.34.0.0/16` |
| Southern New England Telephone Company and SNET America, Inc. (AS46690) | 1 | 0.0% | 1 | 1 | `32.221.0.0/16` |
| Gatik Business Solutions (AS132559) | 1 | 0.0% | 1 | 1 | `36.255.0.0/16` |
| Aria Shatel PJSC (AS34369) | 1 | 0.0% | 1 | 1 | `37.148.0.0/16` |
| Envia Tel GmbH (AS21413) | 1 | 0.0% | 1 | 1 | `37.247.0.0/16` |
| IPAX GmbH (AS44133) | 1 | 0.0% | 1 | 1 | `37.252.0.0/16` |
| Aztelekom LLC (AS28787) | 1 | 0.0% | 1 | 1 | `37.61.0.0/16` |
| LUCIDACLOUD LIMITED (AS139659) | 1 | 0.0% | 1 | 1 | `38.147.0.0/16` |
| City of Westfield (Gas & Electric Light Department) (AS393856) | 1 | 0.0% | 1 | 1 | `38.172.0.0/16` |
| CONNECTBR TELECOM (AS274469) | 1 | 0.0% | 1 | 1 | `38.19.0.0/16` |
| DAHMER MARIANO ROBERTO ADRIANO (AS273063) | 1 | 0.0% | 1 | 1 | `38.191.0.0/16` |
| StarVision, Inc. (AS15153) | 1 | 0.0% | 1 | 1 | `38.21.0.0/16` |
| Tech Futures Interactive Inc. (AS394256) | 1 | 0.0% | 1 | 1 | `38.240.0.0/16` |
| Wire 3 LLC (AS400194) | 1 | 0.0% | 1 | 1 | `38.59.0.0/16` |
| China Mobile communications corporation (AS56041) | 1 | 0.0% | 1 | 1 | `39.182.0.0/16` |
| Safaricom Limited (AS37061) | 1 | 0.0% | 1 | 1 | `41.139.0.0/16` |
| Vox Telecom Ltd (AS11845) | 1 | 0.0% | 1 | 1 | `41.193.0.0/16` |
| Vodacom Tanzania Ltd (AS36908) | 1 | 0.0% | 1 | 1 | `41.223.0.0/16` |
| BACKBONE CONNECTIVITY NETWORK (NIGERIA) LIMITED (AS37688) | 1 | 0.0% | 1 | 1 | `41.242.0.0/16` |
| IDDQD-AS (AS8452) | 1 | 0.0% | 1 | 1 | `41.35.0.0/16` |
| Pfcloud UG (haftungsbeschrankt) (AS51396) | 1 | 0.0% | 1 | 1 | `45.144.0.0/16` |
| CDM TELECOM (AS268554) | 1 | 0.0% | 1 | 1 | `45.163.0.0/16` |
| CONECT TEC TELECOMUNICACOES LTDA (AS269405) | 1 | 0.0% | 1 | 1 | `45.185.0.0/16` |
| WELINK (AS135405) | 1 | 0.0% | 1 | 1 | `45.195.0.0/16` |
| M M da Silva (AS267324) | 1 | 0.0% | 1 | 1 | `45.233.0.0/16` |
| NARI EQUIPAMENTOS DE COMUNICACAO (AS268277) | 1 | 0.0% | 1 | 1 | `45.237.0.0/16` |
| Kappa Internet Services Private Limited (AS45433) | 1 | 0.0% | 1 | 1 | `45.250.0.0/16` |
| REAL LIFE COMERCIO E SERVICOS LTDA (AS266592) | 1 | 0.0% | 1 | 1 | `45.7.0.0/16` |
| Nova Telecommunications & Media Single Member S.A (AS1241) | 1 | 0.0% | 1 | 1 | `46.246.0.0/16` |
| ISP Alliance a.s. (AS47232) | 1 | 0.0% | 1 | 1 | `46.29.0.0/16` |
| Omani Qatari Telecommunication Company SAOC (AS50010) | 1 | 0.0% | 1 | 1 | `46.40.0.0/16` |
| XFERA Moviles S.A. (AS15704) | 1 | 0.0% | 1 | 1 | `46.6.0.0/16` |
| Optimum (AS19108) | 1 | 0.0% | 1 | 1 | `47.222.0.0/16` |
| LG POWERCOMM (AS17858) | 1 | 0.0% | 1 | 1 | `49.173.0.0/16` |
| MTS PJSC (AS8359) | 1 | 0.0% | 1 | 1 | `5.144.0.0/16` |
| GHOSTnet GmbH (AS12586) | 1 | 0.0% | 1 | 1 | `5.231.0.0/16` |
| Mediacom Communications Corp (AS30036) | 1 | 0.0% | 1 | 1 | `50.82.0.0/16` |
| Saudi Telecom Company JSC (AS39891) | 1 | 0.0% | 1 | 1 | `51.235.0.0/16` |
| Dobson Technologies - Transport and Telecom Solutions, LLC (AS400662) | 1 | 0.0% | 1 | 1 | `57.138.0.0/16` |
| SK Broadband Co Ltd (AS9318) | 1 | 0.0% | 1 | 1 | `58.127.0.0/16` |
| China Telecom (Group) (AS4812) | 1 | 0.0% | 1 | 1 | `58.38.0.0/16` |
| Companhia de Telecomunicacoes de Macau SARL (AS4609) | 1 | 0.0% | 1 | 1 | `60.246.0.0/16` |
| I.Q Online for Internet Services and Communications LLC (AS62419) | 1 | 0.0% | 1 | 1 | `62.201.0.0/16` |
| LREMC Technologies, L.L.C. (AS33574) | 1 | 0.0% | 1 | 1 | `64.255.0.0/16` |
| Ting Fiber Inc. (AS32133) | 1 | 0.0% | 1 | 1 | `64.99.0.0/16` |
| Brandenburg Telephone Company (AS26727) | 1 | 0.0% | 1 | 1 | `66.23.0.0/16` |
| EPB Fiber Optics (AS26827) | 1 | 0.0% | 1 | 1 | `66.85.0.0/16` |
| Shaw Communications (AS6327) | 1 | 0.0% | 1 | 1 | `68.146.0.0/16` |
| JACKSON ENERGY AUTHORITY (AS53435) | 1 | 0.0% | 1 | 1 | `69.167.0.0/16` |
| WideOpenWest Finance LLC (AS12083) | 1 | 0.0% | 1 | 1 | `69.73.0.0/16` |
| Focus Broadband (AS33749) | 1 | 0.0% | 1 | 1 | `70.40.0.0/16` |
| Cogeco Connexion Inc. (AS7992) | 1 | 0.0% | 1 | 1 | `72.38.0.0/16` |
| Hurricane Electric LLC (AS6939) | 1 | 0.0% | 1 | 1 | `74.82.0.0/16` |
| Abissnet sh.a. (AS35047) | 1 | 0.0% | 1 | 1 | `80.91.0.0/16` |
| Etihad Salam Telecom CJSC (AS35753) | 1 | 0.0% | 1 | 1 | `82.167.0.0/16` |
| T-Mobile Austria GmbH (AS8412) | 1 | 0.0% | 1 | 1 | `84.113.0.0/16` |
| TTNET LLC (AS213670) | 1 | 0.0% | 1 | 1 | `85.132.0.0/16` |
| Societe Francaise Du Radiotelephone - SFR SA (AS15557) | 1 | 0.0% | 1 | 1 | `86.74.0.0/16` |
| Aire Networks Del Mediterraneo Sl Unipersonal (AS29119) | 1 | 0.0% | 1 | 1 | `88.148.0.0/16` |
| Free SAS (AS12322) | 1 | 0.0% | 1 | 1 | `88.189.0.0/16` |
| Davydov Vladimir Dmitrievich (AS44533) | 1 | 0.0% | 1 | 1 | `89.251.0.0/16` |
| Charter Communications Inc (AS7843) | 1 | 0.0% | 1 | 1 | `9.236.0.0/16` |
| Nikita Sergienko (AS35381) | 1 | 0.0% | 1 | 1 | `91.207.0.0/16` |
| Global Technologies of Ukraine LLC (AS61163) | 1 | 0.0% | 1 | 1 | `91.236.0.0/16` |
| Mobile Communication Company of Iran PLC (AS197207) | 1 | 0.0% | 1 | 1 | `91.251.0.0/16` |
| JSC Ufanet (AS41704) | 1 | 0.0% | 1 | 1 | `94.41.0.0/16` |
| Global Network Management Inc (AS42065) | 1 | 0.0% | 1 | 1 | `95.161.0.0/16` |
| Awaser Oman LLC (AS204170) | 1 | 0.0% | 1 | 1 | `96.9.0.0/16` |

## Non-bot fingerprints (top 15 by hits)

Same user-agent hash across many ranges usually means one operator or toolkit.

| User agent | Hits | IPs | /16s | Owners | Mode | Requests |
| --- | ---: | ---: | ---: | --- | --- | --- |
| `Chrome 153 / Linux` | 1,504,302 | 10626 | 172 | Amazon.com, Inc. (AS16509), B2 Net Solutions Inc. (AS55286), | link-follower | learn, changelog, platform |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWeb` | 300,465 | 5635 | 39 | Alexhost S.r.l. (AS200019), Amazon.com, Inc. (AS16509), Chin | direct fetch | env / secrets, config / framework dirs |
| `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko;` | 148,009 | 97 | 1 | Google LLC (AS396982) | direct fetch | learn, robots.txt, docs |
| `Safari 17 / Macintosh` | 100,337 | 5895 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Chrome 120 / Windows NT 10` | 100,249 | 5979 | 74 | 1&1 Versatel GmbH (AS8881), Akamai Connected Cloud (AS63949) | direct fetch | wordpress, php shells / probes |
| `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:109.0) ` | 100,121 | 5934 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Mozilla/5.0 (Macintosh; U; PPC Mac OS X Mach-O; en` | 99,927 | 5907 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Mozilla/5.0 (X11; U; Linux i686; en-US; rv:1.4) Ge` | 99,493 | 5920 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Mozilla/5.0 (compatible; Konqueror/3; Linux)` | 99,401 | 5919 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Firefox 121 / Windows NT 10` | 99,387 | 5934 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Mozilla/5.0 (Windows; U; Windows NT 5.0; en-US; rv` | 99,166 | 5924 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Firefox 121 / Macintosh` | 98,830 | 5904 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `Chrome 120 / Windows NT 10` | 98,455 | 5938 | 18 | Cogent Communications, LLC (AS174), ColoUp (AS19084), Coloca | direct fetch | robots.txt |
| `python-requests/2.34.2` | 88,539 | 5776 | 48 | Amazon.com, Inc. (AS14618), Amazon.com, Inc. (AS16509), Coge | direct fetch | security.txt, ads.txt, app-ads.txt |
| `facebookexternalhit/1.1 (+http://www.facebook.com/` | 56,725 | 584 | 3 | Facebook, Inc. (AS32934) | direct fetch | robots.txt |

## What the probes ask for

| Category | Requests |  |
| --- | ---: | --- |
| wordpress | 1,726 | `████████████████████` |
| env / secrets | 1,702 | `████████████████████` |
| config / framework dirs | 856 | `██████████` |
| php shells / probes | 461 | `█████` |
| version control / CI | 265 | `███` |
| backups / db dumps | 185 | `██` |
| actuator / swagger | 160 | `██` |

Most requested paths: `wp-includes` (1053), `.env` (212), `wp-admin` (195), `wp-content` (176), `.git` (158), `app` (147), `config` (138), `actuator` (121), `admin` (97), `xmlrpc.php` (97), `backend` (86), `wp-login.php` (84)

## Notes

- Totals use each group's own hit counter; per-IP counters in the logs are rolling-window values and undercount heavy hitters.
- Owners come from the MaxMind GeoLite2-ASN database (majority ASN of the IPs seen in each /16).
- Bot IPs were checked against the vendors' published range files. Bots without a file are unchecked.
- User agents can be spoofed; vendor tokens are only trustworthy when the IP range matches the vendor.
