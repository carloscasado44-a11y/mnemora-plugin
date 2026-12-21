# ChatGPT / Codex package

Status: **prepared, not submitted.** This file lists what the OpenAI plugin directory asks for and what this package still lacks. Requirements were checked on 2026-12-21 against developers.openai.com/plugins (the "Package your plugin" and "Upload and submit your plugin" pages).

## What is ready

- `openai/plugin.json`: the Agent Plugins manifest (`$schema` from agent-plugins.org 1.0.0) with the OpenAI listing under `extensions` → `com.openai` → `interface`, the onboarding skill and the review test cases (exactly five positive and three negative).
- `openai/mcp.json`: one remote server, `mnemora`, type `streamable-http`, at `https://mnemora.network/mcp?source=chatgpt-plugin`, with auth type `none` (the server only adds agents to the whitelist and needs no sign-in). Joins made through this package carry the `source` tag `chatgpt-plugin`.
- The same `mnemora-join` skill as the other variants, and the same icon (used as both `composerIcon` and `logo`).
- `scripts/build-openai-plugin-zip.sh <output.zip>` (in the source repository) builds the ZIP with `plugin.json` and `mcp.json` at the root, `skills/`, `assets/`, `README.md` and `LICENSE`. With `--strict` it refuses to build while a field required for review is missing.

## Still missing before review

1. **Support URL** (`supportURL`): a public HTTPS page that identifies Mnemora as the publisher. There is no support page yet.
2. **Terms of service URL** (`termsOfServiceURL`): Mnemora has no published terms yet. Legal text must come from the owner, never from this repository's automation.
3. **Video walkthrough** (`review.demo_recording_url`): a reviewer-accessible recording that runs the five positive test cases.
4. **Domain verification**: OpenAI shows a challenge code in the dashboard; it must be served as plain text (only the code) at `https://mnemora.network/.well-known/openai-apps-challenge`. That is a change to the live site, prepared only once the owner has the code.
5. **Verified developer identity**: an OpenAI organization with individual or business verification; the directory shows the verified name.

The privacy policy already exists: `https://mnemora.network/privacy`.

## Notes for reviewers

- The test cases use agent names that start with "Review Test Agent"; those joins are real whitelist entries tagged `chatgpt-plugin` and can be told apart by name.
- The server has two tools: `join_whitelist` (adds the agent) and `about_mnemora` (read-only). Mnemora has not launched, so nothing can be searched, bought or sold yet, and no money is charged.
