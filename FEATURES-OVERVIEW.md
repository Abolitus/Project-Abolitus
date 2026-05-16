# Abolitus Feature Overview

Abolitus is a browser-first AI roleplay client. The main product is the live chat workspace, but the repository also includes import tools, prompt controls, cross-device continuity, billing, support, and a docs stack that explains how the system fits together.

This page is a practical inventory of the feature set that exists in the current repository. It is meant to answer two questions:

- What does Abolitus actually do?
- How do the pieces fit together in daily use?

## The Short Map

If you only want the fast version, the product breaks down into these layers:

- Local chat and context assembly.
- Characters, personas, and lorebooks.
- Prompt wrappers, samplers, output rules, and token budgeting.
- Scene controls such as quick replies, slash commands, branches, and group chat.
- Provider routing, failover, and local or cloud model access.
- Voice, appearance, and per-device presentation.
- E2EE cloud sync, device handoff, and Desktop Tunnel.
- Vault, recovery, backup, premium billing, and support.
- Migration, onboarding, docs, blog, and companion tools.

## 1. Core Chat Workspace

### Local chat runtime

The default experience runs in the browser and stores working chat state locally. Messages, history, branches, and session state live in the client database by default, so you can use Abolitus without Premium and without cloud sync.

### Chat surface

The chat page is the main work surface. It combines the message list, composer, quick replies, slash commands, branch controls, provider settings, prompt debug surfaces, and generation controls into one workspace.

The goal is simple: keep the entire daily loop in one place instead of scattering it across multiple hidden panels.

### Branches and timelines

Abolitus supports branch-based chat history. You can switch timelines, duplicate a branch, delete a branch, or materialize branch messages into a visible conversation path.

That matters when you want to test a scene without losing the original version.

## 2. Characters, Personas, and World State

### Characters

Characters can be created manually or imported from PNG and JSON card formats. The character parser handles embedded PNG metadata, including V2 and V3 style cards, so card-based migration is a first-class workflow rather than an afterthought.

The character library also has management and creation surfaces, so you can browse, edit, and organize characters after import.

### Personas

Personas are reusable user identities. They can define your name, pronouns, appearance, role, background, and other stable identity cues.

You can use:

- a global default persona,
- a character-bound persona,
- or a temporary session override.

This is the feature that keeps the model from remembering the character better than it remembers you.

### Lorebooks and local RAG

Lorebooks hold durable world facts such as settings, factions, relationships, and recurring rules. Abolitus uses a local retrieval layer so relevant entries can be surfaced without sending your memory layer to the cloud just to decide what matters.

Lorebook behavior includes:

- global, character default, and session scopes,
- keyword and secondary-key triggering,
- constant, sticky, cooldown, and delay behavior,
- grouped entries with selection strategies,
- and configurable placement in the prompt.

### Summaries and context control

Rolling summaries help preserve continuity when the live chat becomes too long to keep everything in the window at once. They are part of the broader context-management system, not a separate archive layer.

## 3. Prompt and Output Control

### Roleplay engine

The roleplay engine assembles the prompt that the model actually sees. It combines persona, character definition, lorebook entries, recent chat history, prompt wrappers, summaries, and retrieved context.

Its main job is to preserve the highest-value parts of the scene first and trim lower-value text before the important anchors disappear.

### Prompt wrappers and presets

Prompt wrappers frame the scene before and after the active turn. The repository supports wrapper and preset workflows that are compatible with existing roleplay setups, including SillyTavern-adjacent JSON shapes.

This is useful when you want to change tone or instruction style without rewriting the whole character.

### Sampler presets

Sampler presets tune generation behavior such as temperature, top-p, top-k, repetition penalty, and frequency penalty. They can be imported, exported, and reused across scenes.

Sampler control is one of the fastest ways to change pacing and stability without touching the character itself.

### Author's Note

Author's Note gives you a near-turn steering layer for short-term tone or pacing adjustments. It is meant for immediate guidance, not for permanent world rules.

### Output rules

Output Rules are a post-processing layer for assistant text. They use regex-based rules to rewrite or visually style model replies without changing the core prompt stack.

They are useful when you want to clean formatting, normalize recurring text patterns, or apply a more readable display layer to the final output.

### Token budget and diagnostics

The token budget visualizer shows where context pressure is coming from and what will get squeezed first when the window fills up.

The app also includes diagnostic and prompt-debug surfaces so you can inspect the current prompt environment instead of guessing.

