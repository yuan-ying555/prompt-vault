# Industrial Rules

Use this file for production discipline. These rules keep Seedance 2.0 文戏 prompts uploadable, complete, and repeatable.

## Red Lines

1. **Group max 15 seconds**: every Seedance group must be 15 seconds or less.
2. **Group timecode resets**: every group starts at `00:00`; never write cross-group cumulative timecodes such as `00:15-00:30`.
3. **Group is standalone**: each group must repeat the needed character, location, prop, emotional residue, dialogue, voice, and negative constraints.
4. **Dialogue must be extracted first**: do not write final prompts before identifying every spoken or off-camera line.
5. **Dialogue wording must be preserved** unless the user explicitly asks to rewrite it.
6. **Do not compress speech unnaturally** to fit a group; split the group instead.
7. **Dialogue cannot consume the whole group**: 文戏 needs silence, reaction, and micro-expression time.
8. **Abstract emotion must be translated** into camera-visible and audio-visible behavior.
9. **Negative constraints must be layered** instead of copied as one generic list.
10. **Final output labels must be Chinese**: use Chinese field names for copy-ready output.
11. **Shot size and camera strategy must serve the drama**: do not repeat the same fixed close-up for every group unless it is an acting test.
12. **Group-internal shots must be motivated**: use multi-shot only when reaction, prop, gaze, or spatial relation needs it.

## Dialogue Timing

Use a light estimate unless the user provides exact voice duration. Always perform this estimate before final group output.

```text
slow emotional line: 3.0-3.5 Chinese characters/second
normal dialogue: 4.0-4.5 Chinese characters/second
tense or urgent line: 4.8-5.2 Chinese characters/second
```

Rules:

- Group dialogue duration must leave room for silence, reaction, and micro-expression.
- For emotional 文戏, target dialogue time at **40%-65%** of group duration. Keep **35%-60%** for silence/reaction.
- For a 15s 文戏 group, ideal dialogue time is about **6-9.5s**. Over **10s** is risky; over **11s** usually requires splitting.
- If a group has over **32-38 Chinese characters** of slow emotional dialogue, consider splitting.
- If a group has over **45-55 Chinese characters** of normal or tense dialogue, consider splitting unless the scene intentionally uses fast argument.
- For 文戏, silence and reaction are part of the scene; do not fill all 15 seconds with speech.
- Off-camera dialogue still counts toward group time.

## Dialogue Budget Table

```text
Group length 8s:  dialogue target 3-5s, risky over 5.5s
Group length 10s: dialogue target 4-6.5s, risky over 7s
Group length 12s: dialogue target 5-8s, risky over 8.5s
Group length 15s: dialogue target 6-9.5s, risky over 10s, split over 11s
```

When a group is risky, either:

- split it into another group,
- remove nonessential lines only if the user permits rewriting,
- or convert one line into a silent reaction if the original script allows it.

Never solve the problem by forcing unnaturally fast delivery.

## Group Packaging

Each group should include:

```text
Group title
Continuity state
Continuity anchors
Dialogue allocation + estimated speech time
Global scene style
Shot strategy
Group-internal shots
Scene beat
Opening frame / Ending frame
Performance task
Dialogue
Timeline from 00:00
Voice delivery
Sound design
Key performance details
Layered negative constraints
Video duration
```

Final Chinese field names:

```text
第N组 / 时长
组标题
连续性状态
连续性锚点
台词预算
全局画面风格
镜头策略
组内分镜
本组剧情
开头画面 / 结尾画面
动作线
表演任务
台词
时间轴
声音语气
声音设计
关键表演细节
负面约束
视频时长
```

## Continuity State

Because Seedance does not know previous groups, repeat the essentials:

- same actor identity and age range
- same wardrobe
- same location and time
- same key prop
- inherited emotional residue
- current body position
- camera strategy

Example:

```text
Continuity state: same old dining room at night; daughter still in her coat at the table; the warm soup bowl is now in front of her; her eyes are already wet but no tears have fallen.
```

## Continuity Anchors

Use anchors to reduce AIGC drift between independently generated groups.

```text
Character anchor: age range, gender, face impression, hairstyle, wardrobe.
Location anchor: room type, time, lighting source, layout, color temperature.
Prop anchor: object identity, position, material, state.
Emotion anchor: exact residue carried from previous group.
Opening frame: what the first frame must show.
Ending frame: what the last frame must hold for the next group.
```

Rules:

