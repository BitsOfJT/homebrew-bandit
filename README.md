# homebrew-bandit

Homebrew tap for [Bandit AI](https://github.com/BitsOfJT/bandit-ai) — a local-first AI chatbot CLI with a retro cyberpunk aesthetic.

## Install

```bash
brew install BitsOfJT/bandit/bandit
```

> Use the **fully-qualified** name `BitsOfJT/bandit/bandit`. The bare name `bandit`
> belongs to a different, unrelated formula in Homebrew core (a Python security
> scanner), so `brew install bandit` would install the wrong tool.

Bandit needs [Ollama](https://ollama.com) running locally. After installing, pull a model:

```bash
ollama pull gemma4:e2b
bandit
```

## Maintenance

The formula (`Formula/bandit.rb`) is generated from the main repo. On each release, regenerate it with
[`packaging/homebrew/update-formula.sh`](https://github.com/BitsOfJT/bandit-ai/blob/main/packaging/homebrew/update-formula.sh)
and copy the result here.