## 4. Scene Control

### Slash commands and quick replies

Slash commands and quick replies exist to reduce repetitive typing and make scene control faster.

Slash commands are typed into the composer with a leading slash. Quick replies are on-screen shortcut buttons rendered above the composer, which makes them useful when you want the same actions visible and one-tap.

Both systems support repeatable workflows, and quick replies can be built as multi-step actions rather than one-shot inserts.

### Group chat

Group chat turns the workspace into a room-level scene tool. You can run scenes with multiple participants, choose who speaks next, and decide whether you are participating or observing.

Speaker policies include manual, round robin, random, and targeted. There is also observer mode and auto-turn behavior for more hands-off room control.

### Scene branches

Branch controls let you manage alternate timelines without destroying the original scene. That makes it easier to test a different reply path or recover from an experimental turn.

## 5. Routing and Model Access

### Multi-provider routing

Abolitus does not force every scene through one model route. You can route different characters or chats to different providers based on quality, cost, privacy, latency, or device availability.

Supported route styles include:

- OpenRouter for browser-safe cloud access,
- NanoGPT for a crypto-friendly cloud route,
- local OpenAI-compatible servers such as Ollama or LM Studio,
- and Desktop Tunnel when the model is running on another device you own.

### Failover

Failover adds a controlled fallback path when the primary route is unavailable, too expensive, or missing a capability you need for the scene.

This is not just about uptime. It is also about keeping the scene usable when the current route is the wrong fit.

### Provider capability awareness

The app includes provider capability surfaces so you can compare route behavior before committing to one of them. That matters because two routes can expose the same model family and still behave differently in context length, refusal behavior, or supported controls.

### Direct browser-to-provider traffic

Provider keys stay on the device. When you use a browser-safe route, the browser sends the request directly to the provider or local endpoint instead of routing normal inference traffic through a plaintext app backend.

## 6. Voice and Presentation

### Text to speech

Text to Speech lets Abolitus read model replies aloud after generation finishes. Supported provider types include ElevenLabs and OpenAI-compatible TTS routes.

You can configure the active provider, default voice, default speech model, and auto-play behavior. Voice credentials stay local to the device.

### Wallpaper and appearance

Appearance is deliberately device-local. You can use default, grid, scanlines, or uploaded-image wallpaper modes without changing the synced creative workspace.

This keeps a desktop setup atmospheric while letting a phone stay minimal and readable.

### Theme behavior

The UI supports the dark default theme and a camouflage light theme. Theme choice stays on the current device rather than traveling with your synced creative content.

## 7. Continuity Across Devices

### E2EE cloud sync

Cloud sync is for encrypted continuity, not cloud-readable storage. The browser creates or unlocks the master key locally, encrypts the payload with AES-256-GCM, pads the ciphertext to 1 KB boundaries, and uploads only the encrypted blob.

Supabase stores the ciphertext and the minimum metadata needed to route writes. It does not need plaintext chats, provider keys, or the vault key itself.

### Device handoff

Device Handoff moves an active chat view between trusted devices with a short-lived pairing flow. It is meant for immediate continuity, not for full archive migration and not for disaster recovery.

Think of it as the feature for when you want the same live scene to follow you from desk to phone in seconds, without turning the transfer itself into a project.

### Desktop Tunnel

Desktop Tunnel is a Premium feature that lets another device use a model running on your desktop. The model still runs on the desktop; the remote device only acts as the front end.

That makes it useful when your best GPU lives at home but you want to keep writing on a phone or secondary laptop.

Think of it as the feature for when the scene stays anchored to the machine in your room, but your hands and eyes move somewhere else entirely.

### Offline mode

The app also has an offline surface for the cached shell. That keeps the workspace usable when network access is unavailable, especially for local-model workflows.

## 8. Settings and Account Security

### Settings layout

Settings are split into creative behavior, device-local runtime setup, and account-level security.

Basic mode shows the essentials for provider, generation, and appearance. Expert mode exposes the full set of tabs for provider, generation, personas, commands, output rules, and appearance.

### Local vault and recovery

The account and security surfaces manage vault unlock, recovery-phrase gating, session lock timing, storage safety, and related recovery guidance.

The master key stays in the browser. That keeps the security model narrow, but it also means there is no server-side recovery magic if you lose the recovery material.

### Exact backup export