- Repeat only anchors that affect continuity; do not overdescribe.
- Keep the emotional subject explicit: "primary emotional subject is [character]".
- Supporting characters should have minimal actions unless the scene requires otherwise.
- If a prop carries emotion, preserve its position and state across groups.

Example:

```text
Continuity anchors:
Character: daughter, late 20s, dark coat still on, restrained face, eyes already moist.
Location: old dining room at night, one warm yellow table lamp, plain wooden table.
Prop: old soup bowl, white ceramic, now warm and placed near daughter's hands.
Opening frame: daughter looking down at the bowl.
Ending frame: daughter holding the bowl with both hands, eyes wet but no tears falling.
```

## Layered Negative Constraints

Use three layers:

```text
Base: no subtitles, no watermark, no face deformation, no random camera movement, no extra characters.
Scene type: [family/romance/confrontation/etc.] specific failure modes.
This group: what must not happen in this exact beat.
```

Examples:

- Family scene: avoid melodrama, instant crying, forced hug, over-sentimental acting.
- Romance scene: avoid instant confession, idol-drama exaggeration, sudden kiss or hug.
- Confrontation: avoid shouting too early, villain grin, wild gestures.
- Silent reaction: avoid added dialogue, cuts away, blank face without progression.

## Single-Shot vs Multi-Shot Choice

Seedance groups are max 15 seconds. Choose one mode per group:

```text
Mode A: single-shot group
Best for: micro-expression, suppressed emotion, one uninterrupted reaction, acting test.
Risk: visually flat if repeated across many groups.

Mode B: 2-shot group
Best for: line -> receiver reaction, face -> prop, speaker -> listener, distance -> closeness.
Risk: continuity drift if both shots overdescribe different spaces.

Mode C: 3-shot group
Best for: setup -> prop/action -> emotional residue, or face -> hand/object -> face.
Risk: too busy for subtle acting; use only when visual logic is clear.
```

Selection rules:

- Use **single-shot** for the first emotional crack or when the face must not be interrupted.
- Use **2-shot** when the key line is spoken by one character but the emotion belongs to the listener.
- Use **2-shot or 3-shot** when a prop carries the emotional turn.
- Use **multi-shot** when the group has over 20 Chinese characters of dialogue and needs visual rhythm.
- Avoid more than 3 shots in one 15-second 文戏 group unless the scene is intentionally urgent.

Group-internal templates:

```text
单镜到底：
镜头1【00:00-00:15】[景别/机位/运镜]
  阶段1【00:00-00:05】...
  阶段2【00:05-00:10】...
  阶段3【00:10-00:15】...

两镜反应：
镜头1【00:00-00:06】[说话者或关系距离]
镜头2【00:06-00:15】[接收者反应，情绪真正发生]

两镜道具：
镜头1【00:00-00:05】[手/道具/动作特写]
镜头2【00:05-00:15】[人物脸部反应或关系变化]

三镜情绪转移：
镜头1【00:00-00:04】[关系空间或说话者]
镜头2【00:04-00:08】[道具/手/视线落点]
镜头3【00:08-00:15】[接收者脸部余味]
```

Key rule: 台词谁说，不代表镜头拍谁。关键句通常拍听的人。

## Output Templates

### Acting Test Template

Use this for micro-expression tests and clean Seedance 2.0 close-up experiments.

```text
Fixed camera, frontal extreme close-up of [age/gender/identity] Chinese actor, dark minimal background, face occupies about 80% of the frame, no props, no environmental details. The camera is completely static, no zoom, no pan, no cut.

Soft frontal key light illuminates the face, subtle catchlight in the eyes, clear facial detail, dark blurred background.

Total duration: [duration].

Performance task:
[character starts from neutral/low emotion]. Because [trigger event], the emotion must progress through [mechanism]. Do not jump directly to [final emotion].

Timeline:
[time-coded beats]

Key performance details:
[eyes, mouth, breath, jaw/chin, throat, tears/smile/pressure]

Negative constraints:
Do not [emotion too early]. Do not exaggerate, deform the face, turn the head, lower the head, use body movement, move the camera, cut the shot, add subtitles, add props, or use theatrical overacting.
```

### 15-Second Production Group Template

Use this for any Seedance production output. For scenes longer than 15 seconds, repeat this template for each group.

