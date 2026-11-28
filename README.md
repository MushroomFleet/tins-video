# TINS-Video

**A video is the idea. The plan is derived from it.**

TINS-Video is a skill for AI coding assistants that turns a video into an implementation plan. Give it gameplay footage, a screen recording, a product demo or any reference video, and it writes the [TINS](https://thereisnosource.com) plan that would build what the video shows. Once a build exists, it compares the build to the video and writes the next stage.

It is the video-first companion to TINS (There Is No Source), where a README is distributed instead of source code and the model generates the implementation on demand.

---

## What it is for

Some ideas are easier to show than to describe: how a vehicle handles, how a screen flows, how an animation is timed. TINS-Video lets a recording stand in for the written brief.

- **Start a project from footage.** Old gameplay captures, a demo of software that no longer exists, a competitor walkthrough, or a recording of your own prototype.
- **Iterate by comparison.** Record the build, compare it to the reference, approve the proposed changes, and get the next stage plan.
- **Stay model-agnostic.** The skill describes what a good plan contains and leaves the watching to the model. Better video models produce better plans from the same video.

It is not limited to games. Anything a video can show is in scope: an app, a tool, a workflow, a piece of motion design.

---

## How it works

TINS-Video has four modes.

| Mode | When | Output |
|------|------|--------|
| **1. Video → Plan** | No build exists yet | `[projectname]-TINS.md` |
| **2. Compare video to build** | A build exists | A new round in `[projectname]-notes.md` |
| **3. Stage action plan** | Proposals are approved | `stageN-[semantic-name]-action-plan.md` |
| **4. Validate or enhance** | A plan needs checking against the video | A gap report or an improved plan |

The loop looks like this:

```text
video ──> [projectname]-TINS.md ──> build
                                      │
            ┌─────────────────────────┘
            v
  compare build to video ──> notes round ──> approval
            ^                                   │
            │                                   v
          build <── stageN-[semantic-name]-action-plan.md
```

---

## What a video-grounded plan contains

Every plan has the four required TINS sections (Title, Description, Functionality, Technical Implementation) plus three that come from the video:

- **Video Grounding:** what happens in the video, by timestamp, and the requirement each moment leads to.
- **Asset Manifest:** everything visible or audible that must exist, its placeholder, and how it gets replaced later.
- **Open Questions:** what the video could not show, each with a sensible default.

### Principles

- **Tie requirements to moments.** Each requirement points to a timestamp or is marked as an assumption.
- **Say how you know.** Each value is marked as seen, measured or assumed.
- **Placeholders first.** A video contains no assets, so the first build uses primitives, procedural shapes, grey boxes and simple tones. Each asset gets a stable name and size, so a real one can be swapped in later with whatever generation tools you have installed.
- **Keep or reword, per project.** If the video is your own work, on-screen text and names are kept. If it is a reference for something new, the plan describes what the text does and writes new wording.
- **The plan stands alone.** Anyone can build from it without seeing the video.

### Example

A row from a Video Grounding table:

| Timestamp | Observed | Requirement |
|-----------|----------|-------------|
| 01:43–01:56 | Craft crosses the boundary, a 20-second countdown appears, shields recharge behind cover | Soft out-of-bounds timer that allows risky edge retreats |

And a measured value next to an assumed one:

> Shield regen ~55/sec (measured: 0 → 660 between 01:44 and 01:56). Gravity 18–22 m/s² (assumed: tune by feel).

---

## Installation

This repository provides the same skill in three packages. Install one of them, not several.

| File | For | Contains |
|------|-----|----------|
| `tins-video.skill` | Any assistant that loads skill folders | `tins-video/SKILL.md` |
| `tins-video.plugin` | Claude plugin installs | The skill plus a Claude plugin manifest |
| `tins-video-AG.zip` | Google Antigravity plugin installs | The skill plus an Antigravity `plugin.json` |

All three are zip archives and the skill text is identical in each.

### As a skill

Unzip `tins-video.skill` and place the `tins-video` folder where your assistant looks for skills. In Antigravity that is `.agents/skills/` in a workspace. No plugin is needed for this route.

### As a Claude plugin

Open `tins-video.plugin` in Claude and accept the install.

### As a Google Antigravity plugin

Unzip `tins-video-AG.zip`, then install the resulting `tins-video` folder:

```bash
agy plugin validate --strict ./tins-video
agy plugin install ./tins-video
```

### Other models (non-Claude, non-Gemini)

The two plugin packages are specific to Claude and Antigravity. For other models, such as OpenAI's, use the plain skill folder if your tool loads skills. If it does not, pasting the contents of `SKILL.md` in as a system prompt still works, provided the model can take video as input.

### Requirements

You need a model that can take video as input. The TINS skill is a useful companion but is not required.

---

## Usage

Attach or point to a video and ask in plain language:

- "Here's a video, make the plan."
- "Here's footage of an old game, make something original from it."
- "Here's the build, compare it to the video."
- "Approved, write the next stage."
- "Does this plan match the video?"

---

## Related

- [There Is No Source](https://thereisnosource.com): the TINS paradigm and specification.
- [TINS skill](https://github.com/MushroomFleet/TINS-for-Skills): the TINS skill that TINS-Video builds on.
- [TINS Background](https://mushroomfleet.substack.com/p/the-redundancy-that-wasnt): the thinking behind TINS.
- [MushroomFleet on GitHub][github-url]: other TINS projects and skills.

[github-url]: https://github.com/MushroomFleet/

---

## 📚 Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{tins_video_dev,
  title = {TINS-Video: turning video into TINS implementation plans},
  author = {[Drift Johnson]},
  year = {2026},
  url = {https://github.com/MushroomFleet/tins-video-dev},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
