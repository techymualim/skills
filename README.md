# Claude Code Skills

A collection of Claude Code [skills](https://code.claude.com/docs/en/skills) I built for myself and decided to share.

## Skills

### [mac-storage-cleanup](skills/mac-storage-cleanup/)

A safe, opinionated Mac disk-cleanup workflow for developer machines. Tuned for setups with Xcode, React Native, Android Studio, Node, Homebrew, and Chrome.

**Why I made it:** I kept asking Claude to "analyze my mac storage" and "see what we can delete". Each session repeated the same scan-propose-confirm loop, and I kept rediscovering the same hogs (Xcode DerivedData, Gradle caches, app/build folders, iOS DeviceSupport). I'd also relearn the same pitfalls — that `df -h` lies on APFS, that clearing DerivedData while Xcode is building does nothing, that `Xcode.app` on the Desktop is a bad idea to delete blindly.

Bundling it as a skill so:
- The full categorized cleanup tree (zero-risk vs cache-that-regrows vs needs-decision vs never-touch) lives in one place
- Claude stops re-deriving the same scan commands every session
- The hard guardrails (don't nuke `.app` bundles, warn when builds are running, never touch keychains) are codified instead of remembered

**What it does:**
1. **Scans** real disk usage (including APFS multi-volume layout — most tools miss this)
2. **Categorizes** every finding into 5 tiers (zero-risk-permanent, zero-risk-cache, low-risk, needs-decision, never-touch)
3. **Proposes** a numbered checklist with per-tier totals, separating *permanent wins* from *caches that will refill*
4. **Executes** only after explicit confirmation, then recaps honestly

**Triggers:** "clean up storage", "free disk space", "scan storage", "disk full", "analyze my mac storage", etc.

## Install

Copy a skill folder into `~/.claude/skills/` (personal) or your project's `.claude/skills/` (project-scoped):

```bash
git clone https://github.com/techymualim/skills.git
cp -r skills/mac-storage-cleanup ~/.claude/skills/
```

Claude Code picks it up automatically on next session.

## Skill format

Each skill is a folder containing a `SKILL.md` file with YAML frontmatter (`name`, `description`) and a markdown body of instructions. See the [official docs](https://code.claude.com/docs/en/skills) for the full spec.

## License

MIT — do whatever you want with these.
