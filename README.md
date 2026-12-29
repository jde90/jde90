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
| Screen time (Mac) | 7.9h | 98.5h | 194.7h | ~1887h* |
| Input activity (Mac) | 0.9h | 6.2h | 102.9h | ~1358h* |
| Interactive human attention | 5.2h | 17.3h | 114.9h | 646.3h |
| Interactive AI generation | 4.0h | 25.7h | 190.6h | 1028.5h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 1.4h | 4.7h | 48.3h | 280.4h |
| Additive observed work | 10.6h | 47.7h | 353.8h | 1,955.8h |
| Interactive sessions | 124 | 708 | 5,883 | 7,790 |
| Worker sessions | 16 | 212 | 954 | 5,565 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 187 days of local assistant session history (not extrapolated)._

_Assistant session sources: Antigravity CLI (agy), Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-6 | 2,253 | 10K | 1.3M | 300.6M | 31.2M | 90.6% | 40 | 9.1h |
| claude-opus-5-6 | 1,875 | 5K | 3.3M | 146.7M | 89.7M | 62.1% | 389 | 11.0h |
| claude-opus-5 | 547 | 1K | 189K | 34.4M | 1.9M | 94.5% | 27 | 3.7h |
| gemini-4-neon | 409 | 11.1M | 3.7M | 2.9M | 0 | 20.9% | 307 | 0.4h |
| claude-sonnet-5-5 | 339 | 986 | 127K | 21.3M | 6.5M | 76.5% | 153 | 1.2h |
| gemini-4-hydrogen | 140 | 460K | 96K | 808K | 0 | 63.7% | 29 | 0.2h |
| claude-fable-5-2 | 53 | 110 | 18K | 7.6M | 435K | 94.6% | 1 | 4.7h |
| claude-opus-5-5 | 28 | 64 | 8K | 3.5M | 456K | 88.5% | 1 | 0.3h |
| gemini-4-carbon | 24 | 429K | 421K | 90K | 0 | 17.4% | 24 | 0.0h |
| claude-sonnet-5 | 7 | 14 | 17K | 406K | 118K | 77.4% | 2 | 0.0h |
| gpt-5.6-luna | 2 | 112K | 2K | 0 | 0 | 0.0% | 2 | 0.0h |
| **Total** | **5,677** | **12.1M** | **9.3M** | **518.6M** | **130.5M** | **78.4%** | **969** | **30.6h** |

_670.7M total tokens processed. 78.4% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 25,571 | 57K | 11.4M | 3,072.0M | 292.5M | 91.3% | 4,970 | 139.1h |
| claude-opus-5 | 10,752 | 21K | 3.3M | 904.1M | 53.7M | 94.4% | 781 | 53.4h |
| claude-sonnet-5-6 | 2,271 | 10K | 1.3M | 302.8M | 31.3M | 90.6% | 41 | 9.1h |
| claude-opus-5-6 | 1,875 | 5K | 3.3M | 146.7M | 89.7M | 62.1% | 389 | 11.0h |
| claude-opus-5-5 | 1,826 | 3K | 846K | 280.1M | 10.2M | 96.5% | 12 | 7.3h |
| gpt-5.6-luna | 1,568 | 19.7M | 1.6M | 60.7M | 0 | 75.4% | 65 | 16.1h |
| gpt-6.2-sol | 1,397 | 34.9M | 342K | 57.8M | 0 | 62.3% | 173 | 6.1h |
| claude-haiku-5-5 | 1,168 | 2K | 1.4M | 49.6M | 10.7M | 82.2% | 142 | 0.7h |
| gpt-5.6-terra | 852 | 5.6M | 284K | 50.3M | 59K | 89.8% | 65 | 4.6h |
| gemini-4-neon | 409 | 11.1M | 3.7M | 2.9M | 0 | 20.9% | 307 | 0.4h |
| gpt-6.1-terra | 319 | 1.3M | 45K | 46.9M | 0 | 97.1% | 3 | 1.6h |
| deepseek-v4.1-flash-free | 295 | 2.5M | 67K | 34.4M | 0 | 93.1% | 4 | 0.9h |
| claude-sonnet-5 | 189 | 378 | 264K | 12.4M | 1.4M | 89.7% | 24 | 0.4h |
| nemotron-3.5-super-vl-free | 169 | 713K | 64K | 15.9M | 0 | 95.7% | 2 | 0.3h |
| gemini-4-hydrogen | 140 | 460K | 96K | 808K | 0 | 63.7% | 29 | 0.2h |
| claude-fable-5-2 | 63 | 140 | 22K | 9.1M | 1.0M | 89.3% | 3 | 4.7h |
| gemini-4-carbon | 24 | 429K | 421K | 90K | 0 | 17.4% | 24 | 0.0h |
| nemotron-3.5-lightning-free | 10 | 84K | 1K | 276K | 0 | 76.6% | 1 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **48,902** | **77.2M** | **28.7M** | **5,047.7M** | **490.9M** | **89.9%** | **6,793** | **256.1h** |

