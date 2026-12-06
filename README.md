# Hi, I'm Akash

I study a Bachelor of IT (Data Analytics) at UTS in Sydney and graduate in 2028. I like building things where
speed and correctness can actually be measured, from a C++ matching engine down to spatial models of
Australian health data. I'm looking for 2027 internships in quant, software engineering and data.

I previously analysed operating-room scheduling data at Khoo Teck Puat Hospital in Singapore. Here I publish my C++ systems work, data analyses, and developer tools.
I've also [checked a Windows compiler warning report for Google Benchmark](https://github.com/google/benchmark/issues/826#issuecomment-7451738764) and [reviewed UUID test cases for the JSON Schema Test Suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite/pull/1299#pullrequestreview-6207760710).

## What I've built

**[orderbook](https://github.com/Akash001uts/orderbook)** · C++20<br>
A limit order book and matching engine with a NASDAQ TotalView-ITCH 5.0 replay pipeline and a market making simulator.
On real NASDAQ data it replays 37.8M messages per second at a p50 of 41 ns per message. The engine is deterministic,
so I test it against a naive reference implementation message by message.

**[Data-Analytics-Portfolio](https://github.com/Akash001uts/Data-Analytics-Portfolio)** · Python<br>
Four data projects, each with a write-up of what I found:
- **[Avoidable hospital admissions](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/avoidable-hospitalisations):** where in Australia preventable admissions are
  higher than expected. Spatial ML at SA3 level with area-grouped cross-validation (LightGBM R² 0.55 with whole SA4s
  held out) and an [interactive map](https://akash001uts.github.io/Data-Analytics-Portfolio/).
- **[Sentiment analysis, redone](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/sentiment-analysis):** seven models measured properly. TF-IDF + logistic
  regression beat a zero-shot RoBERTa on macro-F1 (0.694 vs 0.593).
- **[Stock market anomalies](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/anomaly-decay):** the average anomaly loses about half its return once the
  paper is out, and a hindsight backtest's Sharpe of 1.85 falls to 1.07 in real time.
- **[Which vulnerabilities get exploited](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/vulnerability-exploitation):** every CVE rebuilt as it was first
  published, so the models only see what was known on the day. Reviewing the top 1% by LightGBM catches 32% of the CVEs CISA later lists
  as exploited, against 7% for the CVSS 9+ rule. Plus a pandas, Polars and DuckDB benchmark on 470M rows of EPSS scores.

**[claude-mods](https://github.com/Akash001uts/claude-mods)** · TypeScript<br>
10 mods for Claude Code that I use every day, published as an installable marketplace. Most come as a lite version
(skills only, nothing to run in the background), which is the one I'd start with. Four of them:
- **[context-bar](https://github.com/Akash001uts/claude-mods/tree/main/plugins/context-bar):** an always-on bar showing how full the context window is, plus your
  rate limits (full version only).
- **[auto-handoff](https://github.com/Akash001uts/claude-mods/tree/main/lite/auto-handoff):** hands a long session off cleanly before it compacts, with a handoff
  file and a kickoff prompt.
- **[pinned-notes](https://github.com/Akash001uts/claude-mods/tree/main/lite/pinned-notes):** pins notes to a session so they stay on screen and Claude keeps to them.
- **[assessment-marker](https://github.com/Akash001uts/claude-mods/tree/main/lite/assessment-marker):** marks uni assessments against the real rubric, with HD as
  the bar.

And six more, [listed in the repo](https://github.com/Akash001uts/claude-mods#readme).

```
/plugin marketplace add Akash001uts/claude-mods
/plugin install auto-handoff-lite@akash-mods
```

## Outside of code
- Chapter Lead, Google Developer Group on Campus UTS
- Peer Mentor, UTS College
- Apple Foundation Program 2026

## Get in touch
[LinkedIn](https://www.linkedin.com/in/akashbhatnagar01)
