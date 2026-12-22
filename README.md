# creator-agent-skills

Agent skills for faceless short-video creators. Each skill is a `SKILL.md` file that an AI agent (Claude, Codex, Gemini CLI and others that read skill folders) loads before it writes a script or captions.

I run several TikTok and YouTube channels for US audiences from Bangladesh, and I kept giving AI the same rules over and over. These files are those rules, written once.

## Skills

| Skill | What it does |
|---|---|
| [`human-script-writer`](skills/human-script-writer/SKILL.md) | Writes voiceover scripts that sound like a person talking and read smoothly in a text-to-speech voice |
| [`short-video-captions`](skills/short-video-captions/SKILL.md) | Writes 5 caption options with exactly 10 lowercase hashtags each, plus a title line with 5 hashtags |

## Install

Claude Code:

```bash
git clone https://github.com/mdnazmulislamkhan/creator-agent-skills.git
mkdir -p ~/.claude/skills
cp -r creator-agent-skills/skills/* ~/.claude/skills/
```

Other agents: copy the folder of the skill you want into wherever your agent reads skills from, or paste the `SKILL.md` text into your system prompt.

## Adding a skill

Make a folder under `skills/` with a `SKILL.md` inside. Start the file with YAML front matter that has `name` and `description`. The description should say when the agent should use the skill, since that is what the agent reads to decide. Pull requests are welcome.

## License

MIT. See [LICENSE](LICENSE).