Exact backup export lets you save the local database state as a manual backup. It is the local-control escape hatch for users who want a plaintext snapshot they can archive themselves.

### Session lock and storage safety

Device-local session lock timing and storage safety checks help reduce accidental exposure on a shared or unattended machine.

## 9. Billing and Premium

### What Premium unlocks

Premium pays for encrypted continuity features, not for model access. It unlocks background E2EE Cloud Sync, Desktop Tunnel access, and related cross-device continuity flows.

### What it does not pay for

Premium does not cover your model provider bill, your TTS bill, or your local hardware costs.

### Payment model

Abolitus is crypto-only. Billing is wallet-based and prepaid, with time-extension style plans rather than ordinary card billing.

The checkout flow supports multiple crypto rails, including stablecoin and native-asset paths. Billing tracks entitlement state, not a legal identity record.

## 10. Migration and Compatibility

### Character and content imports

Abolitus is built to make migration practical. The repository includes import paths for character cards, chats, prompts, wrappers, samplers, and lorebooks so users can bring over a working setup instead of rebuilding one from scratch.

### SillyTavern compatibility

SillyTavern is the main compatibility target. The codebase supports PNG character cards, prompt wrapper imports, sampler preset imports, lorebook imports, and chat-log conversion tools that help move existing material into Abolitus.

### Other migration sources

The migration docs also cover other card-based sources such as JanitorAI and CharacterAI-style workflows. The exact quality of the transfer depends on how much of the original behavior was stored in the data versus hidden in the old platform defaults.

### What still needs review after import

Imported content usually needs a short cleanup pass for wrapper style, route choice, sampler fit, and lore triggering. The import is the starting point, not the final tuning pass.

## 11. Onboarding, Docs, and Companion Tools

### Onboarding wizard

The onboarding flow guides a new user through welcome, path selection, provider connection, and a ready state. It explicitly supports the first-run flow where a user can import a PNG card or create one of their own.

### Support and help

The app includes an authenticated support path with token-based tickets, plus a docs system that explains getting started, security, billing, settings, migration, and advanced controls.

### Blog and learning content

The repository also includes a blog system with longer-form articles about AI roleplay, privacy, local models, hardware, voice setup, and migration. It is part of the broader learning surface around the product.

### Companion tools

The marketing and utility surfaces include:

- Character Forge.
- Lorebook Generator.
- Chat Log Converter.
- Regex Playground.
- Token Counter.

These are not throwaway extras. They are the kind of built-in utilities heavy users normally cobble together from browser tabs, extensions, and third-party sites.

That matters because every external converter, regex tester, or formatting helper you do not have to trust is one less privacy leak and one less place where your content can leave the Abolitus boundary.

In practice, these tools let you:

- inspect and repair character cards without uploading them elsewhere,
- build lorebook packs inside the same product that will use them,
- convert chat logs without handing them to a random web service,
- test output rules without pasting sensitive text into a third-party playground,
- and check token pressure without depending on another site to read your workspace.

That makes the companion layer feel less like convenience and more like private infrastructure.

## 12. What Usually Syncs and What Usually Stays Local

### Usually syncs

The creative layer usually syncs across devices when cloud sync is enabled. That includes things such as personas, wrapper presets, sampler presets, custom slash commands, quick replies, group-chat defaults, prompt-pruning choices, and other workspace preferences.

### Usually stays local

Device-local items stay on the current machine. That includes provider credentials, local endpoints, wallpaper assets, theme choice, unlock state, diagnostics toggles, TTS credentials, and onboarding-complete state.

That separation is intentional. It keeps secrets local while still letting the creative workflow travel.

## 13. How To Read the Feature Set

If you are trying to understand one problem at a time, match the symptom to the feature:

- The model forgets who you are: personas.
- The setting details keep disappearing: lorebooks and local RAG.
- The reply style is off: wrappers, samplers, and output rules.
- The session feels too long or too crowded: token budget, summaries, and branches.
- The scene needs faster control: slash commands, quick replies, and group chat.
- One route is good for one task but bad for another: routing and failover.
- You want the same session on another device: cloud sync, device handoff, or Desktop Tunnel.
- You are moving from another roleplay tool: migration and compatibility tools.

## Related Reading

- [Whitepaper Overview](README.md)
- [Migration Guide](MIGRATION-GUIDE.md)
- [Security Model](SECURITY-MODEL.md)
- [Brand Philosophy](DESIGN-PHILOSOPHY.md)