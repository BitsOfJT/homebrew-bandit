# homebrew-bandit

Homebrew tap for [Bandit AI](https://github.com/BitsOfJT/bandit-ai) — a local-first AI chatbot CLI with a retro cyberpunk aesthetic.

## Install

```bash
brew install BitsOfJT/bandit/bandit
```

or

```bash
brew tap BitsOfJT/bandit
brew install bandit
```

Bandit needs [Ollama](https://ollama.com) running locally. After installing, pull a model:

```bash
ollama pull gemma4:e2b
bandit
```

## Maintenance

The formula (`Formula/bandit.rb`) is generated from the main repo. On each release, regenerate it with
[`packaging/homebrew/update-formula.sh`](https://github.com/BitsOfJT/bandit-ai/blob/main/packaging/homebrew/update-formula.sh)
and copy the result here.
