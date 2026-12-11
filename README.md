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
| Screen time (Mac) | unavailable | unavailable | 104h | ~1768h* |
| Input activity (Mac) | 3.9h | 44.8h | 138.1h | ~1685h* |
| Interactive human attention | 2.1h | 48.9h | 141.0h | 594.7h |
| Interactive AI generation | 10.3h | 83.0h | 220.4h | 947.0h |
| Worker-classified human attention | 0.0h | 0.0h | 0.0h | 0.9h |
| Worker/headless AI generation | 1.2h | 14.5h | 66.0h | 253.3h |
| Additive observed work | 13.5h | 146.4h | 427.4h | 1,795.7h |
| Interactive sessions | 168 | 2,020 | 3,755 | 4,433 |
| Worker sessions | 39 | 289 | 1,135 | 5,014 |

_Screen time from screen-time-history:daily-observations; collection status: stale, unavailable (pmset-failed:TimeoutExpired). *365-day estimate uses observed calendar coverage._

_Input activity from macos-input-activity:idle-cutoff-300s (time from each keyboard, mouse or trackpad input until 5 idle minutes); collection status: ok. *365-day estimate uses sampled calendar coverage._

_Periods are completed local calendar days ending at midnight; today is excluded._

_Human attention is unioned wall-clock time, so overlapping sessions are not double-counted. AI generation is additive machine work across sessions; it is not wall-clock concurrency._

_AI session 365-day totals cover 169 days of local assistant session history (not extrapolated)._

_Assistant session sources: Claude Code, Codex, OpenCode, OpenCode 2._

## AI Model Usage (last 30 days)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-sonnet-5-5 | 25,466 | 62K | 13.2M | 3,626.1M | 291.4M | 92.6% | 2,411 | 128.8h |
| claude-opus-5 | 17,148 | 34K | 4.8M | 2,186.1M | 106.9M | 95.3% | 1,102 | 66.7h |
| gpt-5.6-luna | 4,315 | 38.4M | 5.4M | 68.9M | 0 | 64.2% | 117 | 48.6h |
| claude-opus-5-5 | 3,860 | 8K | 1.7M | 658.8M | 28.6M | 95.8% | 22 | 14.3h |
| gpt-6.2-sol | 1,950 | 48.4M | 464K | 137.0M | 0 | 73.9% | 166 | 7.7h |
| gpt-5.6-terra | 1,802 | 15.9M | 408K | 133.9M | 0 | 89.4% | 152 | 7.8h |
| claude-haiku-5-5 | 1,606 | 3K | 1.5M | 91.0M | 11.6M | 88.7% | 157 | 0.8h |
| claude-fable-5-2 | 1,488 | 3K | 915K | 261.4M | 17.2M | 93.8% | 15 | 11.5h |
| deepseek-v4.1-flash-free | 386 | 3.2M | 108K | 60.2M | 0 | 94.9% | 8 | 1.0h |
| gpt-6.1-terra | 316 | 1.3M | 44K | 46.8M | 0 | 97.2% | 2 | 1.6h |
| nemotron-3.5-super-vl-free | 185 | 926K | 66K | 18.8M | 0 | 95.3% | 2 | 0.4h |
| claude-sonnet-5 | 173 | 346 | 264K | 10.5M | 1.4M | 88.3% | 26 | 0.4h |
| gpt-6.2-astra | 110 | 2.5M | 30K | 9.6M | 0 | 78.9% | 2 | 0.5h |
| nemotron-3.5-lightning-free | 13 | 149K | 2K | 364K | 0 | 70.9% | 2 | 0.0h |
| glm-5.3-flash-free | 12 | 97K | 571 | 439K | 0 | 81.8% | 1 | 0.0h |
| big-pickle | 11 | 406K | 1K | 1.0M | 0 | 71.9% | 2 | 0.0h |
| gpt-6.1-sol | 10 | 180K | 1K | 1.1M | 0 | 86.4% | 2 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| **Total** | **58,855** | **111.9M** | **29.1M** | **7,312.9M** | **457.3M** | **92.8%** | **3,828** | **290.2h** |

_7,911.3M total tokens processed. 92.8% cache hit rate._

