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
| Screen time (Mac) | unavailable | unavailable | 108.7h | ~1768h* |
| Input activity (Mac) | 4.8h | 49.5h | 131.3h | ~1677h* |
| Interactive human attention | 4.5h | 51.7h | 128.9h | 580.5h |
| Interactive AI generation | 7.3h | 77.1h | 198.0h | 920.0h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 2.0h | 15.7h | 66.3h | 250.3h |
| Additive observed work | 13.8h | 144.5h | 393.2h | 1,751.4h |
| Interactive sessions | 44 | 211 | 1,611 | 2,269 |
| Worker sessions | 67 | 318 | 1,158 | 4,969 |

_Screen time from screen-time-history:daily-observations; collection status: stale, unavailable (pmset-failed:TimeoutExpired). *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 167 days of local assistant session history (not extrapolated)._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 20,063 | 50K | 9.8M | 3,211.3M | 208.5M | 93.9% | 284 | 107.0h |
| claude-opus-5 | 17,236 | 34K | 4.7M | 2,201.3M | 108.4M | 95.3% | 1,106 | 67.3h |
| gpt-5.6-luna | 4,306 | 37.8M | 5.4M | 68.9M | 0 | 64.5% | 114 | 48.3h |
| claude-opus-5-5 | 3,865 | 8K | 1.7M | 658.6M | 28.2M | 95.9% | 22 | 13.9h |
| gpt-6.2-sol | 1,792 | 44.4M | 428K | 135.1M | 0 | 75.2% | 132 | 7.1h |
| gpt-5.6-terra | 1,773 | 15.3M | 400K | 132.5M | 0 | 89.6% | 145 | 7.7h |
| claude-fable-5-2 | 1,662 | 3K | 1.0M | 286.5M | 18.8M | 93.8% | 15 | 13.6h |
| deepseek-v4.1-flash-free | 386 | 3.2M | 108K | 60.2M | 0 | 94.9% | 8 | 1.0h |
| gpt-6.1-terra | 316 | 1.3M | 44K | 46.8M | 0 | 97.2% | 2 | 1.6h |
| nemotron-3.5-super-vl-free | 185 | 926K | 66K | 18.8M | 0 | 95.3% | 2 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3.5-lightning-free | 13 | 149K | 2K | 364K | 0 | 70.9% | 2 | 0.0h |
| glm-5.3-flash-free | 12 | 97K | 571 | 439K | 0 | 81.8% | 1 | 0.0h |
| big-pickle | 11 | 406K | 1K | 1.0M | 0 | 71.9% | 2 | 0.0h |
| gpt-6.1-sol | 10 | 180K | 1K | 1.1M | 0 | 86.4% | 2 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **51,744** | **106.8M** | **23.9M** | **6,833.2M** | **364.0M** | **93.6%** | **1,606** | **268.6h** |

_7,328.0M total tokens processed. 93.6% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 71,490 | 143K | 24.7M | 13,400.0M | 545.8M | 96.1% | 2,896 | 286.2h |
| claude-sonnet-5 | 32,839 | 67K | 15.8M | 11,513.9M | 467.5M | 96.1% | 292 | 152.1h |
| claude-sonnet-5-5 | 27,159 | 67K | 12.6M | 4,601.0M | 283.9M | 94.2% | 350 | 133.1h |
| claude-opus-5-5 | 16,131 | 38K | 6.9M | 3,222.6M | 121.8M | 96.4% | 73 | 78.4h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,054 | 112.8M | 11.7M | 232.4M | 0 | 67.3% | 869 | 78.4h |
| big-pickle | 10,424 | 52.5M | 4.0M | 1,024.3M | 0 | 95.1% | 149 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,323 | 51.6M | 1.4M | 404.7M | 0 | 88.7% | 474 | 27.8h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| gpt-6.2-sol | 1,792 | 44.4M | 428K | 135.1M | 0 | 75.2% | 132 | 7.1h |
| claude-fable-5-2 | 1,662 | 3K | 1.0M | 286.5M | 18.8M | 93.8% | 15 | 13.6h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| deepseek-v4.1-flash-free | 536 | 4.9M | 138K | 80.2M | 0 | 94.2% | 13 | 1.4h |
| claude-sonnet-4-6 | 360 | 468 | 254K | 62.6M | 3.4M | 94.8% | 3 | 1.8h |
| gpt-6.1-terra | 340 | 1.4M | 48K | 48.2M | 0 | 97.1% | 3 | 1.6h |
| claude-opus-4-6 | 255 | 305 | 160K | 51.4M | 2.5M | 95.3% | 2 | 1.6h |
| muse-spark-1.2-contributor-free | 228 | 1.7M | 47K | 59.0M | 0 | 97.1% | 1 | 0.5h |
| deepseek-v4-pro | 211 | 951K | 81K | 41.3M | 0 | 97.8% | 3 | 0.8h |
| gpt-6-astra | 210 | 1.5M | 68K | 23.9M | 0 | 94.0% | 5 | 1.3h |
| claude-fable-5 | 187 | 374 | 159K | 32.6M | 2.8M | 91.9% | 6 | 1.2h |
| nemotron-3.5-super-vl-free | 185 | 926K | 66K | 18.8M | 0 | 95.3% | 2 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3-ultra-free | 109 | 3.0M | 8K | 9.3M | 0 | 75.6% | 5 | 0.8h |
| longcat-2.5-preview-free | 102 | 149K | 9K | 12.3M | 0 | 98.8% | 1 | 0.3h |
| deepseek-v4-flash | 71 | 178K | 26K | 13.5M | 0 | 98.7% | 1 | 0.1h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 42 | 1.0M | 14K | 2.1M | 0 | 66.3% | 8 | 0.3h |
| muse-spark-1.3-contributor-free | 27 | 114K | 4K | 2.2M | 0 | 95.1% | 2 | 0.0h |
| glm-5.3-flash-free | 20 | 250K | 913 | 1.4M | 0 | 85.4% | 2 | 0.0h |
| claude-haiku-5-5 | 9 | 20 | 1K | 551K | 72K | 88.3% | 1 | 0.0h |
| claude-haiku-4-5 | 5 | 17 | 1K | 103K | 415K | 20.0% | 4 | 0.0h |
| mimo-v2.5-free | 5 | 454K | 3K | 16K | 0 | 3.5% | 5 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| qwen2.5:14b-instruct-q4_K_M | 3 | 6K | 408 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-5.6-fast | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| pool-account-management | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.1h |
| claude-opus-4-8-fast | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **214,395** | **393.3M** | **93.1M** | **39,516.4M** | **1,545.7M** | **95.3%** | **5,827** | **1,028.3h** |

_41,548.6M total tokens processed. 95.3% cache hit rate._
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
_Stats auto-updated 2026-12-10 00:12 UTC by [aidevops](https://aidevops.sh) pulse._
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
