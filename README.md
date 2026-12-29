# Patrick Kappeler

Software and R&D engineer in Ardèche, France. I build web applications, developer tooling and AI systems, mostly in TypeScript/React and Python.

I spent nearly five years in R&D at ARCAD Software, where I played a leading role in the React and TypeScript framework behind several of its products. I'm now looking for a software or R&D role, remote from France.

[LinkedIn](https://www.linkedin.com/in/patrick-kappeler-560230215)

## Selected projects

| Project | What it is |
|---|---|
| **[Largentière geology viewer](https://github.com/citizenu03bb/largentiere-viewer)** | A 2D and 3D map of a historic mining district, built on open geological data. In supported browsers, a local model answers questions about the map, cites its sources and shows the filters it used. React, TypeScript, deck.gl, MapLibre. [Live map](https://citizenu03bb.github.io/largentiere-viewer/) |
| **[Les cartes de Lily](https://github.com/citizenu03bb/lilydex)** | A Pokémon card shop in production, with its collection manager: AI reads the card photos and a person confirms; prices are sourced; agents work with limited, revocable access. FastAPI, SQLite, plain JavaScript. [Live site](https://lescartesdelily.fr) · [case study, October 2026](https://github.com/citizenu03bb/lilydex/blob/master/CASE-STUDY.md) |
| **[shellbelt](https://github.com/citizenu03bb/shellbelt)** | An experimental guard for coding agents. It parses shell commands with a real Bash parser, then blocks known dangerous patterns or asks first. The README publishes what it still misses. TypeScript, WebAssembly. |
| **[agent-sudo](https://github.com/citizenu03bb/agent-sudo)** | Lets coding agents run root commands without seeing your password, and logs every request. Python, shell. |
| **[quorum](https://github.com/citizenu03bb/quorum)** | Puts a hard question to several language models in isolation, then maps where they disagree. Python. |
| **[KV-cache experiments](https://github.com/citizenu03bb/larql-kv-campaigns)** | Eight small preregistered experiments on factual recall in one model, Gemma 4 E4B, with the failures kept in. Python. |

I also reverse-engineered the keyboard lighting of a Xiaomi laptop and wrote a [Linux kernel driver](https://github.com/citizenu03bb/mi-tm1806-tools) for it.

## Upstream

- [LARQL](https://github.com/chrishayuk/larql): three merged fixes ([#174](https://github.com/chrishayuk/larql/pull/174), [#175](https://github.com/chrishayuk/larql/pull/175), [#282](https://github.com/chrishayuk/larql/pull/282))
- [llama.cpp](https://github.com/ggml-org/llama.cpp): a proposed change to the mixture-of-experts cache ([#34602](https://github.com/ggml-org/llama.cpp/pull/34602))

## How I work

I use AI coding agents on these projects. I set the goals and acceptance criteria, make and record the design decisions, and review the work against tests and measurements. Where a project reports numbers, its README also gives their limits.
