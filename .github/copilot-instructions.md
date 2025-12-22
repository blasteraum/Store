# Copilot instructions for XUnity Auto Translator

Purpose: Give an AI coding agent exactly the actionable knowledge needed to be productive in this mono-repo (Unity plugin cores + translator endpoints).

Quick commands
- Build primary solution: `dotnet build XUnity.AutoTranslator.sln -c Release`
- Run tests: `dotnet test`
- Build & test (one-liner): `dotnet build XUnity.AutoTranslator.sln -c Release && dotnet test`

Big picture (what matters)
- Core runtime: `src/XUnity.AutoTranslator.Plugin.Core` implements the plugin host that discovers and loads translator assemblies at runtime. Supports multiple plugin frameworks (BepInEx, MelonLoader, IPA, UnityInjector, ReiPatcher) and IL2CPP games via net6.0 target.
- Translators: each translator is a standalone project under `src/Translators/`. They are dynamically loaded and must be self-contained.
- Shared libs: `src/XUnity.Common` has shared types/utilities used across plugins and translators.
- Resource tooling: `src/XUnity.ResourceRedirector` redirects and dumps game assets for translation workflows.
- Hooking/trampolines: `src/XUnity.RuntimeHooker` and `src/XUnity.RuntimeHooker.Trampolines` contain low-level runtime-hook logic used by several plugin targets.

Key conventions & constraints (do not break these)
- Single-request translation model: the system enforces 1 request concurrency with batching, disk/memory caching, and debounce/shutdown heuristics (see README "Spam Prevention"). Avoid changes that increase concurrency without adapting the queue and cache.
- Translator isolation: add translators as independent projects in `src/Translators/`; avoid tight coupling to plugin core internals.
- Packaging: installer/zip creation is handled by `src/XUnity.AutoTranslator.Setup` and its build variants. Changes here require validating produced install zips.

Developer workflows (practical steps)
- Add a new translator: copy an existing translator folder under `src/Translators/`, implement the endpoint, add the project to the solution, and ensure the Setup projects include it for packaging.
- Local runtime testing: build the desired plugin DLL(s) and drop them into a test game's `BepInEx/plugins` (or ReiPatcher) managed folder to verify runtime behavior.
- Packaging: use the Setup/Build projects (examples in `src/XUnity.AutoTranslator.Setup.Build*`) to produce release installers.

Where to inspect first (high-value files)
- Plugin core: [src/XUnity.AutoTranslator.Plugin.Core](src/XUnity.AutoTranslator.Plugin.Core)
- Translators: [src/Translators](src/Translators)
- Shared utilities: [src/XUnity.Common](src/XUnity.Common)
- Resource redirector: [src/XUnity.ResourceRedirector](src/XUnity.ResourceRedirector)
- Runtime hooker & trampolines: [src/XUnity.RuntimeHooker](src/XUnity.RuntimeHooker)
- Packaging/Setup: [src/XUnity.AutoTranslator.Setup](src/XUnity.AutoTranslator.Setup)

Testing & CI notes
- Tests live in `test/` (e.g., `XUnity.AutoTranslator.Plugin.Core.Tests`, `XUnity.Common.Tests`). Use `dotnet test` from repo root.

Repository rules for AI edits
- Prefer minimal, focused changes. Fix root causes, not symptoms.
- Keep public API in `XUnity.Common` backwards compatible.
- When adding translators, create new projects under `src/Translators/` rather than modifying many existing translators.
- Do not change Setup/packaging projects without validating the generated zips.

If something is unclear or you want a stricter checklist (build flags, exact entry points to open), tell me which parts to expand and I will iterate.
