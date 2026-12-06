# Hi, I'm Akash

I study a Bachelor of IT (Data Analytics) at UTS in Sydney and graduate in July 2028. I like building things where
speed and correctness can actually be measured, from a C++ matching engine down to spatial models of
Australian health data. I'm looking for 2027 internships in quant, software engineering and data.

## What I've built

**[orderbook](https://github.com/Akash001uts/orderbook)** · C++20<br>
A limit order book and matching engine with a NASDAQ TotalView-ITCH 5.0 replay pipeline and a market making simulator.
On real NASDAQ data it replays 37.8M messages per second at a p50 of 41 ns per message. The engine is deterministic,
so I test it against a naive reference implementation message by message.

**[Data-Analytics-Portfolio](https://github.com/Akash001uts/Data-Analytics-Portfolio)** · Python<br>
Three data projects, each with a write-up of what I found:
- **[Avoidable hospital admissions](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/avoidable-hospitalisations):** where in Australia preventable admissions are
  higher than expected. Spatial ML at SA3 level with area-grouped cross-validation (LightGBM R² 0.55 with whole SA4s
  held out) and an [interactive map](https://akash001uts.github.io/Data-Analytics-Portfolio/).
- **[Sentiment analysis, redone](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/sentiment-analysis):** seven models measured properly. TF-IDF + logistic
  regression beat a zero-shot RoBERTa on macro-F1 (0.694 vs 0.593).
- **[Stock market anomalies](https://github.com/Akash001uts/Data-Analytics-Portfolio/tree/main/projects/anomaly-decay):** the average anomaly loses about half its return once the
  paper is out, and a hindsight backtest's Sharpe of 1.85 falls to 1.07 in real time.

**[claude-mods](https://github.com/Akash001uts/claude-mods)** · TypeScript<br>
10 mods for Claude Code that I use every day, published as an installable marketplace. Most come as a lite version
(skills only, nothing to run in the background), which is the one I'd start with:
[auto-handoff](https://github.com/Akash001uts/claude-mods/tree/main/lite/auto-handoff),
[pinned-notes](https://github.com/Akash001uts/claude-mods/tree/main/lite/pinned-notes),
[voice-profile](https://github.com/Akash001uts/claude-mods/tree/main/lite/voice-profile),
[assessment-marker](https://github.com/Akash001uts/claude-mods/tree/main/lite/assessment-marker),
[session-archive](https://github.com/Akash001uts/claude-mods/tree/main/lite/session-archive),
[course-correct](https://github.com/Akash001uts/claude-mods/tree/main/lite/course-correct),
[tool-guards](https://github.com/Akash001uts/claude-mods/tree/main/lite/tool-guards),
[needs-you](https://github.com/Akash001uts/claude-mods/tree/main/lite/needs-you),
[application-assistant](https://github.com/Akash001uts/claude-mods/tree/main/lite/application-assistant)
and [context-bar](https://github.com/Akash001uts/claude-mods/tree/main/plugins/context-bar) (full version only).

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
