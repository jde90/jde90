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
| Interactive human attention | 5.0h | 22.0h | 117.9h | 650.0h |
| Interactive AI generation | 5.5h | 30.1h | 189.2h | 1032.7h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 1.5h | 6.0h | 47.3h | 281.9h |
| Additive observed work | 12.0h | 58.1h | 354.4h | 1,965.2h |
| Interactive sessions | 183 | 872 | 5,805 | 7,885 |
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
| claude-sonnet-5-6 | 2,795 | 21K | 1.6M | 357.1M | 39.2M | 90.1% | 69 | 12.1h |
| claude-opus-5-6 | 2,278 | 7K | 4.0M | 176.7M | 113.6M | 60.9% | 477 | 13.3h |
| gemini-4-neon | 544 | 15.4M | 5.0M | 3.6M | 0 | 19.0% | 414 | 0.6h |
| claude-opus-5 | 534 | 1K | 186K | 33.1M | 1.9M | 94.3% | 26 | 3.6h |
| claude-sonnet-5-5 | 326 | 942 | 125K | 20.0M | 5.7M | 77.7% | 142 | 1.1h |
| deepseek-v4.1-flash-free | 209 | 364K | 48K | 21.6M | 0 | 98.3% | 2 | 0.3h |
| gemini-4-hydrogen | 181 | 595K | 136K | 1.1M | 0 | 66.6% | 36 | 0.2h |
| gpt-6.1-terra | 77 | 157K | 9K | 8.6M | 0 | 98.2% | 2 | 0.1h |
| gemini-4-carbon | 29 | 541K | 540K | 90K | 0 | 14.3% | 29 | 0.0h |
| claude-opus-5-5 | 28 | 64 | 8K | 3.5M | 456K | 88.5% | 1 | 0.3h |
| big-pickle | 7 | 221K | 884 | 97K | 0 | 30.6% | 3 | 0.0h |
| claude-haiku-5-5 | 5 | 12 | 17K | 176K | 109K | 61.8% | 1 | 0.0h |
| claude-sonnet-5 | 2 | 4 | 6K | 85K | 57K | 59.8% | 1 | 0.0h |
| crux-alpha-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| flint-v1.1-free | 1 | 20K | 20 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6-luna | 1 | 43K | 970 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra-flex | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| hy4-flash-free | 1 | 20K | 3 | 512 | 0 | 2.4% | 1 | 0.0h |
| iceman-free | 1 | 19K | 12 | 0 | 0 | 0.0% | 1 | 0.0h |
| mimo-v2.6-flash-free | 1 | 20K | 3 | 576 | 0 | 2.8% | 1 | 0.0h |
| muse-ember-1.1-free | 1 | 20K | 8 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-lightning-free | 1 | 22K | 3 | 0 | 0 | 0.0% | 1 | 0.0h |
| nemotron-3.5-super-vl-free | 1 | 22K | 3 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **7,025** | **17.5M** | **11.8M** | **626.1M** | **161.2M** | **77.8%** | **1,204** | **31.7h** |

_816.8M total tokens processed. 77.8% cache hit rate._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 24,072 | 52K | 10.6M | 2,832.1M | 269.4M | 91.3% | 4,912 | 131.4h |
| claude-opus-5 | 10,011 | 20K | 3.1M | 738.1M | 45.4M | 94.2% | 732 | 50.9h |
| claude-sonnet-5-6 | 2,831 | 21K | 1.6M | 360.3M | 39.5M | 90.1% | 72 | 12.2h |
| claude-opus-5-6 | 2,278 | 7K | 4.0M | 176.7M | 113.6M | 60.9% | 477 | 13.3h |
| claude-opus-5-5 | 1,704 | 3K | 806K | 254.2M | 9.2M | 96.5% | 12 | 7.0h |
| gpt-6.2-sol | 1,292 | 32.4M | 310K | 47.9M | 0 | 59.6% | 172 | 5.6h |
| gpt-5.6-luna | 802 | 12.8M | 954K | 10.9M | 0 | 46.0% | 58 | 9.9h |
| gpt-5.6-terra | 736 | 5.0M | 262K | 37.7M | 59K | 88.1% | 60 | 4.1h |
| claude-haiku-5-5 | 732 | 1K | 1.3M | 9.9M | 10.1M | 49.6% | 138 | 0.6h |
| gemini-4-neon | 544 | 15.4M | 5.0M | 3.6M | 0 | 19.0% | 414 | 0.6h |
| deepseek-v4.1-flash-free | 504 | 2.9M | 116K | 56.0M | 0 | 95.1% | 6 | 1.3h |
| gpt-6.1-terra | 190 | 1.0M | 22K | 24.8M | 0 | 96.0% | 5 | 0.7h |
| claude-sonnet-5 | 187 | 374 | 258K | 12.3M | 1.3M | 89.9% | 23 | 0.3h |
| gemini-4-hydrogen | 181 | 595K | 136K | 1.1M | 0 | 66.6% | 36 | 0.2h |
| nemotron-3.5-super-vl-free | 170 | 735K | 64K | 15.9M | 0 | 95.6% | 3 | 0.3h |
| claude-fable-5-2 | 60 | 132 | 21K | 8.7M | 921K | 90.5% | 2 | 4.7h |
| gemini-4-carbon | 29 | 541K | 540K | 90K | 0 | 14.3% | 29 | 0.0h |
| nemotron-3.5-lightning-free | 11 | 106K | 1K | 276K | 0 | 72.2% | 2 | 0.0h |
| big-pickle | 7 | 221K | 884 | 97K | 0 | 30.6% | 3 | 0.0h |
| mimo-v2.6-flash-free | 5 | 57K | 3K | 101K | 0 | 63.8% | 2 | 0.0h |
| crux-alpha-free | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| flint-v1.1-free | 1 | 20K | 20 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-6.1-terra-flex | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| hy4-flash-free | 1 | 20K | 3 | 512 | 0 | 2.4% | 1 | 0.0h |
| iceman-free | 1 | 19K | 12 | 0 | 0 | 0.0% | 1 | 0.0h |
| muse-ember-1.1-free | 1 | 20K | 8 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **46,352** | **72.1M** | **29.3M** | **4,591.9M** | **489.7M** | **89.1%** | **6,942** | **243.3h** |

