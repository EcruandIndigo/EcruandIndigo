# Tools for OpenAI Codex

I build tools to answer two questions while Codex works. How much of my weekly quota is left? And how do I know the change actually works?

[**Codex Usage Widget for macOS**](https://github.com/EcruandIndigo/codex-usage-widget) shows weekly quota, reset time, token rate and active agents. [Download for Apple silicon](https://github.com/EcruandIndigo/codex-usage-widget/releases/latest).

[![Codex Usage Widget with example quota and token data](https://raw.githubusercontent.com/EcruandIndigo/codex-usage-widget/main/.github/tokens.png)](https://github.com/EcruandIndigo/codex-usage-widget)

## Pick a workflow

| I want to… | Start here |
|---|---|
| Test a change and get an independent code review | [Gauntlet Loop](https://github.com/EcruandIndigo/gauntlet-loop) |
| Split a migration review across parallel agents | [Maximum Effort](https://github.com/EcruandIndigo/maximum-effort) |
| Track task time, progress and estimates | [Codex Quality of Life](https://github.com/EcruandIndigo/codex-quality-of-life) |
| Get a second opinion on architecture or a failing build | [Dr. Codex](https://github.com/EcruandIndigo/dr-codex) |
| Compare optimization experiments against a baseline | [Banks Optimizer](https://github.com/EcruandIndigo/banks-optimizer) |

## Try one skill

From a project folder with Node.js installed, run the following command and start a new Codex session.

```sh
npx skills add EcruandIndigo/gauntlet-loop -a codex --skill gauntlet-loop
```

> $gauntlet-loop Check the latest change against its acceptance tests. Ask a fresh reviewer to look for a missed edge case. Stop after two passes.

The four skills work independently. Dr. Codex installs as a local plugin. Each project includes its own requirements, download and example.
