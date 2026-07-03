# Long Dialogue Structure

Use for 20-60 second 文戏 with multiple lines. Seedance 2.0 generates up to 15 seconds per prompt, so long scenes must be split into copy-ready chunks. The goal is not to write more micro-expression details, but to divide the scene into emotional turns and convert each turn into one independent prompt.

## Core Principle

```text
One scene = 3-5 emotional turns.
Each turn = new information + changed power/emotion + specific voice/facial behavior.
Each Seedance prompt = max 15 seconds, complete enough to paste directly.
```

Do not output one 30-60 second prompt. Split the scene into 10-15 second chunks. Each chunk should include its own subject, setting, camera, performance task, dialogue, timeline, voice delivery, and negative constraints.

Do not describe every second with new facial details in long scenes. Seedance prompts become noisy. Anchor each chunk with the dominant performance task.

## Chunking Rule

```text
5-15s scene: 1 Seedance prompt
16-30s scene: 2 Seedance prompts
31-45s scene: 3 Seedance prompts
46-60s scene: 4 Seedance prompts
```

Every chunk should be named by dramatic function, for example:

```text
Prompt 1: Cold return / first caring line
Prompt 2: Refusal cracks / second caring line
Prompt 3: Saying "Mom" / accepting the soup
Prompt 4: Old bowl memory / quiet return home
```

## 30-Second Structure

```text
Prompt 1, 0-15s: Establish controlled state; first line or trigger lands; character masks the reaction.
Prompt 2, 15-30s: Second line raises pressure; key line changes the relationship; final reply or silence leaves residue.
```

## 45-60 Second Structure

```text
Prompt 1, 0-15s: Situation and emotional mask; first trigger lands.
Prompt 2, 15-30s: First exchange develops; subtext appears; micro-expression leaks.
Prompt 3, 30-45s: Key sentence or action breaks the mask, shifts power, or opens intimacy.
Prompt 4, 45-60s: Aftershock; final image or final line with residue.
```

## Copy-Ready Chunk Template

```text
Seedance prompt [number] / [duration]:
[shot type and continuity from previous chunk]. [subject and scene]. [lighting and mood].

Scene beat:
[what changes in this chunk]

Performance task:
[emotional mechanism for this chunk only]

Dialogue and voice:
[lines in this chunk, with voice behavior]

Timeline:
0-[duration]s: [chunk-local timeline]

Key details:
[micro-expression anchors]

Negative constraints:
[chunk-specific exclusions]
```

## Shot Strategy

- For micro-expression-first scenes, keep one locked close-up and use off-camera voice.
- For relationship scenes, use a stable two-shot or over-the-shoulder; avoid frequent cutting.
- For confrontation, use stillness and eye contact rather than camera push-ins.
- For farewell, keep the final line in close-up and let silence hold.
- For long scenes, specify "no rapid cuts" instead of "no cuts" if the user wants production coverage.
- Preserve visual continuity between chunks: same actors, wardrobe, props, lighting, emotional residue, and screen direction.

## Line Economy

Good 文戏 lines are often short. Prefer lines that carry subtext:

- "Eat first."
- "You're late."
- "I know."
- "Take care."
- "Is that what you want?"
- "Then don't look back."
- "I saved it for you."
- "You already knew, didn't you?"

When the line is ordinary, use the performance timeline to reveal the real emotion.

## Multi-Character Rules

- Name the emotional subject of the shot.
- Give supporting characters simpler performance instructions.
- Avoid making both actors cry, smile, or shout at the same time unless that is the point.
- Use reactions after lines: the most important acting often happens after hearing, not while speaking.
