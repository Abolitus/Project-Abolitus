# Setup Guide

Abolitus works best when you treat it as a local workspace first and a cloud service second.

This guide covers the full setup path from first launch to a working daily workflow. It is written for users who want one practical reference for:

- how to set up Abolitus,
- how to use it after setup,
- how local connections work,

### Fixing Ollama CORS

By default, Ollama blocks external browser requests.

Allow browser access before you launch it:

- Windows or Linux: set `OLLAMA_ORIGINS="*"` before starting Ollama.
- macOS: run `launchctl setenv OLLAMA_ORIGINS "*"`, then restart the Ollama app.

If you prefer a tighter allowlist, replace the wildcard with the exact Abolitus origin you plan to use.

### Fixing LM Studio CORS

Open the Local Server tab, expand the CORS settings, and make sure `Enable CORS` is turned on.

If the browser still blocks the request after that, double-check that the local server is running and that the endpoint URL in Abolitus points to the right host and port.
- and what to do when browser CORS gets in the way.

## What You Need Before You Start

Before you configure anything, make sure you have:

- A modern browser with IndexedDB and Web Crypto support.
- If you are connecting from another device on the same network, use the machine's LAN address instead of `localhost`.
- One working model route.
- A plan for backups if the workspace matters to you.
- Optional: a provider key, local model server, or Premium entitlement depending on your route.

## The A to Z Overview

If you want the shortest possible mental model, the setup flow is this:

If you are using Ollama or LM Studio, apply the CORS fix in the provider itself before you keep troubleshooting the Abolitus side.

1. Choose a route.
2. Add that route in Settings.
This usually means the mobile device is pointing at `localhost`, which on a phone means the phone itself, not your PC.

Use your PC's LAN IP in Abolitus on the phone, for example `192.168.1.x`.

Your local server also has to listen on an external network interface. For Ollama, that usually means starting it with `OLLAMA_HOST="0.0.0.0"` so other devices can reach it.

If you do not want to depend on the same local network at all, use Cloud Sync for workspace continuity and Desktop Tunnel for remote local-model access.
4. Import or create a character.
5. Set a persona.
6. Add lorebooks if the scene needs durable memory.

Cloud Sync does not require you to stay on the same Wi-Fi network or local LAN. As long as your devices can reach the service and your vault is available, encrypted workspace state can stay in step across devices.
7. Pick wrappers and samplers.
8. Decide whether you want branches, quick replies, slash commands, or group chat.
9. Test a short live scene.
10. Review token budget behavior.
11. Decide whether to enable cloud sync, device handoff, or Desktop Tunnel.
12. Back up the workspace.

That order is deliberate. It keeps the number of moving parts small while you are still learning the system.

Desktop Tunnel also does not depend on shared local Wi-Fi. The client device can be elsewhere, as long as the desktop host is online, the host route is healthy, and your Premium entitlement is active.

## 1. Choose Your Route

The route you choose determines how Abolitus reaches the model.

### OpenRouter

Use OpenRouter if you want the easiest browser-safe cloud setup.

This is the simplest choice when you want:

- fast setup,
- access to many model families,
- and a provider path that works cleanly from the browser.

### NanoGPT

Use NanoGPT if you want a cloud route with a crypto-friendly payment posture.

This is useful when you want cloud access without tying the workflow to a traditional subscription model.

### Local OpenAI-Compatible Server

Use a local OpenAI-compatible endpoint if you want the model to stay on your own hardware.

Common examples include Ollama and LM Studio.

This is the strongest option for:

- privacy,
- offline-friendly workflows,
- predictable local cost,
- and full control over your own machine.

### Desktop Tunnel

Use Desktop Tunnel if your model runs on a desktop machine but you want to work from another device.

This is a Premium feature. It is not a replacement for a local server. It is a way to reach one you already control from elsewhere.

## 2. Set Up the Provider

Open Settings and add the provider route you actually plan to use.

The exact fields depend on the route, but the usual pieces are:

- provider type,
- base URL for local or compatible routes,
- API key if the route needs one,
- selected model,
- and any route-specific capabilities.

