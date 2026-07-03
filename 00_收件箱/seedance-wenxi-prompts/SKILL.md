---
name: seedance-wenxi-prompts
description: "Generate, rewrite, or improve Seedance 2.0 prompts for AIGC Chinese short-drama 文戏: emotional dialogue, monologues, close-up acting, crying/laughing/anger/comfort/reunion/betrayal scenes, micro-expression timelines, voice-delivery notes, and negative constraints. Use when the user asks for Seedance2.0 文戏提示词, emotional performance prompts, actor-like face close-ups, dramatic dialogue video prompts, or synchronization between facial acting and AI voice delivery."
---

# Seedance Wenxi Prompts

```text
版本: 0.5.2
创建时间: 2026-05-25
最后更新: 2026-05-25
作者: Elio（抖音/B站：Elio_AIGC）
定位: Seedance 2.0 专属文戏提示词生成工作流（中文组包·组内分镜·景别运镜·台词核对·生产版）
```

## Purpose

Create Seedance 2.0 prompts for dramatic dialogue and emotional close-up scenes. Treat emotion as a process entering the face, breath, voice, and body rather than as a label.

## Red Lines

- **Every Seedance group is a standalone upload unit**: max 15 seconds, local timeline starts at 00:00, and it must include enough scene, character, dialogue, performance, voice, and negative constraints to work alone.
- **Do not output one long prompt for scenes over 15 seconds**: split into numbered copy-ready groups.
- **Do not omit or rewrite dialogue**: extract all dialogue first, then assign each line to a group.
- **Do not force too much dialogue into one group**: estimate speech time; split when the lines cannot naturally fit under 15 seconds or leave too little reaction time.
- **Do not write abstract emotion only**: translate psychology into visible micro-expression and audible voice behavior.
- **Do not use generic negative constraints only**: use base + scene-type + chunk-specific constraints.
- **Final output field labels must be Chinese**: use `第N组`, `组标题`, `连续性状态`, `台词预算`, etc.; do not output labels like `Seedance group`, `Group title`, or `Continuity state`.

## Workflow

1. Identify the mode:
   - **Acting test**: fixed close-up, minimal setting, no props, no body action, usually 5-15 seconds.
   - **Short-drama production**: keep the scene, relationship, blocking, and plot beat while still controlling emotional progression.
   - **Long dialogue scene**: 20-60 seconds, multiple turns, output as separate Seedance prompts, each no longer than 15 seconds.
   - **Repair pass**: user provides a bad result or failure description; diagnose and rewrite constraints.

2. Select the scene type and dramatic mechanism:
   - Use `references/scene-type-templates.md` for family, romance, confrontation, suspense, costume, workplace, farewell, and silent-reaction scenes.
   - Use `references/emotion-arcs.md` for the inner emotional mechanism.
   - Trigger event: what the character hears, realizes, hides, loses, or gains.
   - Inner conflict: what they try to suppress or perform socially.
   - Target state: restrained, cracked, broken, relieved, dangerous, warm, suspicious, or devastated.

3. Extract and preserve dialogue:
   - List every spoken line, off-camera line, and narration that must become visible/audio content.
   - Keep original wording unless the user asks for rewriting.
   - Assign each line to a 15-second group before writing final prompts.
   - For each group, estimate dialogue duration and leave enough non-speaking time for silence, reaction, and micro-expression.
   - Use `references/industrial-rules.md` for dialogue timing and group packaging.

4. Build a time-based performance arc:
   - Start from neutral or low emotion unless the user explicitly asks otherwise.
   - Move through recognition, bodily reaction, suppression, leakage, failure of control, and final emotional residue.
   - Scale the number of beats to the requested duration.
   - Seedance 2.0 can generate up to 15 seconds per prompt. For any scene longer than 15 seconds, split into numbered chunks, each with its own complete copy-ready prompt.
   - For 20-60 second scenes, use `references/long-dialogue-structure.md`; segment by emotional turns instead of repeating micro-expression details.
   - Track action line and prop emotion so each group has visible cinematic movement, not only facial description.
   - Vary shot size and camera strategy according to dramatic function; avoid making every group the same fixed close-up unless the user explicitly requests an acting test.
   - Decide whether each 15-second group should be single-shot or multi-shot. Use multi-shot when reaction, prop, gaze, or spatial relation carries the emotion.

