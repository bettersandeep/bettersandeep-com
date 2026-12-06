+++
title = "Side Projects"
description = "Things I build outside work: macOS utilities, AI agent tools, a SQL engine and a game."

[[projects]]
name = "lekha"
image = "images/projects/lekha.webp"
alt = "lekha live page: a SQL script with GROUP BY, Run in your browser and Run on the Raspberry Pi buttons, and a side-by-side Same answer as SQLite result"
summary = "A small SQL database in Rust that matches SQLite on 98.31% of SQLite's 5.9M test records, with 0 wrong answers on 16,000 random queries. Supports tables, indexes, joins, subqueries and transactions. Written by AI agents, reviewed by Qodo, and live in WebAssembly or on my Raspberry Pi 5."
stack = ["Rust", "WebAssembly", "Qodo"]
repo = "https://github.com/bettersandeep/lekha"
page = "projects/lekha/"
links = [
  { label = "Try in browser", url = "https://bettersandeep.github.io/lekha/" },
  { label = "Run on Pi", url = "https://lekha.bettersandeep.com/" },
]

[[projects]]
name = "yantra"
image = "images/projects/yantra.webp"
alt = "yantra referee output in a terminal, finding a removed assertion and a deleted test"
summary = "A factory that makes software factories, powering lekha. A spec and a test suite go in; failing tests become tickets, coding agents make them pass, Qodo reviews each pull request, and a referee catches weakened tests and out-of-scope edits before a merge."
stack = ["Go", "GitHub", "Qodo"]
repo = "https://github.com/bettersandeep/yantra"

[[projects]]
name = "Grimoire"
image = "images/projects/grimoire.webp"
alt = "Grimoire banner: every number in the answer has a receipt"
summary = "Hermes Agent plugin (in the official catalog) to ask your data files anything. DuckDB answers with one SQL query, every number in the reply is checked against the results, and a Data page gives charts and data health with 0 tokens. Now v0.30.0 with 2x–8x faster attach and profiling."
stack = ["Python", "DuckDB", "Hermes"]
repo = "https://github.com/bettersandeep/grimoire"
page = "projects/grimoire/"

[[projects]]
name = "pragmatic"
image = "images/projects/pragmatic.webp"
alt = "pragmatic board with a sign-in flowchart drawn from a Mermaid diagram"
summary = "Self-hostable diagram workspace: boards, flowcharts, mind maps, wireframes, tasks and docs, with live editing and an MCP server so Claude can draw on your board."
stack = ["TypeScript", "MCP", "Docker"]
repo = "https://github.com/bettersandeep/pragmatic"

[[projects]]
name = "Scotta"
image = "images/projects/scotta.webp"
alt = "Scotta app icon"
summary = "Small, fast battery charge limiter for Apple Silicon Macs. Charge limit, sailing, heat protection, MagSafe LED control, battery stats and a CLI for Shortcuts."
stack = ["Swift", "macOS"]
repo = "https://github.com/bettersandeep/scotta"

[[projects]]
name = "Lumo"
image = "images/projects/lumo.webp"
alt = "Lumo menu bar menu setting a WiZ bulb to green"
summary = "Control WiZ smart bulbs from the macOS menu bar over the local network. Brightness, colour, scenes, presets and schedules, with no cloud account."
stack = ["Swift", "macOS"]
repo = "https://github.com/bettersandeep/lumo"

[[projects]]
name = "Awara"
image = "images/projects/awara.webp"
alt = "Awara pixel-art board in combat, with party cards and the narrator's story log"
summary = "Pixel-art d20 SRD tabletop game where Claude agents play the narrator and your party. Real dice rules, animated combat and a voiced story."
stack = ["TypeScript", "Claude"]
repo = "https://github.com/bettersandeep/awara"
+++

Things I build outside work.
All of them are open source.
