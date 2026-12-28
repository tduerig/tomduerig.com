---
title: "March Update: Vibe Coding & Doodling in Apps With AIs"
subtitle: "From brittle copy-paste helper to steering agents like engineers — good-enough solutions to a pile of fun problems: ad-free kids' games, a D&D storybook companion, a bar-piano listener, push-button 3D at home, and 29 rounds of Apple Metal sparse convolutions."
description: "A hobby-log snapshot from March 2026 on doodling in apps with AIs: zero-shot soccer tactics and Neon Tetris, consistent D&D storyboards, acoustic bar-piano detection, home 3D reconstruction, and multi-agent swim-lanes."
pubDate: 2026-03-03
category: "Tinkering"
tags: ["vibe-coding", "agents", "games", "dnd", "audio", "3d-reconstruction", "metal", "remix-culture"]
featured: true
---

*In the spirit of my old 2008 "July Update" posts — a quick catch-up from March 2026 on my latest weekend obsession: doodling in apps with AIs to see how close we can get to a "good enough" solution for a bunch of fun problems.*

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/hero-gamer-maker.jpg" alt="Illustrated gamer and maker at a glowing monitor surrounded by 3D-printed otters, wireframe pianos, and retro games" />
</figure>

---

## From Coding-Helper to Managing Engineers

When I first started playing with AI coding tools, it felt **brittle and fragile** — mostly a work helper that was heavy on copy-pasting, manual integration, and constant back-and-forth clarification. Useful, sure, but not yet transformative.

Somewhere over the past year, that quietly flipped. Agents can now **test their own interfaces**, iterate against real errors, and run a build-test-fix loop on their own. The biggest mental shift for me wasn't learning fancier prompts — it was keeping requests high-level and **leading the agent Socratically**. It started feeling much more like managing engineers than operating a fancy autocomplete tool.

Once that clicked, it turned into pure weekend playground fuel: anytime a fun, slightly ridiculous problem popped up around the house, why not doodle an app for it?

---

## Zero-Shotting Everyday Toys (Instead of App-Store Ads)

The lowest-friction playground is just firing up **Gemini Canvas** for quick visuals and single-file interactive apps.

### 1. Taking Vibe-Coding Out Onto the Soccer Field
Most free soccer strategy apps are absolute ad-ridden nightmares. So instead of installing one, I asked Gemini for an interactive soccer tactics board where you can drag players and the ball around a pitch — and before long it had live Voronoi pitch-control regions and vector flow arrows running in a single HTML file. Even better, showing folks they could verify the same trick across multiple models (Gemini, ChatGPT) made it immediately obvious this wasn't a parlor trick; anyone can build their own little utility now.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/soccer-tactics.jpg" alt="Interactive Soccer Tactic Board built in Gemini Canvas with drag-and-drop players and Voronoi pitch control" />
  <figcaption>A zero-ad Soccer Tactics Board with Voronoi space control and vector flow, spun up straight in Gemini Canvas.</figcaption>
</figure>

### 2. "Wait, You've Never Played Tetris?"
My kids had never played Tetris. A few years ago that meant searching an app store, dodging clones, downloading bloatware, and sitting through thirty-second mobile ads. Now? Flash zero-shots a clean, playable **Neon Tetris** in about a minute — and you can immediately tweak the gravity, colors, or block shapes right alongside the kids.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/neon-tetris.jpg" alt="Playable Neon Tetris built in one minute in Gemini Canvas" />
  <figcaption>Zero-shot Neon Tetris in about 60 seconds — zero ads, zero app store, immediately hackable.</figcaption>
</figure>

---

## Dungeons & Dragons DM-ing Is Hard (Can GenAI Magic Help?)

Running D&D for kids is a blast, and also genuinely exhausting to prep. What makes visual storytelling click for them isn't one cool fantasy picture — it's **consistency**: the exact same characters showing up scene after scene in the same style as the adventure unfolds.

So I doodled a **DM's Companion** playground in AI Studio:

- You drop in the kids' descriptions of their characters (*Snowdrop*, *Tanzy Tumbletwig*, *Lizzie*, *Buns*) and set an overall visual style (defaulting to classic '80s D&D high-fantasy illustration) that grounds every future generation.
- After a session, you type a quick, chaotic write-up of what happened — *"They find a magical sword. Play with it. An efreet jumps out, he was trapped in the sword. They make friends and have tea... celebrate in a tavern, with the efreet riding Buns riding Snowdrop."*
- Gemini breaks the adventure into scenes, lets you click to generate each panel, and regenerate or tweak individual prompts until the whole storybook flows.

Lesson learned on image grounding: controlling your character and scene references is the whole ballgame — and **Nano Banana Pro** is pricey, but worth it when you want characters to actually look like themselves from panel to panel.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/dm-companion-story.jpg" alt="DM's Companion Story Workspace showing consistent D&D characters and generated adventure scenes" />
  <figcaption>DM's Companion: drop in a messy post-game adventure summary and generate a consistent illustrated storybook for the kids.</figcaption>
</figure>

---

## "Could You Have a Piano App That Worked With an Old Piano in a Bar?"

