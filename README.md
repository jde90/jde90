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
| Screen time (Mac) | 24h | 137.2h | 260.4h | ~2001h* |
| Input activity (Mac) | 0.6h | 6.2h | 86.8h | ~1297h* |
| Interactive human attention | 6.6h | 30.4h | 115.6h | 660.3h |
| Interactive AI generation | 7.5h | 37.1h | 184.1h | 1046.5h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 1.9h | 8.6h | 46.0h | 284.8h |
| Additive observed work | 16.1h | 76.1h | 345.7h | 1,992.2h |
| Interactive sessions | 203 | 1,338 | 6,085 | 8,368 |
| Worker sessions | 33 | 212 | 903 | 5,628 |

_Screen time from screen-time-history:daily-observations; collection status: ok. *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 190 days of local assistant session history (not extrapolated)._

_Assistant session sources: Antigravity CLI (agy), Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 7 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-6 | 5,441 | 28K | 3.4M | 700.8M | 69.0M | 91.0% | 103 | 22.9h |
| claude-opus-5-6 | 3,434 | 11K | 6.0M | 257.2M | 173.0M | 59.8% | 709 | 19.4h |
| gemini-4-neon | 804 | 24.6M | 8.1M | 5.1M | 0 | 17.2% | 658 | 0.6h |
| claude-opus-5 | 654 | 1K | 233K | 41.7M | 2.2M | 94.9% | 30 | 3.0h |
| deepseek-v4.1-flash-free | 250 | 419K | 59K | 23.0M | 0 | 98.2% | 3 | 0.4h |
| claude-sonnet-5-5 | 218 | 640 | 90K | 10.0M | 3.6M | 73.3% | 101 | 0.7h |
| gemini-4-hydrogen | 204 | 674K | 162K | 1.3M | 0 | 66.7% | 41 | 0.3h |
| gpt-6.1-terra | 165 | 218K | 22K | 24.2M | 0 | 99.1% | 2 | 0.2h |
| gpt-6.2-sol | 85 | 498K | 13K | 7.2M | 0 | 93.6% | 2 | 0.1h |
| gemini-4-carbon | 42 | 790K | 776K | 127K | 0 | 13.9% | 42 | 0.0h |
| gpt-6.3-astra | 16 | 33K | 4K | 410K | 0 | 92.5% | 1 | 0.0h |
| big-pickle | 7 | 221K | 884 | 97K | 0 | 30.6% | 3 | 0.0h |
| claude-haiku-5-5 | 5 | 12 | 17K | 176K | 109K | 61.8% | 1 | 0.0h |
| crux-alpha-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| flint-v1.1-free | 1 | 20K | 20 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra-flex | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| hy4-flash-free | 1 | 20K | 3 | 512 | 0 | 2.4% | 1 | 0.0h |
| iceman-free | 1 | 19K | 12 | 0 | 0 | 0.0% | 1 | 0.0h |
| mimo-v2.6-flash-free | 1 | 20K | 3 | 576 | 0 | 2.8% | 1 | 0.0h |
| muse-ember-1.1-free | 1 | 20K | 8 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-lightning-free | 1 | 22K | 3 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-super-vl-free | 1 | 22K | 3 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **11,334** | **27.7M** | **19.0M** | **1,071.8M** | **248.1M** | **79.5%** | **1,696** | **47.7h** |

