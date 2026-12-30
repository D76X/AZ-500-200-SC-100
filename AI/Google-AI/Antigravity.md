# Antigravity

[Which Antigravity surface should I use? 2.0 vs CLI vs IDE vs SDK Google Antigravity](https://www.youtube.com/watch?v=04IqH38SlOI)

[People Are Doing Incredible Things with Antigravity + Neon (12 Real Examples) Paul J Lipsky](https://www.youtube.com/watch?v=rysij0jFDDM&t=28s) 

[How To Use Antigravity In VS Code - Tutorial GuideRealm](https://www.youtube.com/watch?v=zj3S6Mdh8MQ)  

[Google Antigravity: Can It Replace VS Code? Zero to MVP](https://www.youtube.com/watch?v=yRvvN2vosn8)  

[The 5 Google Antigravity Features That Put You Ahead of 99% of AI Users Ali H. Salem](https://www.youtube.com/watch?v=8HVwFgct87M)  

[Google Antigravity Explained for Normal People (Full Tutorial) Paul J Lipsky](https://www.youtube.com/watch?v=oBaT-wo9RTY)  

[Google Antigravity vs VSCode (2026) – Why Developers Are Switching Back HMD Tech](https://www.youtube.com/watch?v=MaCpVIaidn4)  

---

# Google Antigravity - Antigravity CLI (former Gemini CLI)

[Antigravity CLI](https://antigravity.google/product/antigravity-cli?hl=sq)   

[Master 80% of Google Antigravity in 27 Minutes Ali H. Salem](https://www.youtube.com/watch?v=CM2CkNU9xR0)

[Antigravity CLI Crash Course: Migrate from Gemini CLI Code with Ahsan](https://www.youtube.com/watch?v=AybyBL6TQUA)  

[Using Antigravity Like a Pro: CLI, SDK, and Science Skills Google Cloud Advanced Computing Community](https://www.youtube.com/watch?v=oqWDi7OYQcQ)  

[Code it with AI - A First Look at Gemini (ep.31) DevExpress](https://www.youtube.com/watch?v=ltA83ZDxF18&list=PL8h4jt35t1whFkEryOz94bu2KQPY48HLy&index=19)  

[How Good Is Google's New Antigravity CLI? | Building a Real Java App Live with Abdel Sghiouar Johannes Rabauer](https://www.youtube.com/watch?v=61KMU_3SPQI)  

---

# Can you clarify ot me the differences between Antigravity 2.0 vs Antigravity CLI, Antigravity SDK and Antigravity IDE?

All four tools run on the exact same underlying Google Antigravity agent engine, 
sharing your skills, plugins, and MCP servers, but they give you completely different interfaces 
depending on how you want to work. 

[1] (https://antigravity.google/product/antigravity-2/?googsrc=ai-uk), 
[2] (https://cloud.google.com/blog/topics/developers-practitioners/choosing-your-surface-antigravity-20-antigravity-cli-antigravity-ide-or-antigravity-sdk?googsrc=ai-uk), 
[3] (https://antigravity.google/blog/introducing-google-antigravity-cli/?googsrc=ai-uk)

When `Google released Antigravity 2.0 in May 2026`, it unbundled the platform from a single code editor 
into `four distinct surfaces` so you can either: 

1. manage AI agents from a high level, 
2. code alongside them, 
3. run them in a terminal, or 
4. embed them into your own software. 

[1] (https://antigravity.google/blog/introducing-google-antigravity-2/?googsrc=ai-uk), 
[2] (https://cloud.google.com/blog/topics/developers-practitioners/choosing-your-surface-antigravity-20-antigravity-cli-antigravity-ide-or-antigravity-sdk?googsrc=ai-uk)

---


| **Surface** | **Interface** | **Primary Role** | **Best Used When...** |
|---|---|---|---|
| **Antigravity 2.0 (App)** | Standalone Desktop & Web App | Multi-agent command centre | You want to orchestrate parallel agents across multiple projects, run scheduled background tasks, or do non-coding knowledge work. |
| **Antigravity IDE** | Standalone Code Editor | Hands-on AI coding workbench | You want to read, write, and debug code manually while reviewing AI edits line-by-line. |
| **Antigravity CLI (`agy`)** | Terminal UI (TUI) | Lightweight command-line tool | You live in the terminal, work over SSH/Docker containers, or need fast, headless execution. |
| **Antigravity SDK** | Python Library | Programmatic agent framework | You want to build your own custom AI agents, automated pipelines, or software powered by Antigravity. |

AI Mode reply for Can you clarify ot me the differences between Antigravity 2.0 vs Antigravity CLI, Antigravity SDK and Antigravity IDE?Export to Sheets

---

# How Each Surface Works in Practice

## Antigravity 2.0 (The "Manager's Cockpit")

Unlike the original Antigravity release, Antigravity 2.0 contains no built-in code editor. 
It is a dedicated orchestration app designed for `vibe coding` and general knowledge work. 

Instead of staring at a file tree, you act as a manager: 
you spin up parallel subagents across multi-folder projects, inspect visual artifacts 
like diagrams, diffs, and interactive HTML previews, use live voice mode, and set 
cron-style scheduled tasks to run automatically in the background. 

[1] (https://antigravity.google/blog/introducing-google-antigravity-2/?googsrc=ai-uk),  
[2] (https://antigravity.google/product/antigravity-2/?googsrc=ai-uk),  
[3] (https://www.youtube.com/shorts/tA3RF_pLpb4?googsrc=ai-uk), [4] (https://www.layer3labs.io/guides/google-antigravity-2-0?googsrc=ai-uk)  

---

## Antigravity IDE (The Traditional Workbench): 

This is Google's standalone, AI-powered code editor (similar to VS Code or Cursor). 
It gives you a full file tree, terminal, and debugging tools alongside an agent side panel. 
It is built for precision—offering multi-line autocomplete, inline diff reviews where you accept 
or reject changes line-by-line, and one-click runtime error fixes. 

> Note: 
Google also offers IDE extensions if you prefer using VS Code, JetBrains, Xcode, or Zed instead.

[1] (https://antigravity.google/?googsrc=ai-uk), 
[2] (https://cloud.google.com/blog/topics/developers-practitioners/choosing-your-surface-antigravity-20-antigravity-cli-antigravity-ide-or-antigravity-sdk?googsrc=ai-uk), 
[3] (https://antigravity.google/product/antigravity-ide/?googsrc=ai-uk), 
[4] (https://www.youtube.com/shorts/tA3RF_pLpb4?googsrc=ai-uk), 
[5] (https://www.buildmvpfast.com/blog/google-antigravity-2-framework-cli-agent-deployment-2026?googsrc=ai-uk)

---

## Antigravity CLI (The Terminal Tool) 

Invoked via the `agy` command and written in Go for instant startup and low memory usage, 
this brings the exact same autonomous agents into your terminal. You can run it interactively, 
fire off single-command prompts (`agy -p`), or spawn background subagents without leaving your keyboard. 

Because it requires no graphical interface, it is the go-to choice for working on remote servers over SSH or inside containers. 

[1] (https://antigravity.google/docs/getting-started/?googsrc=ai-uk), 
[2] (https://cloud.google.com/blog/topics/developers-practitioners/choosing-your-surface-antigravity-20-antigravity-cli-antigravity-ide-or-antigravity-sdk?googsrc=ai-uk), 
[3] (https://www.reddit.com/r/google_antigravity/comments/1tm4dks/antigravity_20_app_or_new_antigravity_cli/?googsrc=ai-uk), 
[4] (https://www.buildmvpfast.com/blog/google-antigravity-2-framework-cli-agent-deployment-2026?googsrc=ai-uk)

---

## Antigravity SDK (The Developer Library) 

While the other three surfaces are interfaces for humans to interact with agents, 
the SDK (`pip install google-antigravity`) lets you put the Antigravity agent engine 
inside your own Python code. 

You get programmatic access to Antigravity's built-in file, terminal, and context-management tools, 
while wrapping them in your own custom Python functions, structured outputs, and lifecycle safety hooks. 

[1] (https://antigravity.google/product/antigravity-sdk/?googsrc=ai-uk), 
[2] (https://antigravity.google/blog/introducing-google-antigravity-sdk/?googsrc=ai-uk), 
[3] (https://www.youtube.com/watch?v=SUpZz3hq3uk&googsrc=ai-uk)

---

## Which One Should You Choose?

Google actually recommends combining them rather than picking just one: 

[1] (https://antigravity.google/blog/introducing-google-antigravity-2/?googsrc=ai-uk)

- Dual-wield Antigravity 2.0 + an IDE: 
`Use Antigravity 2.0 to plan architecture, research, and generate large features in parallel`, then 
open the same folder in `Antigravity IDE or VS Code/JetBrains with the extension` whenever you need 
to fine-tune code or step through a debugger.

- Use the CLI for speed and remote work: 
Keep Antigravity CLI installed for quick terminal edits, server work, or scripting; 
if a terminal session gets too complex, you can import that exact conversation straight 
into the Antigravity 2.0 desktop app.

- Use the SDK for automation: 
Reach for the Antigravity SDK only when you are building a product, internal tool, or 
automated backend workflow that needs an autonomous agent running without a human sitting at the keyboard. 

[1] (https://antigravity.google/?googsrc=ai-uk), 
[2] (https://antigravity.google/blog/introducing-google-antigravity-2/?googsrc=ai-uk), 
[3] (https://cloud.google.com/blog/topics/developers-practitioners/choosing-your-surface-antigravity-20-antigravity-cli-antigravity-ide-or-antigravity-sdk?googsrc=ai-uk), 
[4] (https://www.youtube.com/watch?v=SUpZz3hq3uk&googsrc=ai-uk), 
[5] (https://www.reddit.com/r/google_antigravity/comments/1tm4dks/antigravity_20_app_or_new_antigravity_cli/?googsrc=ai-uk), 
[6] (https://antigravity.google/blog/introducing-google-antigravity-cli/?googsrc=ai-uk), 
[7] (https://www.buildmvpfast.com/blog/google-antigravity-2-framework-cli-agent-deployment-2026?googsrc=ai-uk)

---

# Can Google Antigravity do all that Visual Studio Code does?

**No—not as a complete replacement.** 

Even though Antigravity's editor experience is closely related to VS Code 
(and developers often describe its IDE surface as a VS Code fork alongside the official 
Antigravity VS Code extension), they are built around different centers of gravity: 

**VS Code is a general-purpose code editor**, while **Antigravity is an agent-first orchestration platform** 
(desktop app/manager, CLI, and IDE integrations).

### Where Antigravity falls short of VS Code

* **Marketplace & ecosystem parity:** VS Code's strength is decades of third-party extensions, 
niche language servers, hardware/embedded toolchains, and custom UI/workflow plugins. Even when 
an editor surface is VS Code-derived, you shouldn't assume 100% extension compatibility, identical 
setting behavior, or zero friction with specialized plugins.

* **Editor-centric ergonomics & tuning:** If you rely on fine-grained VS Code setups—custom keybindings, 
multi-window/layout quirks, niche debuggers, or tightly coupled OS/container integrations—stock VS Code 
remains the baseline.

* **Scope of the desktop/agent surfaces:** Antigravity's broader value is delegating multi-step work 
(subagents, plans, terminal runs, MCP tools, browser verification), whereas VS Code is where you stay 
in direct manual control of files, diffs, and extensions.

### Where Antigravity actually goes *beyond* VS Code

* **Multi-step agent orchestration:** Spawning subagents, working from interactive plans/artifacts, 
and managing background or scheduled tasks rather than only inline completions.

* **Built-in verification & tool wiring:** Tighter out-of-the-box patterns for MCP servers, 
sandboxed/permissioned terminal execution, and browser-based UI checks.

### The practical setup

You don't have to pick one over the other: keep **VS Code** as your primary editor for everything it 
already does well, and use the **Antigravity extension** (and/or CLI/app) for agentic refactors, research, 
and verification—migrating only if you find you rarely touch VS Code-exclusive tooling.

---