### What should happen next

After saving the route, confirm that the model list appears and that the route is responsive.

If the model list is empty, fix the route before you continue.

## 3. Local Connection Setup

Local connections are usually the cleanest way to understand the app because the browser is talking to a server you control.

### Ollama

A common default endpoint is:

```text
http://localhost:11434/v1
```

Suggested checklist:

1. Start Ollama.
2. Confirm a model is installed.
3. Make sure the API surface is reachable from the browser.
4. Add the local route in Abolitus.
5. Verify the model list and send a test message.

### LM Studio

LM Studio also exposes an OpenAI-compatible API surface when enabled.

Suggested checklist:

1. Start the local server.
2. Enable the compatible API.
3. Confirm the server is reachable from the browser.
4. Add the local route in Abolitus.
5. Verify the model list and send a test message.

### Fixing Ollama CORS

By default, Ollama blocks external browser requests.

Allow browser access before you launch it:

- Windows or Linux: set `OLLAMA_ORIGINS="*"` before starting Ollama.
- macOS: run `launchctl setenv OLLAMA_ORIGINS "*"`, then restart the Ollama app.

If you prefer a tighter allowlist, replace the wildcard with the exact Abolitus origin you plan to use.

### Fixing LM Studio CORS

Open the Local Server tab, expand the CORS settings, and make sure `Enable CORS` is turned on.

If the browser still blocks the request after that, double-check that the local server is running and that the endpoint URL in Abolitus points to the right host and port.

### Other compatible servers

If your local server exposes OpenAI-compatible model-list and chat-completions endpoints, Abolitus can usually work with it.

The important part is not the brand name. The important part is that the browser can reach the server safely and the API shape is compatible.

## 4. How CORS Works Here

CORS is a browser rule, not an Abolitus-specific feature.

If the browser cannot reach the endpoint because the server does not allow your origin, the request fails before generation can even begin.

### What that means in practice

- Abolitus does not act as a plaintext relay for ordinary model traffic.
- The browser calls the provider or local endpoint directly.
- If the endpoint blocks browser requests, the fix belongs on the endpoint side.
- If you are connecting from another device on the same network, use the machine's LAN address instead of `localhost`.

### Safe routes

For browser use, the safest routes are:

- OpenRouter for cloud access,
- local OpenAI-compatible servers on localhost or trusted LAN,
- and Desktop Tunnel when the model is hosted on your own desktop.

### Not recommended for direct browser calls

Some vendor APIs are not a good browser target because they are not built for CORS-safe direct access.

If a route cannot be reached safely from the browser, use a supported compatible route instead of trying to force the browser to behave like a backend service.

## 5. Create or Import a Character

Once the provider is working, load a character.

You can start with:

- a PNG character card,
- a JSON card,
- or a fresh manual character.

If you are migrating from another roleplay tool, import first and tune later.

That keeps the setup honest because you are testing real material rather than placeholder text.

## 6. Set a Persona

Personas keep your identity stable across scenes.

At minimum, set:

- a display name,
- pronouns or identity framing if relevant,
- and a short description of how you tend to enter scenes.

Use separate personas if you play different roles in different genres.

## 7. Add Lorebooks Only Where You Need Them

Lorebooks are for durable facts.

Good first entries are:

- relationship rules,
- recurring locations,
- setting terminology,
- faction rules,
- and any scene fact you do not want to repeat manually.

Start small. A tiny high-value lorebook is easier to debug than a huge wall of text.

## 8. Pick Wrappers, Samplers, and Output Rules

Once the basic route works, shape the output.

### Prompt wrappers

Use wrappers when you want to change the scene framing or instruction style without rewriting the character.

### Sampler presets

Use samplers when you want to change pacing, creativity, repetition behavior, or stability.

### Output rules

Use Output Rules when the text is technically correct but still needs cleanup or display-level shaping.

That separation matters:

- wrappers change what the model sees,
- samplers change how the model samples,
- output rules change what the user sees after generation.

## 9. Decide How You Want to Work Day to Day

Abolitus includes several workflow features that are worth deciding on early.

### Branches