## AI Model Usage (all time)

| Model | Requests | Input | Output | Cache read | Cache write | Cache Hit-Rate % | Session Count | Session Hours |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| claude-opus-5 | 72,318 | 144K | 24.9M | 13,456.6M | 549.5M | 96.1% | 2,958 | 289.8h |
| claude-sonnet-5 | 33,012 | 67K | 16.1M | 11,524.5M | 468.9M | 96.1% | 318 | 152.5h |
| claude-sonnet-5-5 | 32,641 | 79K | 16.0M | 5,026.8M | 367.8M | 93.2% | 2,478 | 155.1h |
| claude-opus-5-5 | 16,265 | 38K | 6.9M | 3,243.3M | 123.0M | 96.3% | 75 | 79.3h |
| gpt-5.6-sol | 15,334 | 70.0M | 3.4M | 1,270.5M | 0 | 94.8% | 800 | 80.3h |
| gpt-5.6-luna | 12,068 | 113.6M | 11.8M | 232.4M | 0 | 67.2% | 874 | 78.7h |
| big-pickle | 10,424 | 52.5M | 4.0M | 1,024.3M | 0 | 95.1% | 149 | 53.6h |
| claude-opus-4-8 | 5,837 | 11K | 6.9M | 1,606.9M | 98.3M | 94.2% | 46 | 42.5h |
| gpt-5.6-terra | 5,355 | 52.2M | 1.4M | 406.1M | 0 | 88.6% | 482 | 27.9h |
| gpt-6.1-sol | 4,810 | 14.5M | 1.0M | 751.1M | 0 | 98.1% | 22 | 32.7h |
| deepseek-v4-flash-free | 3,290 | 10.5M | 1.1M | 331.3M | 0 | 96.9% | 37 | 14.8h |
| gpt-5.5 | 2,285 | 8.8M | 389K | 140.5M | 0 | 94.1% | 301 | 9.8h |
| gpt-6.2-sol | 1,950 | 48.4M | 464K | 137.0M | 0 | 73.9% | 166 | 7.7h |
| claude-fable-5-2 | 1,662 | 3K | 1.0M | 286.5M | 18.8M | 93.8% | 15 | 13.6h |
| claude-haiku-5-5 | 1,615 | 3K | 1.5M | 91.6M | 11.7M | 88.7% | 158 | 0.8h |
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
| claude-haiku-4-5 | 5 | 17 | 1K | 103K | 415K | 20.0% | 4 | 0.0h |
| mimo-v2.5-free | 5 | 454K | 3K | 16K | 0 | 3.5% | 5 | 0.0h |
| mimo-v2.6-flash-free | 4 | 37K | 3K | 101K | 0 | 73.0% | 1 | 0.0h |
| qwen2.5:14b-instruct-q4_K_M | 3 | 6K | 408 | 0 | 0 | 0.0% | 1 | 0.0h |
| gpt-5.6 | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| gpt-5.6-fast | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| pool-account-management | 2 | 0 | 0 | 0 | 0 | 0.0% | 2 | 0.0h |
| claude-fable-5-1 | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.1h |
| claude-opus-4-8-fast | 1 | 0 | 0 | 0 | 0 | 0.0% | 1 | 0.0h |
| **Total** | **222,822** | **398.7M** | **98.8M** | **40,124.5M** | **1,647.5M** | **95.1%** | **8,119** | **1,057.1h** |

_42,269.5M total tokens processed. 95.1% cache hit rate._

## AI Harness Usage

| Harness | Requests (30d) | Tokens (30d) | Requests (all time) | Tokens (all time) | Sessions (all time) |
| --- | ---: | ---: | ---: | ---: | ---: |
| OpenCode | 53,404 | 7,572.0M | 217,371 | 41,930.2M | 5,938 |
| Claude Code | 5,286 | 327.9M | 5,286 | 327.9M | 2,174 |
| OpenCode 2 | 165 | 11.3M | 165 | 11.3M | 7 |
| **Total** | **58,855** | **7,911.3M** | **222,822** | **42,269.5M** | **8,119** |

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
_Stats auto-updated 2026-12-11 22:04 UTC by [aidevops](https://aidevops.sh) pulse._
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
