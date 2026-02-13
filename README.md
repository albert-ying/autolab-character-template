# Autonomous Lab Character Template

Use this template to create a character for the [Autonomous Lab](https://autolab.kejunying.com) marketplace.

## Structure

```
your-character/
├── character.yaml          # Persona: role, expertise, personality
├── README.md
└── skills/                 # Cursor-compatible skill bundles
    ├── skill-one/
    │   └── SKILL.md        # Skill instructions (markdown)
    ├── skill-two/
    │   ├── SKILL.md
    │   └── scripts/        # Optional helper scripts
    │       └── analyze.py
    └── ...
```

Each skill folder follows the exact same format as Cursor skills. The `SKILL.md` file uses YAML frontmatter + markdown, and gets read by the AI agent when that skill is relevant.

## Quick start

1. Click **Use this template** to create your own repo
2. Edit `character.yaml` with your persona
3. Add skills under `skills/` — one folder per skill, each with a `SKILL.md`
4. Submit your repo via [issue](https://github.com/albert-ying/autonomous-lab/issues/new?title=New+Character)

## Install a character

```bash
# Clone into your project
git clone https://github.com/YOUR_USER/YOUR_CHAR .autolab/characters/your-char

# Or just download the YAML
curl -O https://raw.githubusercontent.com/YOUR_USER/YOUR_CHAR/master/character.yaml
```

The `skills/` folder is automatically discovered by the agent when the character is active.

## License

Apache 2.0