Use branches when you want to try a different reply path without losing the original timeline.

### Quick replies

Use quick replies when you want one-tap actions above the composer.

### Slash commands

Use slash commands when you prefer typed scene control and repeatable macros.

### Group chat

Use group chat when one-on-one scenes are no longer enough and you need a room with multiple speakers.

## 10. Test a Real Scene

Do not stop at a settings screen.

Send a short live turn and check:

- whether the route responds,
- whether the persona feels stable,
- whether the character voice is reasonable,
- whether the lorebook fires where expected,
- and whether the token budget still looks healthy.

If the scene feels wrong, adjust one layer at a time.

## 11. Understand the Daily Workflow

A good daily loop looks like this:

1. Open the chat.
2. Confirm the provider is still available.
3. Pick the right character and persona.
4. Check branch or group-chat state if needed.
5. Write or speak the next turn.
6. Watch token pressure if the scene is getting long.
7. Use quick replies or slash commands to speed up repeated actions.

The goal is consistency. You should not need to rebuild your entire setup every time you open the app.

## 12. Decide What Should Sync

If you have Premium, you can add encrypted sync to the setup.

Usually syncable:

- personas,
- wrapper presets,
- sampler presets,
- quick replies,
- custom slash commands,
- and broader creative workspace settings.

Usually local only:

- provider keys,
- local endpoints,
- theme,
- wallpaper assets,
- TTS credentials,
- and unlock state.

That split is intentional.

## 13. Add Continuity Features Only If You Need Them

### Cloud Sync

Use Cloud Sync when you want encrypted continuity across devices.

Cloud Sync does not require you to stay on the same Wi-Fi network or local LAN. As long as your devices can reach the service and your vault is available, encrypted workspace state can stay in step across devices.

### Device Handoff

Use Device Handoff when you want to move the live scene to another device quickly.

### Desktop Tunnel

Use Desktop Tunnel when another device needs to call back into your desktop-hosted model.

Desktop Tunnel also does not depend on shared local Wi-Fi. The client device can be elsewhere, as long as the desktop host is online, the host route is healthy, and your Premium entitlement is active.

Do not confuse these three features.

They solve different problems.

## 14. Add Voice and Presentation Last

Text to Speech and wallpaper changes are useful, but they are not the first thing to solve.

### Text to Speech

Add voice once the writing workflow already works.

### Appearance

Tune wallpaper and theme after the functional setup is stable.

That keeps presentation from distracting you while you are still solving setup problems.

## 15. Back Up Before You Get Attached

Make a backup plan before you put serious work into the workspace.

You can choose:

- local backup exports,
- encrypted cloud sync,
- or both.

If you wait until after a long campaign, the backup problem becomes much more painful.

## Common Setup Problems

### The model list is empty

Usually this means one of three things:

- the base URL is wrong,
- the API key is missing or invalid,
- or the local server is not actually running.

### The browser says the request was blocked

This is usually a CORS or origin problem.

Check the local server first. Abolitus cannot fix a blocked browser origin by pretending to be a backend proxy.

If you are using Ollama or LM Studio, apply the CORS fix in the provider itself before you keep troubleshooting the Abolitus side.

### The route works on desktop but not mobile

This usually means the mobile device is pointing at `localhost`, which on a phone means the phone itself, not your PC.

Use your PC's LAN IP in Abolitus on the phone, for example `192.168.1.x`.

Your local server also has to listen on an external network interface. For Ollama, that usually means starting it with `OLLAMA_HOST="0.0.0.0"` so other devices can reach it.

If you do not want to depend on the same local network at all, use Cloud Sync for workspace continuity and Desktop Tunnel for remote local-model access.

### The scene feels flat

Before rewriting everything, try a different route, wrapper, or sampler.

## The Short Version

If you only remember one setup rule, remember this:

Start with one working route, one character, one persona, and one test scene. Then add the rest slowly.

That is the fastest way to get a stable result.

## Related Reading

- [Feature Overview](FEATURES-OVERVIEW.md)
- [Migration Guide](MIGRATION-GUIDE.md)
- [Security Model](SECURITY-MODEL.md)
