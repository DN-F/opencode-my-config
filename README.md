# OpenCode Configuration

My OpenCode configuration with custom skills.

## What's Included

- `oh-my-openagent.json` - Agent and category model configuration
- `opencode.json` - Plugin and provider settings
- `skills/` - Custom skills (20 total)

## How to Use

### Option 1: Clone to Local

```bash
# Clone this repo to your skills directory
git clone https://github.com/YOUR_USERNAME/opencode-my-config.git ~/.config/opencode/skills
```

### Option 2: Reference from GitHub Raw URL

Add to your `oh-my-openagent.json`:

```json
{
  "skills": {
    "sources": [
      { "path": "https://raw.githubusercontent.com/YOUR_USERNAME/opencode-my-config/main/skills", "recursive": true }
    ]
  }
}
```

### Option 3: Use as Template

1. Go to https://github.com/new/import
2. Paste: `https://github.com/code-yeongyu/opencode-my-config`
3. Choose a name for your copy
4. Customize the configuration

## Skills List

| Skill | Description |
|-------|-------------|
| agent-browser | Browser automation CLI |
| arxiv | Arxiv paper search |
| cc-insights | Claude Code interaction analysis |
| chinese-quote-converter | Convert quotes to Chinese style |
| command-development | Slash command development |
| do-agent | Multi-agent architecture |
| docx | Word document manipulation |
| fetch4ai | Web content fetching |
| frontend-design | Frontend UI/UX design |
| markitdown | File format conversion |
| marp-export | Marp slides export |
| marp-slides-creator | Marp presentation creator |
| md-to-docx | Markdown to Word |
| pdf | PDF operations |
| pptx | PowerPoint operations |
| skill-creator | Skill development |
| tangzhan-skill-opencodeInsights | OpenCode insights |
| web-research | Web research |
| xlsx | Spreadsheet operations |

## Requirements

- OpenCode with oh-my-openagent plugin installed
- See https://opencode.ai for setup

## License

MIT