<p align="center">
  <a href="https://runapi.ai">
    <img src="https://runapi.ai/icon.svg" height="56" alt="RunAPI">
  </a>
</p>

<p align="center">
  <a href="https://github.com/runapi-ai/sdk-skill">
    <h3 align="center">RunAPI SDK Skill</h3>
  </a>
</p>

<p align="center">
  Choose the right RunAPI Provider Client package for JavaScript, Python, Ruby, Go, Java, or PHP.
</p>

<p align="center">
  <a href="https://runapi.ai/models"><strong>Provider Clients</strong></a> · <a href="https://www.skills.sh/runapi-ai"><strong>Agent Skills</strong></a> · <a href="https://github.com/runapi-ai/core-sdk"><strong>Core SDK</strong></a>
</p>

<div align="center">

[![skills.sh](https://www.skills.sh/b/runapi-ai/sdk-skill)](https://www.skills.sh/runapi-ai/sdk-skill/runapi-sdk)
[![ClawHub](https://img.shields.io/badge/ClawHub-runapi--sdk-111827)](https://clawhub.ai/runapi-ai/runapi-sdk)
[![License](https://img.shields.io/github/license/runapi-ai/sdk-skill)](https://github.com/runapi-ai/sdk-skill/blob/main/LICENSE)

</div>
<br/>

Choose and install the right RunAPI Provider Client package for JavaScript, Python, Ruby, Go, Java, or PHP. This skill helps Claude Code, Codex, Gemini CLI, Cursor, and 50+ agents pick the correct SDK package and link to public docs.

The canonical agent file is `skills/runapi-sdk/SKILL.md`.

## Install

```bash
npx skills add runapi-ai/sdk-skill -g
```

Or paste this prompt to your AI agent:

```text
Install the runapi-sdk skill for me:

1. Clone https://github.com/runapi-ai/sdk-skill
2. Copy the skills/runapi-sdk/ directory into your
   user-level skills directory (e.g. ~/.claude/skills/
   for Claude Code, ~/.codex/skills/ for Codex).
3. Verify that SKILL.md is present.
4. Confirm the install path when done.
```

## Quick example

Each AI model has its own SDK package. Install the one you need:

```bash
npm install @runapi.ai/kling        # Kling video generation
npm install @runapi.ai/suno         # Suno music generation
npm install @runapi.ai/flux-kontext # Flux Kontext image generation
npm install @runapi.ai/elevenlabs   # ElevenLabs audio
pip install runapi-suno             # Suno music generation for Python
gem install runapi-suno             # Suno music generation for Ruby
go get github.com/runapi-ai/suno-sdk/go@latest # Suno music generation for Go
composer require runapi-ai/kling    # Kling video generation for PHP
composer require runapi-ai/suno     # Suno music generation for PHP
# Java artifact: ai.runapi:runapi-suno
```

All RunAPI Provider Client packages share a language-specific core package such as `@runapi.ai/core`, `runapi-core`, `ai.runapi:runapi-core`, or `runapi-ai/core` for HTTP primitives and error types.

Generated file URLs returned by RunAPI are temporary. For production
integrations, download and store images, videos, audio, or other generated
files in your own durable storage within 7 days.

## Use this skill when

- A user asks which JavaScript, Python, Ruby, Go, Java, or PHP RunAPI SDK package to install.
- A user asks why each model has its own Provider Client repository.
- An agent needs to route pricing or documentation links without guessing URL shapes.

For one-off generation, manual smoke tests, debugging, or user-requested CLI
runs, use the RunAPI CLI skill instead: https://github.com/runapi-ai/cli-skill.

## Links

- SDK docs: https://runapi.ai/docs/resources/sdks
- Model catalog: https://runapi.ai/models
- Repository: https://github.com/runapi-ai/sdk-skill

## License

Licensed under the Apache License, Version 2.0.