_5,644.8M total tokens processed. 89.9% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 76,337 | 152K | 26.3M | 13,685.0M | 565.7M | 96.0% | 3,271 | 314.3h |
| claude-sonnet-5-5 | 39,861 | 95K | 19.3M | 5,664.9M | 470.2M | 92.3% | 5,214 | 197.3h |
| claude-sonnet-5 | 33,063 | 67K | 16.2M | 11,528.5M | 469.2M | 96.1% | 321 | 152.6h |
| claude-opus-5-5 | 16,551 | 39K | 7.0M | 3,279.7M | 125.2M | 96.3% | 80 | 80.7h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,102 | 115.3M | 11.8M | 232.4M | 0 | 66.8% | 887 | 79.4h |
| big-pickle | 10,424 | 52.5M | 4.0M | 1,024.3M | 0 | 95.1% | 149 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,740 | 54.2M | 1.6M | 431.3M | 59K | 88.8% | 504 | 30.8h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| claude-sonnet-5-6 | 2,271 | 10K | 1.3M | 302.8M | 31.3M | 90.6% | 41 | 9.1h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| claude-opus-5-6 | 1,875 | 5K | 3.3M | 146.7M | 89.7M | 62.1% | 389 | 11.0h |
| claude-fable-5-2 | 1,715 | 3K | 1.0M | 294.1M | 19.2M | 93.9% | 16 | 18.3h |
| claude-haiku-5-5 | 1,568 | 3K | 1.6M | 82.7M | 12.1M | 87.2% | 169 | 0.8h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| deepseek-v4.1-flash-free | 767 | 6.1M | 191K | 105.4M | 0 | 94.5% | 15 | 2.1h |
| gemini-4-neon | 409 | 11.1M | 3.7M | 2.9M | 0 | 20.9% | 307 | 0.4h |
| claude-sonnet-4-6 | 360 | 468 | 254K | 62.6M | 3.4M | 94.8% | 3 | 1.8h |
| gpt-6.1-terra | 343 | 1.4M | 48K | 48.3M | 0 | 97.1% | 4 | 1.6h |
| claude-opus-4-6 | 255 | 305 | 160K | 51.4M | 2.5M | 95.3% | 2 | 1.6h |
| muse-spark-1.2-contributor-free | 228 | 1.7M | 47K | 59.0M | 0 | 97.1% | 1 | 0.5h |
| deepseek-v4-pro | 211 | 951K | 81K | 41.3M | 0 | 97.8% | 3 | 0.8h |
| gpt-6-astra | 210 | 1.5M | 68K | 23.9M | 0 | 94.0% | 5 | 1.3h |
| claude-fable-5 | 187 | 374 | 159K | 32.6M | 2.8M | 91.9% | 6 | 1.2h |
| nemotron-3.5-super-vl-free | 186 | 926K | 66K | 18.8M | 0 | 95.3% | 3 | 0.4h |
| gemini-4-hydrogen | 140 | 460K | 96K | 808K | 0 | 63.7% | 29 | 0.2h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3-ultra-free | 109 | 3.0M | 8K | 9.3M | 0 | 75.6% | 5 | 0.8h |
| longcat-2.5-preview-free | 102 | 149K | 9K | 12.3M | 0 | 98.8% | 1 | 0.3h |
| deepseek-v4-flash | 71 | 178K | 26K | 13.5M | 0 | 98.7% | 1 | 0.1h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 42 | 1.0M | 14K | 2.1M | 0 | 66.3% | 8 | 0.3h |
| muse-spark-1.3-contributor-free | 27 | 114K | 4K | 2.2M | 0 | 95.1% | 2 | 0.0h |
| gemini-4-carbon | 24 | 429K | 421K | 90K | 0 | 17.4% | 24 | 0.0h |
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
| **Total** | **239,873** | **418.0M** | **113.0M** | **41,535.7M** | **1,890.7M** | **94.7%** | **11,997** | **1,155.2h** |

_43,957.5M total tokens processed. 94.7% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 30,352 | 3,926.3M | 220,561 | 42,179.0M | 6,304 |
| OpenCode 2 | 10,770 | 1,292.8M | 10,770 | 1,292.8M | 690 |
| Claude Code | 7,207 | 405.4M | 7,969 | 465.3M | 4,643 |
| Antigravity CLI (agy) | 573 | 20.2M | 573 | 20.2M | 360 |
| **Total** | **48,902** | **5,644.8M** | **239,873** | **43,957.5M** | **11,997** |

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
_Stats auto-updated 2026-12-29 19:01 UTC by [aidevops](https://aidevops.sh) pulse._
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
