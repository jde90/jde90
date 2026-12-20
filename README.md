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
| Screen time (Mac) | 5.6h | 98.9h | 77h | ~1768h* |
| Input activity (Mac) | 3.5h | 23.2h | 146.4h | ~1606h* |
| Interactive human attention | 3.9h | 24.7h | 156.3h | 624.5h |
| Interactive AI generation | 8.3h | 40.7h | 259.7h | 1000.1h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 2.4h | 18.9h | 71.3h | 274.2h |
| Additive observed work | 14.6h | 84.3h | 487.3h | 1,899.5h |
| Interactive sessions | 35 | 2,512 | 6,346 | 7,069 |
| Worker sessions | 45 | 268 | 1,153 | 5,313 |

_Screen time from screen-time-history:daily-observations; collection status: ok, stale. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 177 days of local assistant session history (not extrapolated)._

_Assistant session sources: Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 4,968 | 10K | 2.2M | 409.9M | 77.1M | 84.2% | 2,330 | 26.2h |
| claude-opus-5 | 2,994 | 5K | 1.0M | 166.0M | 12.4M | 93.0% | 253 | 18.2h |
| gpt-5.6-terra | 372 | 1.7M | 220K | 24.1M | 59K | 93.1% | 20 | 2.9h |
| claude-opus-5-5 | 144 | 306 | 68K | 22.4M | 1.2M | 94.9% | 3 | 0.8h |
| deepseek-v4.1-flash-free | 55 | 497K | 13K | 3.8M | 0 | 88.5% | 2 | 0.1h |
| claude-sonnet-5 | 54 | 108 | 62K | 3.6M | 350K | 91.3% | 6 | 0.1h |
| gpt-6.2-sol | 42 | 955K | 9K | 736K | 0 | 43.5% | 5 | 0.1h |
| claude-haiku-5-5 | 23 | 46 | 19K | 120K | 178K | 40.2% | 4 | 0.0h |
| gpt-5.6-luna | 19 | 1.0M | 21K | 0 | 0 | 0.0% | 9 | 0.4h |
| nemotron-3.5-super-vl-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **8,672** | **4.2M** | **3.7M** | **630.8M** | **91.3M** | **86.8%** | **2,618** | **48.8h** |

_730.1M total tokens processed. 86.8% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 31,050 | 73K | 15.8M | 4,089.0M | 371.4M | 91.7% | 4,939 | 166.1h |
| claude-opus-5 | 16,474 | 32K | 4.9M | 2,027.9M | 100.9M | 95.3% | 1,121 | 70.5h |
| gpt-5.6-luna | 4,299 | 38.1M | 5.4M | 68.6M | 0 | 64.3% | 119 | 48.4h |
| claude-opus-5-5 | 3,226 | 7K | 1.4M | 554.2M | 24.4M | 95.8% | 22 | 12.6h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| gpt-5.6-terra | 1,838 | 15.4M | 546K | 135.8M | 59K | 89.7% | 140 | 8.9h |
| claude-haiku-5-5 | 1,664 | 3K | 1.6M | 91.4M | 12.3M | 88.1% | 169 | 0.8h |
| claude-fable-5-2 | 671 | 1K | 386K | 127.8M | 10.5M | 92.4% | 12 | 6.8h |
| deepseek-v4.1-flash-free | 437 | 3.6M | 120K | 63.9M | 0 | 94.5% | 9 | 1.1h |
| gpt-6.1-terra | 319 | 1.3M | 45K | 46.9M | 0 | 97.1% | 3 | 1.6h |
| claude-sonnet-5 | 211 | 422 | 288K | 13.4M | 1.5M | 89.7% | 27 | 0.4h |
| nemotron-3.5-super-vl-free | 186 | 926K | 66K | 18.8M | 0 | 95.3% | 3 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| big-pickle | 11 | 406K | 1K | 1.0M | 0 | 71.9% | 2 | 0.0h |
| nemotron-3.5-lightning-free | 10 | 84K | 1K | 276K | 0 | 76.6% | 1 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **62,556** | **113.5M** | **31.2M** | **7,387.7M** | **521.2M** | **92.1%** | **6,375** | **326.1h** |

