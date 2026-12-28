# Translai

**A strict, no-fluff translation skill for any AI agent that reads `SKILL.md` files**: Claude, Gemini, Antigravity, Codex, Cursor, and more.

Paste text, pick a target language, get the translation. Nothing else: no answers, no comments, no "Here is your translation:".

---

## Features

- **Detects the source language automatically**: the agent works out the input language on its own.
- **Asks for the target language**: if you didn't name one, it offers the other supported languages in one short line.
- **Outputs only the translation**: even if your text is a question, the agent translates it and does not answer it.
- **No conversational fluff**: no intros, labels, notes, or sign-offs.
- **Keeps technical terms accurate**: industry jargon, agricultural chemistry, and business terminology use the correct terms in the target language.
- **Keeps formatting**: line breaks, lists, numbers, units, and markdown stay as they were.

## Supported Languages

Any supported language can be translated into any other.

| Language        | Native name |
| :-------------- | :---------- |
| English         | English     |
| Turkish         | Türkçe      |
| Arabic          | العربية     |
| Russian         | Русский     |
| Chinese         | 中文        |
| Persian (Farsi) | فارسی       |
| French          | Français    |
| Tajik           | Тоҷикӣ      |
| Korean          | 한국어      |

## Example

**User:**
```
What is the recommended dosage of potassium nitrate for tomato fertigation?
```

**Agent:**
```
Translate to: Turkish / Arabic / Russian / Chinese / Persian (Farsi) / French / Tajik / Korean?
```

**User:**
```
Russian
```

**Agent:**
```
Какова рекомендуемая доза нитрата калия для фертигации томатов?
```

The agent translates the question. It does not answer it.

Name the target up front to skip the question:

```
Translate to French: The invoice is due within 30 days.
```
```
La facture est payable sous 30 jours.
```

## Installation

Translai is a plain `SKILL.md` file, so it works with any AI agent that supports the skills format. Copy the `translai` folder into your agent's skills directory.

| Agent | Project skills folder | Global skills folder |
| :---- | :-------------------- | :------------------- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Antigravity / Gemini | `.agents/skills/` | `~/.gemini/config/skills/` |
| Other agents | See your agent's docs for its skills folder | |

The final layout should be `<skills-folder>/translai/SKILL.md`.

### Quick install

macOS / Linux (replace `SKILLS_DIR` with your agent's folder):

```bash
git clone https://github.com/Kareem-sci/translai.git
SKILLS_DIR=~/.claude/skills
mkdir -p "$SKILLS_DIR"
cp -r translai/.agents/skills/translai "$SKILLS_DIR/"
```

Windows (PowerShell):

```powershell
git clone https://github.com/Kareem-sci/translai.git
$SkillsDir = "$HOME\.claude\skills"
New-Item -ItemType Directory -Force $SkillsDir | Out-Null
Copy-Item -Recurse translai\.agents\skills\translai $SkillsDir
```

No `SKILL.md` support? Paste the contents of `SKILL.md` into your AI's system prompt or custom instructions.

The agent finds the skill automatically and uses it whenever you ask for a translation.

## Project Structure

```
translai/
├── .agents/
│   └── skills/
│       └── translai/
│           └── SKILL.md   # Skill definition and rules
├── LICENSE
└── README.md
```

## Adding Languages

Edit [`.agents/skills/translai/SKILL.md`](.agents/skills/translai/SKILL.md):

1. Add the language to the **Supported Languages** table.
2. Add it to the `description` field in the frontmatter so the agent knows the skill covers it.

## License

[MIT](LICENSE)
