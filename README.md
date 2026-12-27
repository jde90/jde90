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
| Screen time (Mac) | 9.3h | 50.7h | 161.7h | ~1802h* |
| Input activity (Mac) | 1.2h | 8.5h | 116.8h | ~1427h* |
| Interactive human attention | 1.7h | 8.1h | 123.1h | 633.0h |
| Interactive AI generation | 1.0h | 11.8h | 221.4h | 1011.7h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 0.2h | 2.0h | 54.4h | 276.4h |
| Additive observed work | 2.9h | 21.8h | 398.9h | 1,921.7h |
| Interactive sessions | 17 | 89 | 6,049 | 7,130 |
| Worker sessions | 22 | 124 | 964 | 5,438 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 184 days of local assistant session history (not extrapolated)._

_Assistant session sources: Antigravity CLI (agy), Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-6 | 877 | 6K | 509K | 106.9M | 11.0M | 90.6% | 28 | 2.9h |
| claude-sonnet-5-5 | 658 | 1K | 268K | 52.8M | 10.1M | 83.9% | 180 | 2.0h |
| claude-opus-5 | 487 | 974 | 157K | 31.0M | 1.6M | 95.1% | 21 | 3.4h |
| claude-opus-5-6 | 469 | 1K | 880K | 40.8M | 16.4M | 71.3% | 72 | — |
| deepseek-v4.1-flash-free | 176 | 649K | 39K | 21.4M | 0 | 97.1% | 2 | 0.6h |
| gemini-4-neon | 69 | 2.7M | 1.1M | 179K | 0 | 6.2% | 69 | 0.0h |
| claude-fable-5-2 | 53 | 110 | 18K | 7.6M | 435K | 94.6% | 1 | 4.7h |
| claude-sonnet-5 | 34 | 68 | 42K | 2.5M | 254K | 90.9% | 4 | 0.0h |
| claude-opus-5-5 | 28 | 64 | 8K | 3.5M | 456K | 88.5% | 1 | 0.3h |
| gpt-5.6-luna | 10 | 369K | 7K | 0 | 0 | 0.0% | 6 | 0.1h |
| claude-haiku-5-5 | 8 | 16 | 3K | 27K | 46K | 37.0% | 1 | 0.0h |
| gemini-4-carbon | 5 | 89K | 62K | 17K | 0 | 16.4% | 5 | 0.0h |
| **Total** | **2,874** | **3.8M** | **3.1M** | **267.1M** | **40.5M** | **85.8%** | **376** | **—** |

_314.5M total tokens processed. 85.8% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 28,858 | 68K | 14.7M | 3,723.3M | 343.9M | 91.5% | 5,002 | 159.9h |
| claude-opus-5 | 12,752 | 25K | 3.9M | 1,528.6M | 74.6M | 95.3% | 867 | 58.8h |
| gpt-5.6-luna | 3,896 | 33.3M | 4.8M | 63.8M | 0 | 65.7% | 93 | 42.8h |
| claude-opus-5-5 | 2,023 | 4K | 925K | 323.8M | 12.8M | 96.2% | 17 | 8.2h |
| gpt-6.2-sol | 1,740 | 43.9M | 415K | 98.7M | 0 | 69.2% | 179 | 7.1h |
| claude-haiku-5-5 | 1,481 | 2K | 1.5M | 74.8M | 11.9M | 86.2% | 168 | 0.8h |
| gpt-5.6-terra | 1,172 | 10.7M | 335K | 90.7M | 59K | 89.4% | 95 | 5.6h |
| claude-sonnet-5-6 | 877 | 6K | 509K | 106.9M | 11.0M | 90.6% | 28 | 2.9h |
| claude-opus-5-6 | 469 | 1K | 880K | 40.8M | 16.4M | 71.3% | 72 | — |
| deepseek-v4.1-flash-free | 351 | 3.3M | 75K | 46.6M | 0 | 93.3% | 6 | 1.0h |
| gpt-6.1-terra | 319 | 1.3M | 45K | 46.9M | 0 | 97.1% | 3 | 1.6h |
| claude-sonnet-5 | 196 | 392 | 277K | 12.8M | 1.5M | 89.3% | 26 | 0.4h |
| nemotron-3.5-super-vl-free | 186 | 926K | 66K | 18.8M | 0 | 95.3% | 3 | 0.4h |
| claude-fable-5-2 | 69 | 164 | 24K | 10.3M | 1.4M | 88.1% | 4 | 4.7h |
| gemini-4-neon | 69 | 2.7M | 1.1M | 179K | 0 | 6.2% | 69 | 0.0h |
| nemotron-3.5-lightning-free | 10 | 84K | 1K | 276K | 0 | 76.6% | 1 | 0.0h |
| big-pickle | 5 | 129K | 418 | 511K | 0 | 79.8% | 1 | 0.0h |
| gemini-4-carbon | 5 | 89K | 62K | 17K | 0 | 16.4% | 5 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **54,482** | **96.7M** | **29.8M** | **6,188.6M** | **473.9M** | **91.6%** | **6,330** | **—** |