_1,366.7M total tokens processed. 79.5% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 22,726 | 48K | 9.9M | 2,612.1M | 249.7M | 91.3% | 4,858 | 128.2h |
| claude-opus-5 | 8,869 | 17K | 2.8M | 548.0M | 37.0M | 93.7% | 663 | 46.7h |
| claude-sonnet-5-6 | 5,487 | 28K | 3.4M | 704.6M | 69.5M | 91.0% | 108 | 23.1h |
| claude-opus-5-6 | 3,434 | 11K | 6.0M | 257.2M | 173.0M | 59.8% | 709 | 19.4h |
| gpt-6.2-sol | 1,298 | 30.6M | 303K | 47.5M | 0 | 60.8% | 172 | 4.2h |
| claude-opus-5-5 | 1,291 | 2K | 628K | 185.9M | 7.0M | 96.4% | 10 | 5.6h |
| gemini-4-neon | 804 | 24.6M | 8.1M | 5.1M | 0 | 17.2% | 658 | 0.6h |
| gpt-5.6-terra | 726 | 4.6M | 261K | 37.1M | 59K | 88.8% | 58 | 4.1h |
| claude-haiku-5-5 | 716 | 1K | 1.2M | 9.7M | 9.9M | 49.5% | 134 | 0.6h |
| deepseek-v4.1-flash-free | 481 | 1.5M | 111K | 48.3M | 0 | 96.9% | 5 | 1.1h |
| gpt-5.6-luna | 234 | 9.1M | 291K | 3.6M | 0 | 28.2% | 45 | 3.8h |
| gemini-4-hydrogen | 204 | 674K | 162K | 1.3M | 0 | 66.7% | 41 | 0.3h |
| gpt-6.1-terra | 199 | 619K | 25K | 29.4M | 0 | 97.9% | 4 | 0.6h |
| nemotron-3.5-super-vl-free | 170 | 735K | 64K | 15.9M | 0 | 95.6% | 3 | 0.3h |
| claude-sonnet-5 | 162 | 324 | 233K | 11.0M | 1.1M | 90.4% | 20 | 0.3h |
| claude-fable-5-2 | 53 | 110 | 18K | 7.6M | 435K | 94.6% | 1 | 4.7h |
| gemini-4-carbon | 42 | 790K | 776K | 127K | 0 | 13.9% | 42 | 0.0h |
| gpt-6.3-astra | 16 | 33K | 4K | 410K | 0 | 92.5% | 1 | 0.0h |
| nemotron-3.5-lightning-free | 11 | 106K | 1K | 276K | 0 | 72.2% | 2 | 0.0h |
| big-pickle | 7 | 221K | 884 | 97K | 0 | 30.6% | 3 | 0.0h |
| mimo-v2.6-flash-free | 5 | 57K | 3K | 101K | 0 | 63.8% | 2 | 0.0h |
| crux-alpha-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| flint-v1.1-free | 1 | 20K | 20 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra-flex | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| hy4-flash-free | 1 | 20K | 3 | 512 | 0 | 2.4% | 1 | 0.0h |
| iceman-free | 1 | 19K | 12 | 0 | 0 | 0.0% | 1 | 0.0h |
| muse-ember-1.1-free | 1 | 20K | 8 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **46,941** | **74.1M** | **34.6M** | **4,526.0M** | **548.0M** | **87.9%** | **7,355** | **243.7h** |