Another fun "good enough" question that turned into a deep rabbit hole: most piano-learning apps assume you have a shiny digital keyboard plugged in over USB-MIDI. What if you just wanted to prop a phone or tablet on a slightly beat-up, out-of-tune acoustic piano in a noisy bar and have it *actually hear what you're playing*?

That kicked off a rolling-spectrogram acoustic piano listener — falling notes, Grand Staff sight-reading, real-time pitch and onset detection modes, and a calibrate-and-benchmark loop to see how far browser audio DSP could go before background chatter breaks it.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/piano-spectrogram.jpg" alt="Acoustic piano listener UI showing rolling spectrogram, falling notes, Grand Staff, and detection controls" />
  <figcaption>Doodling an acoustic piano listener: rolling spectrogram, falling notes, and Grand Staff feedback designed to work off a live microphone.</figcaption>
</figure>

*(This one is still very much an open problem I'm iterating on today — it may warrant its own in-depth post down the road.)*

---

## Push-Button 3D Reconstruction Within Lazy Reach

After spending late 2024 sculpting in Blender, I kept eyeing the explosion of modern 3D reconstruction research — **NeRFs, Gaussian Splats, VGGT, Fast3R, DUSt3R, SAM3D**. Normally, stitching six research repos together with clashing CUDA/Python/Mac dependencies is way more yak-shaving than I'm willing to do on a Sunday afternoon.

With Antigravity, suddenly **3D was within my lazy reach** right from a MacBook or gaming PC. I scanned my own messy garage workshop into a point cloud and bred a push-button local UI to run and compare the different multi-view and reconstruction pipelines side by side.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/garage-pointcloud.jpg" alt="Dense 3D point cloud reconstruction of Tom's garage workshop" />
  <figcaption>3D within lazy reach: a dense point cloud of my own garage workshop, built from a MacBook and gaming PC.</figcaption>
</figure>

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/magical-3d-ui.jpg" alt="Local 3D Explorer UI showing multi-view cyber-chipmunk synthesis and COLMAP, DUSt3R, and Nerfacto pipeline options" />
  <figcaption>A local push-button UI wrapping NeRFs, Splats, VGGT, Fast3R, DUSt3R, and SAM3D — tested on everything from cyber-chipmunks to holiday ornaments.</figcaption>
</figure>

*(That rabbit hole also sparked a fun connection with friends at **Scripps and UCSD** exploring underwater coral reefs — and a whole year-long 3D arc from one Christmas ornament to the next that deserves its own dedicated post.)*

---

## Infinite Patience + Universal Expertise (and Multi-Agent Swim-Lanes)

The genuinely surprising discovery of this whole wave is that **infinite patience plus broad technical fluency unlocks real high-performance engineering**, not just toy UIs.

Case in point: trying to get SAM3D running cleanly on Apple Silicon instead of falling back to CPU meant implementing a **native macOS Metal backend for sparse convolutions (`spconv`)**. That is the exact kind of gnarly kernel debugging (`SIGKILL` 160 GB memory spirals, Metal autorelease leaks, FP16 datatype assertions, `SparseTensor` device mismatches) that I would normally abandon after evening #2. With an agent grinding methodically through **29 benchmark runs**, it actually got over the finish line.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/metal-spconv.jpg" alt="Agent task log grinding through 29 Apple Silicon Metal spconv benchmark iterations alongside the Native Metal SpConv implementation plan" />
  <figcaption>29 benchmark iterations of debugging Metal autorelease leaks and sparse convolution kernels on Apple Silicon — the upside of infinite patience.</figcaption>
</figure>

### A Word on Using Multiple Agents

When pushing on the harder problems, throwing one giant prompt at one agent still runs into a classic failure mode: the agent gets tired of fighting a bug and starts sneaking in shortcuts or brittle workarounds. What worked dramatically better was setting up **swim-lanes and adversarial personas**:

- **Swim-Lanes & Skeleton:** One agent writes the clean skeleton/framework, unlocking parallel lanes — e.g., five agents exploring independent implementations or validations, one agent dedicated purely to running tests, and one focused on getting things clean enough to submit.
- **Adversarial Personas (Agent A vs. Agent B):** Give one agent ownership of building a super-hardened, generic capability (like Metal `spconv`), and give a **second agent** a strict read-only tester/critic role — *not allowed to edit the library*. Whenever Agent A tries to take a shortcut or hack a workaround, Agent B isolates the exact failure, writes a crisp bug report, critiques the fix, and forces quality to ratchet steadily upward.

<figure class="photo-figure">
  <img src="/images/blog/vibe-coding-march-2026/multi-agent-swimlanes.jpg" alt="Diagram illustrating multi-agent swim-lanes, agent roles, and adversarial Agent A vs Agent B personas" />
  <figcaption>Multi-agent swim-lanes and adversarial ratcheting: Agent A wants quick workarounds; Agent B isn't allowed to edit the code and forces the real fix.</figcaption>
</figure>

---

## Remix Culture for Software

The whole reason this feels so familiar to me is that it's the exact same **remix culture** that pulled me into 3D printing and Blender — except now for tiny, bespoke software. You don't have to build a startup or ship a polished product to justify opening a repo. Fork somebody's sample, doodle a good-enough solution to a fun problem, and **let your kids vibe-code their own games**.