_6,789.2M total tokens processed. 91.6% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 76,055 | 152K | 26.2M | 13,667.4M | 564.8M | 96.0% | 3,258 | 313.0h |
| claude-sonnet-5-5 | 39,807 | 95K | 19.3M | 5,664.2M | 468.9M | 92.4% | 5,178 | 197.1h |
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
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| claude-fable-5-2 | 1,715 | 3K | 1.0M | 294.1M | 19.2M | 93.9% | 16 | 18.3h |
| claude-haiku-5-5 | 1,568 | 3K | 1.6M | 82.7M | 12.1M | 87.2% | 169 | 0.8h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| claude-sonnet-5-6 | 877 | 6K | 509K | 106.9M | 11.0M | 90.6% | 28 | 2.9h |
| deepseek-v4.1-flash-free | 767 | 6.1M | 191K | 105.4M | 0 | 94.5% | 15 | 2.1h |
| claude-opus-5-6 | 469 | 1K | 880K | 40.8M | 16.4M | 71.3% | 72 | — |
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
| gemini-4-neon | 69 | 2.7M | 1.1M | 179K | 0 | 6.2% | 69 | 0.0h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 42 | 1.0M | 14K | 2.1M | 0 | 66.3% | 8 | 0.3h |
| muse-spark-1.3-contributor-free | 27 | 114K | 4K | 2.2M | 0 | 95.1% | 2 | 0.0h |
| glm-5.3-flash-free | 20 | 250K | 913 | 1.4M | 0 | 85.4% | 2 | 0.0h |
| claude-haiku-4-5 | 5 | 17 | 1K | 103K | 415K | 20.0% | 4 | 0.0h |
| gemini-4-carbon | 5 | 89K | 62K | 17K | 0 | 16.4% | 5 | 0.0h |
| mimo-v2.5-free | 5 | 454K | 3K | 16K | 0 | 3.5% | 5 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| qwen2.5:14b-instruct-q4_K_M | 3 | 6K | 408 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-5.6-fast | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| pool-account-management | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.1h |
| claude-opus-4-8-fast | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **236,238** | **408.7M** | **106.5M** | **41,211.9M** | **1,794.9M** | **94.9%** | **11,332** | **—** |

_43,522.2M total tokens processed. 94.9% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 38,747 | 5,443.0M | 220,208 | 42,154.3M | 6,268 |
| OpenCode 2 | 7,987 | 898.2M | 7,987 | 898.2M | 347 |
| Claude Code | 7,674 | 443.7M | 7,969 | 465.3M | 4,643 |
| Antigravity CLI (agy) | 74 | 4.1M | 74 | 4.1M | 74 |
| **Total** | **54,482** | **6,789.2M** | **236,238** | **43,522.2M** | **11,332** |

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
_Stats auto-updated 2026-12-27 03:16 UTC by [aidevops](https://aidevops.sh) pulse._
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