_5,182.8M total tokens processed. 87.9% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 76,584 | 153K | 26.4M | 13,701.4M | 566.5M | 96.0% | 3,281 | 315.5h |
| claude-sonnet-5-5 | 39,362 | 94K | 19.0M | 5,628.6M | 465.5M | 92.4% | 5,171 | 197.1h |
| claude-sonnet-5 | 33,026 | 67K | 16.1M | 11,526.3M | 468.9M | 96.1% | 315 | 152.5h |
| claude-opus-5-5 | 16,551 | 39K | 7.0M | 3,279.7M | 125.2M | 96.3% | 80 | 80.7h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,102 | 115.3M | 11.8M | 232.4M | 0 | 66.8% | 887 | 79.4h |
| big-pickle | 10,431 | 52.7M | 4.0M | 1,024.4M | 0 | 95.1% | 152 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,740 | 54.2M | 1.6M | 431.3M | 59K | 88.8% | 504 | 30.8h |
| claude-sonnet-5-6 | 5,487 | 28K | 3.4M | 704.6M | 69.5M | 91.0% | 108 | 23.1h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| claude-opus-5-6 | 3,434 | 11K | 6.0M | 257.2M | 173.0M | 59.8% | 709 | 19.4h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| gpt-6.2-sol | 2,131 | 51.2M | 499K | 145.7M | 0 | 74.0% | 182 | 8.1h |
| claude-fable-5-2 | 1,715 | 3K | 1.0M | 294.1M | 19.2M | 93.9% | 16 | 18.3h |
| deepseek-v4.1-flash-free | 1,017 | 6.5M | 250K | 128.5M | 0 | 95.2% | 18 | 2.5h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| gemini-4-neon | 804 | 24.6M | 8.1M | 5.1M | 0 | 17.2% | 658 | 0.6h |
| claude-haiku-5-5 | 745 | 1K | 1.3M | 10.6M | 10.2M | 50.9% | 140 | 0.6h |
| gpt-6.1-terra | 508 | 1.6M | 71K | 72.5M | 0 | 97.7% | 6 | 1.8h |
| claude-sonnet-4-6 | 360 | 468 | 254K | 62.6M | 3.4M | 94.8% | 3 | 1.8h |
| claude-opus-4-6 | 255 | 305 | 160K | 51.4M | 2.5M | 95.3% | 2 | 1.6h |
| muse-spark-1.2-contributor-free | 228 | 1.7M | 47K | 59.0M | 0 | 97.1% | 1 | 0.5h |
| deepseek-v4-pro | 211 | 951K | 81K | 41.3M | 0 | 97.8% | 3 | 0.8h |
| gpt-6-astra | 210 | 1.5M | 68K | 23.9M | 0 | 94.0% | 5 | 1.3h |
| gemini-4-hydrogen | 204 | 674K | 162K | 1.3M | 0 | 66.7% | 41 | 0.3h |
| claude-fable-5 | 187 | 374 | 159K | 32.6M | 2.8M | 91.9% | 6 | 1.2h |
| nemotron-3.5-super-vl-free | 187 | 948K | 66K | 18.8M | 0 | 95.2% | 4 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3-ultra-free | 109 | 3.0M | 8K | 9.3M | 0 | 75.6% | 5 | 0.8h |
| longcat-2.5-preview-free | 102 | 149K | 9K | 12.3M | 0 | 98.8% | 1 | 0.3h |
| deepseek-v4-flash | 71 | 178K | 26K | 13.5M | 0 | 98.7% | 1 | 0.1h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 43 | 1.1M | 14K | 2.1M | 0 | 65.9% | 9 | 0.3h |
| gemini-4-carbon | 42 | 790K | 776K | 127K | 0 | 13.9% | 42 | 0.0h |
| muse-spark-1.3-contributor-free | 27 | 114K | 4K | 2.2M | 0 | 95.1% | 2 | 0.0h |
| glm-5.3-flash-free | 20 | 250K | 913 | 1.4M | 0 | 85.4% | 2 | 0.0h |
| gpt-6.3-astra | 16 | 33K | 4K | 410K | 0 | 92.5% | 1 | 0.0h |
| claude-haiku-4-5 | 5 | 17 | 1K | 103K | 415K | 20.0% | 4 | 0.0h |
| mimo-v2.5-free | 5 | 454K | 3K | 16K | 0 | 3.5% | 5 | 0.0h |
| mimo-v2.6-flash-free | 5 | 57K | 3K | 101K | 0 | 63.8% | 2 | 0.0h |
| qwen2.5:14b-instruct-q4_K_M | 3 | 6K | 408 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-5.6-fast | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| pool-account-management | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.1h |
| claude-opus-4-8-fast | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| crux-alpha-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| flint-v1.1-free | 1 | 20K | 20 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra-flex | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| hy4-flash-free | 1 | 20K | 3 | 512 | 0 | 2.4% | 1 | 0.0h |
| iceman-free | 1 | 19K | 12 | 0 | 0 | 0.0% | 1 | 0.0h |
| muse-ember-1.1-free | 1 | 20K | 8 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **244,545** | **433.6M** | **122.2M** | **42,011.4M** | **2,006.1M** | **94.5%** | **12,710** | **1,179.3h** |

_44,573.4M total tokens processed. 94.5% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 23,975 | 2,866.4M | 220,939 | 42,208.3M | 6,322 |
| OpenCode 2 | 15,932 | 1,975.3M | 15,932 | 1,975.3M | 1,058 |
| Claude Code | 5,984 | 299.1M | 6,624 | 347.9M | 4,589 |
| Antigravity CLI (agy) | 1,050 | 41.8M | 1,050 | 41.8M | 741 |
| **Total** | **46,941** | **5,182.8M** | **244,545** | **44,573.4M** | **12,710** |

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
_Stats auto-updated 2027-01-01 21:04 UTC by [aidevops](https://aidevops.sh) pulse._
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
