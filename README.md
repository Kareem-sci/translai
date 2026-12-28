# Translai

**A strict, no-fluff translation skill for Gemini / Antigravity agents.**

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

### Workspace (one project)

Copy the skill folder into your project:

```
<your-project>/.agents/skills/translai/SKILL.md
```

### Global (all projects)

Copy it into your global config:

```
~/.gemini/config/skills/translai/SKILL.md
```

### Quick install

macOS / Linux:

```bash
git clone https://github.com/Kareem-sci/translai.git
mkdir -p ~/.gemini/config/skills
cp -r translai/.agents/skills/translai ~/.gemini/config/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/Kareem-sci/translai.git
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse translai\.agents\skills\translai "$HOME\.gemini\config\skills\"
```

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