```text
第[number]组 / [duration, max 15s]:
组标题：[dramatic function]
连续性状态：[what this group inherits; repeat key actor, wardrobe, location, prop, emotional residue]
连续性锚点：[character, wardrobe, location, prop, opening frame, ending frame]
台词预算：[lines in this group; estimated speech time; remaining reaction/silence time]

全局画面风格：
[camera and continuity]. [character description]. [location and dramatic situation]. [lighting and mood].

镜头策略：
[shot size, camera movement, subject priority, and why this strategy fits the beat]

组内分镜：
[single-shot or multi-shot plan with local timecodes; use 镜头1/镜头2 when needed]

本组剧情：
[what this group covers, and what emotional state it inherits from the previous group]

开头画面 / 结尾画面：
[opening frame] / [ending frame]

动作线：
[visible action chain for this group, such as look -> avoid -> grip -> raise eyes]

表演任务：
[trigger + inner conflict + target state for this group]

台词：
[only the lines used in this group]

时间轴：
00:00-[duration]:
[time-coded acting, line delivery, and facial changes]

声音语气：
[volume, pace, breath, pauses, stress, ending tone for lines in this group]

声音设计：
[environment bed, prop sound, silence point, BGM control if useful]

关键表演细节：
[micro-expression anchors for this group]

负面约束：
基础：[quality/facial/camera basics]
类型：[family/romance/confrontation/etc.]
本组：[group-specific exclusions]

视频时长：[duration]
```

## Final Quality Check

Required signals:

- Each Seedance group is <=15 seconds and starts at 00:00.
- Each group is self-contained and can be pasted into Seedance alone.
- All dialogue has been extracted and assigned to a group.
- Each group has a visible dialogue budget: estimated speech time and remaining reaction/silence time.
- Each group has continuity anchors: character, wardrobe, location, prop, opening frame, ending frame.
- Each group has a visible action line or intentional stillness decision.
- Each group uses Chinese output field labels.
- Shot strategy changes when emotional function changes; repeated fixed close-ups must be intentional.
- Each group has a clear single-shot or multi-shot choice.
- Multi-shot groups have motivated cuts based on reaction, prop, gaze, or relationship shift.
- Dialogue generally stays within 40%-65% of group duration unless intentionally fast.
- The scene has a clear trigger event, inner conflict, and earned emotional progression.
- Facial details include at least eyes, mouth, breath, and jaw/chin or throat.
- Dialogue voice direction uses sound behavior, not only emotion labels.
- Sound design supports the scene with room tone, prop sound, silence, or explicit no-BGM control when useful.
- Negative constraints are layered: base + scene type + current group.
- For two-person scenes, the primary emotional subject is clear.

Final pass questions:

1. Could each group be copied into Seedance without reading previous groups?
2. Are all original dialogue lines preserved?
3. Does any 15-second group have over 10 seconds of dialogue? If yes, split or justify.
4. What object, space, or action carries the emotion besides the face?
5. What should the last frame hold?
6. Is there unnecessary BGM or a missing silence point?
7. Are all output field labels in Chinese?
8. Does this group need a different shot size or camera strategy from the previous group?
9. Is this group better as single-shot, 2-shot, or 3-shot?
10. If it cuts, what motivates the cut?

## Failure Repair

When the user reports a bad generation, diagnose the failure and rewrite only the necessary prompt section.

```text
Problem diagnosis:
[brief reason]

Targeted fix:
[what to change]

Rewritten prompt section:
[only the improved timeline, voice delivery, constraints, or anchors]
```

Common repairs:

- **Emotion appears too early**: add neutral start, cognitive pause, and delay tears/smile/shouting until a target timestamp.
- **Acting looks fake**: replace broad emotion labels with eyes, lips, breath, jaw, throat, and restrained real-life acting.
- **Face deforms**: reduce intensity; avoid "scream", "hysterical", "face twisted"; add natural human facial proportions.
- **Camera moves or cuts too much**: add fixed camera, single continuous shot, or stable shot type with no rapid cuts.
- **Body movement steals the scene**: keep performance in face, breath, hands, stillness; forbid large body movement.
- **Dialogue feels flat**: add volume, pace, breath, pause, stress, ending tone, and punctuation acting.
- **Voice-face mismatch**: align each line with a visible state; decide if mismatch is an intentional mask.
- **Scene becomes too melodramatic**: end at almost crying, empty voice, or restrained behavior instead of full collapse.
- **Not emotional enough**: clarify what the character realizes; add one precise body reaction and a before/after contrast.

## Output Discipline

- Do not output internal analysis unless the user asks.
- Final prompts should be copy-ready.
- If the user asks for a long scene, output a continuity plan and numbered Seedance groups.
- If the user asks for only one group, give only that group.
