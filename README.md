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
| Screen time (Mac) | 2.2h | 85.5h | 66.4h | ~1768h* |
| Input activity (Mac) | 1.4h | 18.8h | 141.8h | ~1558h* |
| Interactive human attention | 1.4h | 19.4h | 149.4h | 627.9h |
| Interactive AI generation | 0.9h | 19.8h | 255.8h | 1002.0h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 0.0h | 16.6h | 68.8h | 275.2h |
| Additive observed work | 2.3h | 55.9h | 474.0h | 1,905.7h |
| Interactive sessions | 19 | 1,420 | 6,340 | 7,085 |
| Worker sessions | 0 | 238 | 1,097 | 5,337 |

_Screen time from screen-time-history:daily-observations; collection status: ok, stale. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 179 days of local assistant session history (not extrapolated)._

_Assistant session sources: Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 3,477 | 7K | 1.4M | 314.1M | 38.2M | 89.1% | 1,396 | 16.3h |
| claude-opus-5 | 2,641 | 5K | 903K | 147.1M | 10.9M | 93.1% | 220 | 15.0h |
| gpt-5.6-terra | 372 | 1.7M | 220K | 24.1M | 59K | 93.1% | 20 | 2.9h |
| claude-opus-5-5 | 138 | 292 | 65K | 21.6M | 1.0M | 95.4% | 2 | 0.8h |
| claude-sonnet-5 | 64 | 128 | 70K | 4.7M | 377K | 92.6% | 6 | 0.1h |
| deepseek-v4.1-flash-free | 55 | 497K | 13K | 3.8M | 0 | 88.5% | 2 | 0.1h |
| gpt-6.2-sol | 24 | 517K | 5K | 402K | 0 | 43.7% | 2 | 0.1h |
| gpt-5.6-luna | 14 | 761K | 16K | 0 | 0 | 0.0% | 7 | 0.3h |
| claude-haiku-5-5 | 10 | 20 | 4K | 31K | 54K | 36.4% | 2 | 0.0h |
| nemotron-3.5-super-vl-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **6,796** | **3.5M** | **2.7M** | **516.0M** | **50.7M** | **90.5%** | **1,646** | **35.4h** |

_573.0M total tokens processed. 90.5% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 31,021 | 73K | 15.8M | 4,072.8M | 370.0M | 91.7% | 4,936 | 165.4h |
| claude-opus-5 | 15,680 | 31K | 4.7M | 1,952.6M | 96.7M | 95.3% | 1,069 | 67.9h |
| gpt-5.6-luna | 4,296 | 37.9M | 5.4M | 68.6M | 0 | 64.4% | 115 | 48.4h |
| claude-opus-5-5 | 3,191 | 7K | 1.3M | 550.2M | 24.1M | 95.8% | 21 | 12.5h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| gpt-5.6-terra | 1,838 | 15.4M | 546K | 135.8M | 59K | 89.7% | 140 | 8.9h |
| claude-haiku-5-5 | 1,672 | 3K | 1.6M | 91.4M | 12.3M | 88.1% | 170 | 0.8h |
| claude-fable-5-2 | 587 | 1K | 365K | 111.8M | 10.0M | 91.8% | 10 | 6.3h |
| deepseek-v4.1-flash-free | 437 | 3.6M | 120K | 63.9M | 0 | 94.5% | 9 | 1.1h |
| gpt-6.1-terra | 319 | 1.3M | 45K | 46.9M | 0 | 97.1% | 3 | 1.6h |
| claude-sonnet-5 | 215 | 430 | 285K | 14.0M | 1.5M | 90.0% | 27 | 0.4h |
| nemotron-3.5-super-vl-free | 186 | 926K | 66K | 18.8M | 0 | 95.3% | 3 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| big-pickle | 11 | 406K | 1K | 1.0M | 0 | 71.9% | 2 | 0.0h |
| nemotron-3.5-lightning-free | 10 | 84K | 1K | 276K | 0 | 76.6% | 1 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **61,623** | **113.4M** | **31.0M** | **7,276.7M** | **514.9M** | **92.1%** | **6,320** | **322.2h** |

_7,936.1M total tokens processed. 92.1% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 75,642 | 151K | 26.1M | 13,641.0M | 563.4M | 96.0% | 3,240 | 310.0h |
| claude-sonnet-5-5 | 39,370 | 94K | 19.1M | 5,633.3M | 461.4M | 92.4% | 5,022 | 195.4h |
| claude-sonnet-5 | 33,069 | 68K | 16.2M | 11,529.0M | 469.2M | 96.1% | 320 | 152.6h |
| claude-opus-5-5 | 16,523 | 39K | 7.0M | 3,276.2M | 124.7M | 96.3% | 79 | 80.4h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,093 | 115.1M | 11.8M | 232.4M | 0 | 66.9% | 885 | 79.2h |
| big-pickle | 10,424 | 52.5M | 4.0M | 1,024.3M | 0 | 95.1% | 149 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,740 | 54.2M | 1.6M | 431.3M | 59K | 88.8% | 504 | 30.8h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| claude-haiku-5-5 | 1,681 | 3K | 1.6M | 92.0M | 12.4M | 88.1% | 171 | 0.8h |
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
| **Total** | **233,821** | **405.0M** | **103.5M** | **40,983.6M** | **1,757.7M** | **95%** | **10,988** | **1,122.6h** |

_43,250.0M total tokens processed. 95% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 52,146 | 7,377.9M | 224,327 | 42,690.6M | 6,267 |
| Claude Code | 8,063 | 473.3M | 8,080 | 474.5M | 4,645 |
| OpenCode 2 | 1,414 | 84.8M | 1,414 | 84.8M | 76 |
| **Total** | **61,623** | **7,936.1M** | **233,821** | **43,250.0M** | **10,988** |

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
_Stats auto-updated 2026-12-21 06:01 UTC by [aidevops](https://aidevops.sh) pulse._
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
