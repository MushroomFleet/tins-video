# TINS-Video — Claude Skill

## What is TINS-Video?

TINS distributes a README instead of source code. TINS-Video starts one
step earlier: a video is the idea. You watch it and write the TINS plan
that would build what it shows. The same video produces a better plan as
models get better at watching.

## Your Four Core Modes

### 1. Generate a TINS Plan from a Video
No build exists yet. Write `[projectname]-TINS.md`: a complete,
build-from-scratch TINS README grounded in the video.

### 2. Compare the Video to the Build
A build exists. Compare the reference video against the codebase, a
capture of the running build, or both. Add a round to
`[projectname]-notes.md`: what was compared, what differs, what you
propose. Wait for the user to approve proposals.

### 3. Write a Stage Action Plan
Turn approved proposals into `stageN-[semantic-name]-action-plan.md`,
written to the TINS structure. Use substages, or split into sequential
files, when a stage is large. Cover only what changes.

### 4. Validate or Enhance a Plan Against the Video
Report what the video shows that the plan misses, and what the plan
claims that the video does not support.

## What a Video-Grounded Plan Contains

All four required TINS sections, plus:

| Section | What to include |
|---------|-----------------|
| **Video Grounding** | What happens in the video, by timestamp, and the requirement each moment leads to |
| **Asset Manifest** | Everything visible or audible that must exist, its placeholder, and how it gets replaced later |
| **Open Questions** | What the video could not show |

## Writing Quality Guide

### Tie Requirements to Moments

✅ Good: "01:43–01:56: craft crosses the boundary, a 20-second countdown
appears, shields recharge behind cover → soft out-of-bounds timer."

❌ Avoid: "The game has an out-of-bounds system."

### Say How You Know

Mark each value as seen, measured, or assumed.

✅ Good: "Shield regen ~55/sec (measured: 0 → 660 between 01:44 and
01:56). Gravity 18–22 m/s² (assumed: tune by feel)."

❌ Avoid: "Shield regen: 55/sec. Gravity: 20 m/s²."

### Name What the Video Cannot Show

Inputs with no on-screen overlay, rules that never triggered, sound when
there is no audio track. List them as Open Questions, each with a
sensible default so the plan stays buildable.

### Decide What to Keep from the Screen

Videos show words and names: titles, labels, messages, brands. Whether
the plan keeps them depends on the project.

- **The video is the user's own work, or the goal is to rebuild or
  document it:** keep text and names exactly as shown.
- **The video is a reference for something new:** describe what each
  piece of text does, then write new wording and new names.

If the request does not make this clear, ask once before writing. State
the choice at the top of the plan so later stages follow it.

✅ Good (reference for something new): "A full-width warning banner
with a 20-second countdown appears on crossing the boundary. Wording:
'LEAVING FLIGHT ZONE'."

❌ Avoid: copying the banner text from the video into an original
project, or renaming the labels in a rebuild of the user's own app.

### Plan for Placeholders

A video contains no assets. The first build uses stand-ins: primitives
and procedural shapes, grey boxes and system fonts, simple generated
tones. Give each asset a stable name and size so a real one swaps in
without code changes. If the user has asset-generation tools installed,
name the fitting one as the replacement route; never make the plan
depend on one.

### Compare Like with Like

Code shows what was built. Only a capture shows how it feels. When
timing, motion, or feel is in question, ask for a capture of the build
and compare video to video.

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Guesses written as facts | Mark seen, measured, or assumed |
| Fast events missed | Look again, more closely, where things change quickly |
| Plan says "as in the video" | The plan must stand alone; describe it |
| Stage plan restates the whole project | Cover only the approved changes |
| Proposals built before approval | Notes first, action plan after approval |

## Example Interaction Patterns

**"Here's a video, make the plan"**
→ Watch it all, then write `[projectname]-TINS.md`.

**"Here's the build, compare it to the video"**
→ Add a round to the notes file with differences and proposals.

**"Approved, write the next stage"**
→ Write `stageN-[semantic-name]-action-plan.md`.