_5,183.2M total tokens processed. 89.1% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 76,410 | 152K | 26.3M | 13,689.8M | 566.0M | 96.0% | 3,274 | 314.6h |
| claude-sonnet-5-5 | 39,362 | 94K | 19.0M | 5,628.6M | 465.5M | 92.4% | 5,171 | 197.1h |
| claude-sonnet-5 | 33,026 | 67K | 16.1M | 11,526.3M | 468.9M | 96.1% | 315 | 152.5h |
| claude-opus-5-5 | 16,551 | 39K | 7.0M | 3,279.7M | 125.2M | 96.3% | 80 | 80.7h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,102 | 115.3M | 11.8M | 232.4M | 0 | 66.8% | 887 | 79.4h |
| big-pickle | 10,431 | 52.7M | 4.0M | 1,024.4M | 0 | 95.1% | 152 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,740 | 54.2M | 1.6M | 431.3M | 59K | 88.8% | 504 | 30.8h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| claude-sonnet-5-6 | 2,831 | 21K | 1.6M | 360.3M | 39.5M | 90.1% | 72 | 12.2h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| claude-opus-5-6 | 2,278 | 7K | 4.0M | 176.7M | 113.6M | 60.9% | 477 | 13.3h |
| gpt-6.2-sol | 2,046 | 50.7M | 486K | 138.4M | 0 | 73.2% | 180 | 8.0h |
| claude-fable-5-2 | 1,715 | 3K | 1.0M | 294.1M | 19.2M | 93.9% | 16 | 18.3h |
| deepseek-v4.1-flash-free | 976 | 6.4M | 239K | 127.0M | 0 | 95.1% | 17 | 2.5h |
| gpt-6-luna | 885 | 6.7M | 146K | 120.8M | 0 | 94.7% | 25 | 3.7h |
| claude-haiku-5-5 | 745 | 1K | 1.3M | 10.6M | 10.2M | 50.9% | 140 | 0.6h |
| gemini-4-neon | 544 | 15.4M | 5.0M | 3.6M | 0 | 19.0% | 414 | 0.6h |
| gpt-6.1-terra | 420 | 1.6M | 58K | 56.9M | 0 | 97.2% | 6 | 1.7h |
| claude-sonnet-4-6 | 360 | 468 | 254K | 62.6M | 3.4M | 94.8% | 3 | 1.8h |
| claude-opus-4-6 | 255 | 305 | 160K | 51.4M | 2.5M | 95.3% | 2 | 1.6h |
| muse-spark-1.2-contributor-free | 228 | 1.7M | 47K | 59.0M | 0 | 97.1% | 1 | 0.5h |
| deepseek-v4-pro | 211 | 951K | 81K | 41.3M | 0 | 97.8% | 3 | 0.8h |
| gpt-6-astra | 210 | 1.5M | 68K | 23.9M | 0 | 94.0% | 5 | 1.3h |
| claude-fable-5 | 187 | 374 | 159K | 32.6M | 2.8M | 91.9% | 6 | 1.2h |
| nemotron-3.5-super-vl-free | 187 | 948K | 66K | 18.8M | 0 | 95.2% | 4 | 0.4h |
| gemini-4-hydrogen | 181 | 595K | 136K | 1.1M | 0 | 66.6% | 36 | 0.2h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3-ultra-free | 109 | 3.0M | 8K | 9.3M | 0 | 75.6% | 5 | 0.8h |
| longcat-2.5-preview-free | 102 | 149K | 9K | 12.3M | 0 | 98.8% | 1 | 0.3h |
| deepseek-v4-flash | 71 | 178K | 26K | 13.5M | 0 | 98.7% | 1 | 0.1h |
| gpt-5.4-mini | 53 | 1.3M | 4K | 4.0M | 0 | 75.1% | 1 | 1.2h |
| nemotron-3.5-lightning-free | 43 | 1.1M | 14K | 2.1M | 0 | 65.9% | 9 | 0.3h |
| gemini-4-carbon | 29 | 541K | 540K | 90K | 0 | 14.3% | 29 | 0.0h |
| muse-spark-1.3-contributor-free | 27 | 114K | 4K | 2.2M | 0 | 95.1% | 2 | 0.0h |
| glm-5.3-flash-free | 20 | 250K | 913 | 1.4M | 0 | 85.4% | 2 | 0.0h |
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
| **Total** | **240,033** | **423.3M** | **114.9M** | **41,548.7M** | **1,916.1M** | **94.7%** | **12,170** | **1,161.0h** |

_44,003.2M total tokens processed. 94.7% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 27,275 | 3,388.3M | 220,659 | 42,185.5M | 6,309 |
| OpenCode 2 | 12,002 | 1,442.9M | 12,002 | 1,442.9M | 799 |
| Claude Code | 6,321 | 324.8M | 6,618 | 347.6M | 4,583 |
| Antigravity CLI (agy) | 754 | 27.1M | 754 | 27.1M | 479 |
| **Total** | **46,352** | **5,183.2M** | **240,033** | **44,003.2M** | **12,170** |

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
_Stats auto-updated 2026-12-30 22:08 UTC by [aidevops](https://aidevops.sh) pulse._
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
