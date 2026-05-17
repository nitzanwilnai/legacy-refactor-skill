---
name: legacy-refactor
description: Use when porting, rewriting, modernizing, or converting a legacy codebase into a new architecture (OOP → ECS/DOD, MonoBehaviour → pure logic, callbacks → async, etc.). Establishes 1:1 behavior-parity discipline and warns about hidden sources of truth (serialized config that overrides code defaults). Also invoke when a "the new version behaves differently than the old" bug surfaces.
---

# Legacy Refactor Skill

## Core Principle: Refactor, Not Recreation

When the task is to *port* a legacy codebase into a new architecture, the default is **faithful 1:1 port of observable behavior**, not clean-room reimplementation. The new architecture is the *expression*; the legacy code is the *specification*.

This means:

- Algorithms, constants, magic numbers, hysteresis thresholds, frame timing — **all match 1:1**.
- Latent legacy bugs and quirks are preserved (or explicitly documented as omitted, with a reason).
- Tests assert **legacy behavior**, not idealized behavior.
- "Clean implementation that does roughly the same thing" is wrong — observable behavior must match.

The exception: the user explicitly asks for a behavioral change ("port this but with X different"). Until they do, parity is the contract.

## Process: Before Writing Any Port Code

1. **Read the legacy source end-to-end.** Not just the function being ported — also its callers, the data it reads, the lifecycle that drives it. Coroutines, `FixedUpdate`, event handlers, `Awake`/`Start`, dependency-injected services — note what runs when, and what state has been mutated by the time your code observes it.

2. **Find the source of truth for every value.** This is the part everyone gets wrong (see *Pitfall* below). Code defaults are often *not* what the runtime sees.

3. **List every behavior to preserve.** Including the ugly ones. Each becomes a pure function / Logic tick / module method in the new architecture.

4. **Identify legacy quirks** (off-by-one, latched flags, missing reset paths, race conditions). For each, decide: port verbatim, port with a comment, or omit with a documented reason. **Never silently drop** — silent drops are the failure mode that produces "behaves differently" bug reports months later.

## Pitfall: Serialized Config Overrides Code Defaults

> The C# field initializer `public float EnginePower = 2000f;` is **not** necessarily what the live game uses. Unity serializes every public / `[SerializeField]` field into the prefab. Whatever value the developer typed into the Inspector becomes the value the runtime sees. The code initializer is only used when no override exists.

This is the dominant cause of "I ported the constants but the behavior is wrong" debugging sessions.

### Concrete case study

Off-Road Racing DOD refactor, 2026-05-16:

- Symptom: tachometer "behaved differently" — needle pegged at redline in higher gears, gear shifts triggered at wrong speeds.
- The DOD `Balance.cs` had been seeded from `EasyCarController.cs` field initializers.
- But `Player_1.prefab` / `Racer_*.prefab` overrode every single value:
  | Field | Code default | Prefab override |
  |---|---|---|
  | `EnginePower` | `2000` | `1200` |
  | `MaxSpeed` | `74` | `150` |
  | `GearShiftDelay` | `0.7` | `0.3` |
  | `nextGearSpeed` | `150` | `140` |
  | `gearRatio` | *(none — required field)* | `{2, 1.5, 1.2, 0.9, 0.8, 0.7, 0.65, 0.62, 0.61, 0.6}` |
- The `gearRatio` array had **opposite slope** vs the invented DOD array (`{-1, 1, 2, 2.7, 3.4, 4, 4.5, 4.8}`). The legacy array decreases (correct engine sim — higher gear, lower torque); the DOD array increases (engineering nonsense). The slope inversion meant DOD's tach target was up to `4.8 × range` in top gear, so `Revs` clamped at max forever.
- A whole afternoon of debug, invisible from reading code alone.

### Procedure to avoid this trap

1. **Find the prefab(s) / asset(s)** that instantiate the legacy component:
   ```bash
   # Find by script GUID (open the .cs.meta to get the guid)
   grep -rln "m_Script: {fileID: 11500000, guid: <script-guid>}" Assets/

   # Or just search prefabs by name
   find Assets -name "*.prefab" | xargs grep -l "EasyCarController"
   ```
2. **Read the prefab YAML.** Every public/`SerializeField` field appears as a key with its serialized value. The file is plain YAML — readable with any editor.
3. **Cross-check across prefab variants** (`Player_1`, `Player_2`, `Racer_*`, etc.). They can disagree — if so, raise it with the user; do **not** invent an "average".
4. Only fall back to the C# initializer when a field has **no** prefab override.

Applies to every Unity port: car physics, AI tuning, weather, audio mixers, particle systems. Same trap exists for ScriptableObjects, AnimationClip curves, material properties — anywhere the Inspector or an external asset is the actual source of truth.

## General Principle: Find the Real Config Layer

Any framework that supports external configuration has this trap. Code defaults are decoys.

| Framework | Code default location | Actual runtime value |
|---|---|---|
| Unity MonoBehaviour | `public float X = 10f;` | `.prefab` / scene `.unity` YAML |
| Unity ScriptableObject | Class field initializer | `.asset` file |
| Spring / Java | `@Value("${x:10}")` | `application.properties` / env vars |
| Rails / Ruby | model attribute | `config/*.yml`, `db/seeds`, runtime DB |
| Node.js | `process.env.X \|\| 10` | `.env` files, shell environment |
| Docker | `ENV X=10` in Dockerfile | `docker-compose.yml`, `-e` flags, k8s ConfigMap |
| Terraform | variable `default` | `*.tfvars`, `TF_VAR_*` env vars |
| Helm | `values.yaml` default | `--set` / overlay charts / `--values` |

Whenever the framework supports overrides, **the runtime value is not in the code**. Find the actual config layer before quoting a constant as authoritative — and especially before copying constants into a new codebase.

## Debugging "It Behaves Differently"

When a port has a behavioral divergence:

1. **Reproduce in both** legacy and new, with matched inputs.
2. **Log identical state** in both, at matched control points, with matched formatting. Write to **files** (one per side), not a shared console — see related work-around in this skill's history; consoles interleave and clip.
3. **Diff the logs field-by-field.** The first diverging field is almost always the root cause. Targets, intermediate state, and downstream effects diverge afterward and are distractions.
4. If logs match but visible behavior diverges, the bug is in the rendering layer or sampling rate, not the logic.
5. If logs diverge at frame 0, an *input* differs — usually a constant. **Go check the prefab / config / env.** See *Pitfall* above.

## When to Invoke This Skill

Use when:

- A user asks to "port", "rewrite", "refactor", "modernize", "convert", or "rebuild" a codebase.
- A behavior comparison between an "old" and "new" implementation surfaces a divergence.
- You are about to seed config constants in a new module by copying field initializers from legacy code.
- Debugging "the new version behaves differently than the old".

Skip when:

- The user explicitly asks for a behavioral change.
- Greenfield code with no legacy to honor.
- Pure-rename refactors inside a single codebase (no architecture change, no behavior in scope).
