# legacy-refactor-skill

A [Claude](https://claude.com/claude-code) skill that establishes refactor discipline when porting a legacy codebase into a new architecture.

## What it does

When you ask Claude to "port", "rewrite", "modernize", or "convert" old code into a new structure, the default temptation is to *clean things up while you're in there*. This skill flips that default: **faithful 1:1 behavior parity comes first**, including the legacy's quirks and ugly numbers, unless you explicitly ask for a behavioral change.

Concretely, the skill covers:

- The "refactor, not recreation" principle and what it implies for tests, magic numbers, and code review.
- A pre-port checklist: read the legacy end-to-end, map every behavior, identify quirks to preserve or document.
- A pitfall war-story: in Unity, **prefab-serialized values override the C# field initializers**, and that trap generalizes to Spring `@Value`, Rails YAML, `.env` files, Docker `ENV`, Helm overlays, and more.
- A debugging recipe for "the new version behaves differently than the old".

## Install

Drop `SKILL.md` into a skills directory. Personal:

```bash
mkdir -p ~/.claude/skills/legacy-refactor
cp SKILL.md ~/.claude/skills/legacy-refactor/SKILL.md
```

Project-local:

```bash
mkdir -p .claude/skills/legacy-refactor
cp SKILL.md .claude/skills/legacy-refactor/SKILL.md
```

Or symlink so updates flow through:

```bash
ln -s "$(pwd)/SKILL.md" ~/.claude/skills/legacy-refactor/SKILL.md
```

## When it fires

Claude's harness loads skill metadata at session start and invokes the skill when relevant — typically when you ask about porting/refactoring/converting code, or when a comparison between old and new implementations surfaces a divergence.

## License

MIT — see [LICENSE](LICENSE).
