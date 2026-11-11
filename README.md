<div align="center">
  <img src="assets/banner-1280x320.png" alt="Neferax" width="100%">
</div>

Systems, AI, security — the three rooms of one workshop.

I write Rust where determinism and the hot path matter, build AI that runs on
my own metal and never phones home, and keep a full offensive-security lab
because you only understand a system once you've taken it apart.

Nobody handed me a curriculum. I learn the way my software does: run it, watch
it break, fix the whole class, keep what survives, write down the rest.

## Public work

**[unloop](https://github.com/Neferax07/unloop)** — a repetition-loop governor
for greedy LLM decoding. It watches the token history, spots the degenerate
loop, and demotes the one logit the loop depends on — the smallest
intervention that breaks it. No weights, no training, no dependencies.
Deterministic and replayable.

**[anubis-core](https://github.com/Neferax07/anubis-core)** — a local-first AI
voice teacher in pure Rust. Telegram and streaming WebSocket feeding the same
core, local LLM brain, real voices across 10 languages. Nothing leaves the
machine.

**[neferax](https://github.com/Neferax07/neferax)** — a dark security
framework: 185 tools, 22 attack chains, HTML reporting, one CLI. Built for the
lab, free for everyone.

## In the lab

- agent infrastructure — memory, skills, delegation, real terminal control
- deterministic guarantees on top of stochastic models
- offensive tooling — recon, cracking, reverse engineering

## Tools of the trade

Rust · Python · C++ · TypeScript · Kali Linux · Ghidra · hashcat

---

𓂀 Build deliberately. Break honestly. Keep what survives.