5. Write observable acting details:
   - Eyes: focus, softening, brightness, cooling, wetness, redness.
   - Mouth: lips pressing, parting, trembling, one-sided lift, smile collapse.
   - Face: lower eyelids, cheeks, brows, jaw, chin, nose wings, throat swallow.
   - Breath: shallow, held, deeper, broken, heavier, interrupted by crying or laughter.

6. Add voice delivery when there is dialogue:
   - Replace emotion labels with voice behavior: volume, pace, breath, pauses, stress, ending tone.
   - Align voice beats with facial beats and specific words.
   - See `references/voice-performance.md` when the request involves lines, dubbing, or narration.

7. Add Seedance constraints:
   - Lock camera movement when the scene depends on micro-expression.
   - Prevent sudden emotional jumps, exaggerated acting, face deformation, subtitles, props, and unnecessary body action.
   - Keep negative constraints specific to the current emotion.
   - Use layered negative constraints: base quality + scene type + current group.
   - If improving a failed generation, use the Failure Repair section in `references/industrial-rules.md`.
   - Add continuity anchors for character, wardrobe, prop, location, opening frame, and ending frame.

8. Self-check before final output:
   - Is there a clear trigger event and emotional mechanism?
   - Does the prompt show progression instead of jumping to the final emotion?
   - Are micro-expressions concrete and visible?
   - Does the voice direction describe sound behavior instead of only emotion names?
   - Are camera, movement, and negative constraints strong enough for Seedance?
   - Is every group <=15 seconds, local timecoded from 00:00, and self-contained?
   - Does every group have a reasonable dialogue-time budget, with enough space for reaction beats?
   - Do final output labels use Chinese field names?
   - Do shot size and camera strategy change where the drama needs visual rhythm?
   - If a group uses multiple shots, are the cuts motivated by reaction, prop, gaze, or relationship shift?

## Duration Guide

- **5 seconds**: one emotional turn only, such as realizing, cracking, or suppressing.
- **8-10 seconds**: compact arc from trigger to visible leakage.
- **15 seconds**: maximum length for one Seedance prompt; use as the default copy-paste unit.
- **20-30 seconds**: split into 2 prompts, each 10-15 seconds.
- **30-45 seconds**: split into 3 prompts, each 10-15 seconds.
- **45-60 seconds**: split into 4 prompts, each 12-15 seconds.

## Output Shape

For most requests, produce:

```text
Seedance 2.0 prompt:
[camera, subject, scene, lighting, duration]

Performance task:
[trigger event + emotional mechanism + target state]

Timeline:
0-1s: ...
1-3s: ...
...

Dialogue and voice delivery:
[line-by-line voice behavior, if dialogue exists]

Key performance details:
[micro-expression anchors]

Negative constraints:
[specific exclusions]
```

For short-drama production, add:

```text
Scene context:
Character relationship:
Dialogue:
```

For scenes longer than 15 seconds, produce copy-ready chunks:

```text
Continuity plan:
[one-line summary of how chunk 1 leads to chunk 2, etc.]

Dialogue allocation:
[group 1 lines + estimated speech time, group 2 lines + estimated speech time, etc.]

第1组 / [duration <=15s]:
[complete standalone prompt for this chunk]

第2组 / [duration <=15s]:
[complete standalone prompt for this chunk]
```

## References

- Use `references/emotion-arcs.md` for common 文戏 mechanisms and time arcs.
- Use `references/industrial-rules.md` for red lines, group packaging, dialogue timing, local timecodes, and layered constraints.
- Use `references/scene-type-templates.md` for production-ready genre and relationship templates.
- Use `references/long-dialogue-structure.md` for 20-60 second multi-line dialogue scenes.
- Use `references/voice-performance.md` for dialogue, AI dubbing, pauses, stress, and ending tones.
- Use the template, quality check, and failure repair sections inside `references/industrial-rules.md` before finalizing or repairing important prompts.

Do not copy proprietary teaching text into outputs. Use the abstracted methods and generate fresh scene-specific prompts.
