# Migration Guide

Abolitus is built to make switching feel like moving a working desk, not rebuilding a room from zero.

If you are coming from SillyTavern or another local roleplay setup, the goal is simple: keep the parts of your workflow that already matter, and only reconfigure the parts that are genuinely device-specific.

This guide explains what usually carries over, what needs a quick check, and how the migration flow works in practice.

## The Short Version

You do not need to start over.

In most cases, you can bring over:

- character cards
- prompt wrappers
- sampler presets
- lorebooks

You will usually need to review:

- provider keys
- device-specific scripts or browser extensions
- desktop tunnel host selection
- any old tool settings that depend on a different UI layout

That is the core promise: keep the content, re-check the device state, and move on.

## What Usually Carries Over Cleanly

### 1. Character cards

Abolitus supports PNG character cards, including the common SillyTavern V2 and V3 formats.

That means your character archive does not need a manual rewrite before you can start using it again. If you already have a library of cards, the first step is usually just importing them into the character list.

What you can expect:

- PNG cards are the normal path.
- V2 and V3 cards are handled by the parser.
- Basic character fields such as name, description, personality, greeting, example dialogue, and notes can be read into the app.

What to check afterward:

- Some cards may depend on a specific old-tool convention.
- If a card relied on custom formatting tricks, it is worth opening it once and confirming the result looks right.

### 2. Prompt wrappers and system prompt presets

Abolitus can import wrapper-style prompt presets from Abolitus JSON and SillyTavern-adjacent JSON shapes.

That includes:

- instruct-style prompt wrappers
- context-style prompt wrappers
- system prompt presets
- master preset bundles that combine those pieces

In practice, this is the part that lets you keep your writing style and roleplay rhythm.

What usually transfers:

- pre-user prompt text
- post-user prompt text
- system tail prompts
- preset names and descriptions when present

What to check afterward:

- Some old presets may have been built around a different prompt order.
- A wrapper that felt right in another tool may need one small edit before it feels native in Abolitus.

### 3. Sampler presets

Abolitus can import and export sampler presets in a SillyTavern-friendly text-completion style.

This is useful because sampler settings are often the part people tune most carefully. You should not have to hand-copy temperature, top-p, top-k, repetition penalty, and frequency penalty values one by one if you already have a working profile.

What usually transfers:

- temperature
- max tokens or max length
- top-p
- min-p
- top-k
- repetition penalty
- frequency penalty

The app also ships with built-in sampler profiles, so you can always fall back to the defaults if you want a clean starting point.

What to check afterward:

- If a preset came from a different model family, the exact feel may not be identical.
- Treat the first chat after import as a test pass, not as a final verdict.

### 4. Lorebooks

Abolitus can import lorebook packs and SillyTavern world_info style exports.

This is the most important migration path for long-running roleplay users, because lorebooks often hold the real cost of your setup: worldbuilding rules, recurring facts, scene triggers, and character-specific memory hooks.

What usually transfers:

- keys and secondary keys
- entry content
- priority
- depth and position
- selective logic
- group metadata when present

What to check afterward:

- Entry position names do not always map perfectly across tools.
- If an old lorebook used unusual group logic, it is worth opening a few entries and confirming the trigger behavior.
- Large packs should be tested with one chat before you assume every trigger behaves exactly the same way.

### 5. Chat histories and logs

This is the part people usually care about most after characters and lore.

Abolitus can bring over old chat history, but the safest path is to treat it as a migration asset rather than a raw copy-paste of your old archive.

What usually works best:

1. Export the chat history or log from your old tool.
2. If the export is a generic JSON dump, run it through the built-in [Chat Log Converter](/tools/chat-log-converter) so it becomes SillyTavern-compatible `.jsonl`.
3. Import the converted chat into the matching character flow in Abolitus.
4. Check message order, speaker continuity, and whether the scene still feels coherent when you continue it live.

The reason for this extra step is simple: old chat logs are often full of platform-specific structure that does not matter to the story, but does matter to the parser.

The converter exists to keep that work inside the app boundary instead of forcing you to paste sensitive logs into a third-party site.

When you import a serious archive, start with one representative conversation first.

That gives you a quick answer to the real question:

- does the log still feel like the same scene once Abolitus is in charge of the prompt?

If the answer is yes, scale up from there.

## What Usually Needs A Quick Check

### Provider keys

Provider keys stay on the current device.

That is intentional. The whole product is built around the idea that provider secrets should not become shared cloud data. So when you move to a new device, the provider side of the setup should be treated as local configuration, not as something the app silently recreates for you.

What that means:

- you may need to enter your provider key again on each device
- the key should remain on the device rather than traveling with your content
- switching computers does not automatically clone your provider account state

### Browser extensions and local scripts

If your old workflow depended on extensions, injected scripts, custom browser helpers, or machine-specific file paths, those are not part of the roleplay content itself.

They should be reviewed as device setup, not as portable data.

### Desktop Tunnel host selection

If you use Desktop Tunnel, the remote-access side of the setup is tied to the machine that actually runs the model.

When you move devices, it is worth checking:

- which desktop is acting as the host
- whether that host is online
- whether the route still points at the right local model
- whether the remote device is still claiming the intended session

### Old UI assumptions

Some tools encourage users to build around a very specific layout or control flow.

When you move into Abolitus, that layout may not exist in the same form. The content is portable; the old interface is not.

The safest way to think about migration is this:

- move the assets
- re-check the control settings
- then judge the result in a fresh chat

## Recommended Migration Order

If you want the smoothest path, move things in this order:

1. Import one character card.
2. Import one sampler preset.
3. Import one prompt wrapper.
4. Import one small lorebook pack.
5. Open one test chat.
6. Verify the model route, token budget, and output feel.
7. Only then move the rest of your library.

This order matters because it gives you a quick answer to the only question that really matters during migration: does the setup still feel like yours once it is loaded here?

## What Happens During Import

The import flow is designed to be forgiving.

For cards, presets, and lorebooks, Abolitus tries to read the source data, normalize it into the app's internal format, and save it locally.

In plain terms, that means:

- the app tries to understand the file you already have
- it converts the data into Abolitus' internal structure
- it stores the result locally in the browser database

If something does not map perfectly, the right answer is usually not to abandon the move. It is to open the imported item once and clean up the few fields that depend on another tool's conventions.

## What Does Not Travel Automatically

Some things are important, but they are not the same thing as your story content.

These usually do not migrate automatically:

- login state
- provider API keys
- browser-only helper scripts
- custom extension state
- device-specific tunnel setup
- old tool macros that depend on a different command system

That is normal. Those items belong to the machine, not to the roleplay library.

## Why The Migration Model Is Deliberate

A good migration path does not just move data. It preserves trust.

The reason Abolitus treats content, keys, and device state separately is simple:

- content should be portable
- secrets should stay local
- control-plane features should be rechecked on the new device

That separation keeps the product honest. It also keeps your setup easier to reason about when you switch machines or recover from a hardware change.

## What To Expect On Day One

On your first day in Abolitus, the ideal outcome is not perfect parity on the first click.

The ideal outcome is this:

- your important content is there
- your existing style is recognizable
- your provider route works
- your conversation flow still feels like yours

If that is true, the migration worked.

## Further Reading

- Read [README](README.md) for the product overview.
- Read [Security Model](SECURITY-MODEL.md) for the trust boundary and encryption details.
- Read [Brand Philosophy](DESIGN-PHILOSOPHY.md) for the visual and copy tone.