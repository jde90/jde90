# jde90

<!-- aidevops:badges:start -->
<!-- managed by aidevops badges; edit the template, not this block -->

[![Lines of code](docs/metrics/badges/loc.svg)](docs/metrics/repo-metrics.md)
[![Dependencies](docs/metrics/badges/dependencies.svg)](docs/metrics/repo-metrics.md)

[![Languages by lines of code](docs/metrics/badges/languages.svg)](docs/metrics/repo-metrics.md)
<!-- aidevops:badges:end -->

![HTML](https://img.shields.io/badge/-HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
> Shipping with AI agents around the clock -- human hours for thinking, machine hours for doing.
>
> Stats auto-updated by [aidevops](https://aidevops.sh).

<!-- STATS-START -->
## Work with AI

| Metric | Yesterday | Prior 7 Days | Prior 28 Days | Prior 365 Days |
| --- | ---: | ---: | ---: | ---: |
| Screen time (Mac) | 24h | 118.3h | 212.4h | ~1926h* |
| Input activity (Mac) | 0.3h | 5.3h | 99.2h | ~1333h* |
| Interactive human attention | 5.0h | 22.0h | 117.9h | 651.3h |
| Interactive AI generation | 5.5h | 30.1h | 189.2h | 1033.7h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 1.5h | 6.0h | 47.3h | 281.9h |
| Additive observed work | 12.0h | 58.1h | 354.4h | 1,967.5h |
| Interactive sessions | 183 | 872 | 5,805 | 7,938 |
| Worker sessions | 24 | 211 | 936 | 5,588 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 188 days of local assistant session history (not extrapolated)._

_Assistant session sources: Antigravity CLI (agy), Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-6 | 2,662 | 17K | 1.5M | 342.5M | 36.1M | 90.4% | 57 | 11.2h |
| claude-opus-5-6 | 2,153 | 7K | 3.8M | 166.7M | 106.5M | 61.0% | 453 | 12.5h |
| claude-opus-5 | 537 | 1K | 185K | 33.2M | 1.9M | 94.3% | 26 | 3.6h |
| gemini-4-neon | 518 | 14.3M | 4.6M | 3.5M | 0 | 20.0% | 388 | 0.6h |
| claude-sonnet-5-5 | 311 | 914 | 121K | 19.0M | 5.8M | 76.6% | 144 | 1.1h |
| gemini-4-hydrogen | 181 | 595K | 136K | 1.1M | 0 | 66.6% | 36 | 0.2h |
| claude-fable-5-2 | 53 | 110 | 18K | 7.6M | 435K | 94.6% | 1 | 4.7h |
| claude-opus-5-5 | 28 | 64 | 8K | 3.5M | 456K | 88.5% | 1 | 0.3h |
| gemini-4-carbon | 28 | 518K | 517K | 90K | 0 | 14.9% | 28 | 0.0h |
| claude-sonnet-5 | 2 | 4 | 6K | 85K | 57K | 59.8% | 1 | 0.0h |
| gpt-5.6-luna | 2 | 112K | 2K | 0 | 0 | 0.0% | 2 | 0.0h |
| **Total** | **6,475** | **15.6M** | **11.0M** | **577.6M** | **151.5M** | **77.6%** | **1,132** | **34.2h** |

_755.9M total tokens processed. 77.6% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 24,613 | 54K | 10.8M | 2,927.0M | 276.5M | 91.4% | 4,934 | 133.8h |
| claude-opus-5 | 10,171 | 20K | 3.1M | 775.5M | 47.1M | 94.3% | 742 | 51.5h |
| claude-sonnet-5-6 | 2,698 | 17K | 1.5M | 345.7M | 36.4M | 90.4% | 60 | 11.3h |
| claude-opus-5-6 | 2,153 | 7K | 3.8M | 166.7M | 106.5M | 61.0% | 453 | 12.5h |
| claude-opus-5-5 | 1,826 | 3K | 846K | 280.1M | 10.2M | 96.5% | 12 | 7.3h |
| gpt-6.2-sol | 1,349 | 33.8M | 330K | 53.6M | 0 | 61.3% | 172 | 5.9h |
| gpt-5.6-luna | 1,319 | 18.2M | 1.2M | 60.6M | 0 | 76.9% | 62 | 12.9h |
| gpt-5.6-terra | 745 | 5.1M | 263K | 38.1M | 59K | 88.1% | 61 | 4.1h |
| claude-haiku-5-5 | 731 | 1K | 1.2M | 9.9M | 10.0M | 49.6% | 138 | 0.6h |
| gemini-4-neon | 518 | 14.3M | 4.6M | 3.5M | 0 | 20.0% | 388 | 0.6h |
| deepseek-v4.1-flash-free | 295 | 2.5M | 67K | 34.4M | 0 | 93.1% | 4 | 0.9h |
| claude-sonnet-5 | 187 | 374 | 258K | 12.3M | 1.3M | 89.9% | 23 | 0.3h |
| gemini-4-hydrogen | 181 | 595K | 136K | 1.1M | 0 | 66.6% | 36 | 0.2h |
| nemotron-3.5-super-vl-free | 169 | 713K | 64K | 15.9M | 0 | 95.7% | 2 | 0.3h |
| gpt-6.1-terra | 118 | 1.0M | 13K | 16.8M | 0 | 94.2% | 3 | 0.6h |
| claude-fable-5-2 | 63 | 140 | 22K | 9.1M | 1.0M | 89.3% | 3 | 4.7h |
| gemini-4-carbon | 28 | 518K | 517K | 90K | 0 | 14.9% | 28 | 0.0h |
| nemotron-3.5-lightning-free | 10 | 84K | 1K | 276K | 0 | 76.6% | 1 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **47,178** | **77.2M** | **29.2M** | **4,751.8M** | **489.6M** | **89.3%** | **6,896** | **247.7h** |

_5,347.9M total tokens processed. 89.3% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 76,386 | 152K | 26.3M | 13,688.3M | 565.9M | 96.0% | 3,273 | 314.5h |
| claude-sonnet-5-5 | 39,819 | 95K | 19.3M | 5,661.3M | 470.0M | 92.3% | 5,212 | 197.3h |
| claude-sonnet-5 | 33,032 | 67K | 16.1M | 11,526.6M | 469.0M | 96.1% | 317 | 152.5h |
| claude-opus-5-5 | 16,551 | 39K | 7.0M | 3,279.7M | 125.2M | 96.3% | 80 | 80.7h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,102 | 115.3M | 11.8M | 232.4M | 0 | 66.8% | 887 | 79.4h |
| big-pickle | 10,424 | 52.5M | 4.0M | 1,024.3M | 0 | 95.1% | 149 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,740 | 54.2M | 1.6M | 431.3M | 59K | 88.8% | 504 | 30.8h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| claude-sonnet-5-6 | 2,698 | 17K | 1.5M | 345.7M | 36.4M | 90.4% | 60 | 11.3h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| claude-opus-5-6 | 2,153 | 7K | 3.8M | 166.7M | 106.5M | 61.0% | 453 | 12.5h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| claude-fable-5-2 | 1,715 | 3K | 1.0M | 294.1M | 19.2M | 93.9% | 16 | 18.3h |
| claude-haiku-5-5 | 1,466 | 2K | 1.5M | 75.5M | 11.3M | 86.9% | 146 | 0.8h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| deepseek-v4.1-flash-free | 767 | 6.1M | 191K | 105.4M | 0 | 94.5% | 15 | 2.1h |
| gemini-4-neon | 518 | 14.3M | 4.6M | 3.5M | 0 | 20.0% | 388 | 0.6h |
| claude-sonnet-4-6 | 360 | 468 | 254K | 62.6M | 3.4M | 94.8% | 3 | 1.8h |
| gpt-6.1-terra | 343 | 1.4M | 48K | 48.3M | 0 | 97.1% | 4 | 1.6h |
| claude-opus-4-6 | 255 | 305 | 160K | 51.4M | 2.5M | 95.3% | 2 | 1.6h |
| muse-spark-1.2-contributor-free | 228 | 1.7M | 47K | 59.0M | 0 | 97.1% | 1 | 0.5h |
| deepseek-v4-pro | 211 | 951K | 81K | 41.3M | 0 | 97.8% | 3 | 0.8h |
| gpt-6-astra | 210 | 1.5M | 68K | 23.9M | 0 | 94.0% | 5 | 1.3h |
| claude-fable-5 | 187 | 374 | 159K | 32.6M | 2.8M | 91.9% | 6 | 1.2h |
| nemotron-3.5-super-vl-free | 186 | 926K | 66K | 18.8M | 0 | 95.3% | 3 | 0.4h |
| gemini-4-hydrogen | 181 | 595K | 136K | 1.1M | 0 | 66.6% | 36 | 0.2h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3-ultra-free | 109 | 3.0M | 8K | 9.3M | 0 | 75.6% | 5 | 0.8h |
| longcat-2.5-preview-free | 102 | 149K | 9K | 12.3M | 0 | 98.8% | 1 | 0.3h |
| deepseek-v4-flash | 71 | 178K | 26K | 13.5M | 0 | 98.7% | 1 | 0.1h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 42 | 1.0M | 14K | 2.1M | 0 | 66.3% | 8 | 0.3h |
| gemini-4-carbon | 28 | 518K | 517K | 90K | 0 | 14.9% | 28 | 0.0h |
| muse-spark-1.3-contributor-free | 27 | 114K | 4K | 2.2M | 0 | 95.1% | 2 | 0.0h |
| glm-5.3-flash-free | 20 | 250K | 913 | 1.4M | 0 | 85.4% | 2 | 0.0h |
| claude-haiku-4-5 | 5 | 17 | 1K | 103K | 415K | 20.0% | 4 | 0.0h |
| mimo-v2.5-free | 5 | 454K | 3K | 16K | 0 | 3.5% | 5 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| qwen2.5:14b-instruct-q4_K_M | 3 | 6K | 408 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-5.6-fast | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| pool-account-management | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.1h |
| claude-opus-4-8-fast | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **240,606** | **421.4M** | **114.7M** | **41,590.1M** | **1,911.6M** | **94.7%** | **12,145** | **1,159.1h** |

_44,037.9M total tokens processed. 94.7% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 28,627 | 3,616.6M | 220,617 | 42,182.7M | 6,307 |
| OpenCode 2 | 11,460 | 1,377.6M | 11,460 | 1,377.6M | 764 |
| Claude Code | 6,364 | 327.9M | 7,802 | 451.7M | 4,622 |
| Antigravity CLI (agy) | 727 | 25.6M | 727 | 25.6M | 452 |
| **Total** | **47,178** | **5,347.9M** | **240,606** | **44,037.9M** | **12,145** |

_Counts combine local harness logs across installed coding assistants (OpenCode, OpenCode 2, Antigravity, agy, Claude Code, Codex, Amp, Hermes, Pi, Gemini CLI). Terminal multiplexers such as Herdr attribute usage to each underlying harness without double-counting._
<!-- STATS-END -->

<!-- PROJECTS-START -->
<!-- PROJECTS-END -->

<!-- CONTRIBUTIONS-START -->
## Contributions

- **[aidevops](https://github.com/marcusquinn/aidevops)** -- Vibe-Coding is easy. DevOps is hard. OpenCode & Git token-efficient AI agent automation for your app, business, and personal development. Opinionated tools, services, CLI & API stack for speed, security, and 24/7 results. Open-source first. SOTA everything. Try on your repos for money-making magic.
<!-- CONTRIBUTIONS-END -->

## Connect

[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/jde90)
---

<!-- UPDATED-START -->
_Stats auto-updated 2026-12-30 16:05 UTC by [aidevops](https://aidevops.sh) pulse._
<!-- UPDATED-END -->

<!-- TOTAL-CONTRIBUTIONS-START -->
<div align="center">
  <a href="https://commit-history.com/jde90?metric=total" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/contributions/total-dark.svg" />
      <img alt="jde90's cumulative total GitHub contributions" src="assets/contributions/total-light.svg" width="960" />
    </picture>
  </a>
</div>

[Verify on commit-history.com](https://commit-history.com/jde90?metric=total) · [Chart data](assets/contributions/total.json)

Includes commits, issues, pull requests, reviews, repositories, and restricted contributions. Refreshed daily through the prior UTC day; commit-history.com may use a different refresh cutoff. GitHub controls link navigation—Ctrl/Cmd-click opens verification in a new tab.
<!-- TOTAL-CONTRIBUTIONS-END -->