_8,053.9M total tokens processed. 92.1% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 75,568 | 151K | 26.1M | 13,636.3M | 563.1M | 96.0% | 3,237 | 309.6h |
| claude-sonnet-5-5 | 39,094 | 93K | 19.0M | 5,607.7M | 458.7M | 92.4% | 5,019 | 195.0h |
| claude-sonnet-5 | 33,051 | 67K | 16.1M | 11,527.4M | 469.1M | 96.1% | 320 | 152.6h |
| claude-opus-5-5 | 16,523 | 39K | 7.0M | 3,276.2M | 124.7M | 96.3% | 79 | 80.4h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,092 | 115.0M | 11.8M | 232.4M | 0 | 66.9% | 885 | 79.2h |
| big-pickle | 10,424 | 52.5M | 4.0M | 1,024.3M | 0 | 95.1% | 149 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,740 | 54.2M | 1.6M | 431.3M | 59K | 88.8% | 504 | 30.8h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| claude-haiku-5-5 | 1,673 | 3K | 1.6M | 92.0M | 12.3M | 88.1% | 170 | 0.8h |
| claude-fable-5-2 | 1,662 | 3K | 1.0M | 286.5M | 18.8M | 93.8% | 15 | 13.6h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| deepseek-v4.1-flash-free | 591 | 5.4M | 151K | 84.0M | 0 | 93.9% | 15 | 1.5h |
| claude-sonnet-4-6 | 360 | 468 | 254K | 62.6M | 3.4M | 94.8% | 3 | 1.8h |
| gpt-6.1-terra | 343 | 1.4M | 48K | 48.3M | 0 | 97.1% | 4 | 1.6h |
| claude-opus-4-6 | 255 | 305 | 160K | 51.4M | 2.5M | 95.3% | 2 | 1.6h |
| muse-spark-1.2-contributor-free | 228 | 1.7M | 47K | 59.0M | 0 | 97.1% | 1 | 0.5h |
| deepseek-v4-pro | 211 | 951K | 81K | 41.3M | 0 | 97.8% | 3 | 0.8h |
| gpt-6-astra | 210 | 1.5M | 68K | 23.9M | 0 | 94.0% | 5 | 1.3h |
| claude-fable-5 | 187 | 374 | 159K | 32.6M | 2.8M | 91.9% | 6 | 1.2h |
| nemotron-3.5-super-vl-free | 186 | 926K | 66K | 18.8M | 0 | 95.3% | 3 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3-ultra-free | 109 | 3.0M | 8K | 9.3M | 0 | 75.6% | 5 | 0.8h |
| longcat-2.5-preview-free | 102 | 149K | 9K | 12.3M | 0 | 98.8% | 1 | 0.3h |
| deepseek-v4-flash | 71 | 178K | 26K | 13.5M | 0 | 98.7% | 1 | 0.1h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 42 | 1.0M | 14K | 2.1M | 0 | 66.3% | 8 | 0.3h |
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
| **Total** | **233,444** | **404.9M** | **103.4M** | **40,951.8M** | **1,754.7M** | **95%** | **10,982** | **1,121.8h** |

_43,215.0M total tokens processed. 95% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 53,240 | 7,508.1M | 224,125 | 42,669.1M | 6,258 |
| Claude Code | 7,902 | 460.8M | 7,905 | 461.0M | 4,648 |
| OpenCode 2 | 1,414 | 84.8M | 1,414 | 84.8M | 76 |
| **Total** | **62,556** | **8,053.9M** | **233,444** | **43,215.0M** | **10,982** |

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
_Stats auto-updated 2026-12-20 00:14 UTC by [aidevops](https://aidevops.sh) pulse._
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
