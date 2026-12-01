# ASUS Google AI Benefit Skill

[![Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-blue)](SKILL.md)
[![Support](https://img.shields.io/badge/Telegram-eplus__news-26A5E4?logo=telegram&logoColor=white)](https://t.me/eplus_news)

An AI agent skill for checking ASUS and ROG laptop eligibility for Google AI promotions and guiding users through the official MyASUS redemption process.

## Features

- Discover eligible ASUS and ROG laptop models from official sources.
- Match retail SKUs against official model identifiers.
- Check regional availability and promotion conditions.
- Guide users through device eligibility verification, claiming, redemption, and subscription confirmation.
- Troubleshoot common eligibility and activation issues.
- Export eligible model catalogs as Markdown.
- Respond in the user's language.

## Getting started

This repository contains a Markdown-based agent skill, not a standalone application. No runtime dependencies or API keys are required by the skill itself.

Clone the repository:

```bash
git clone https://github.com/hoangsvit/myasus-google-ai-benefit.git
cd myasus-google-ai-benefit
```

Load [SKILL.md](SKILL.md) into an AI assistant that supports agent skills or custom instructions. For skill-compatible agents, place the skill in the appropriate skills directory using `myasus-google-ai-benefit` as its directory name. Installation paths and browsing capabilities depend on your agent.

For assistants without native skill support, provide the contents of SKILL.md as instructions. Web access is needed to retrieve current promotion information. Interactive verification and final redemption may require manual action.

## Supported agents

This skill uses the portable [Agent Skills specification](https://agentskills.io/). The following agents are installation targets documented by the [Vercel Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Runtime compatibility with this particular skill has not been independently tested on every agent.

### Quick installation

Install Node.js 22.20 or later for the current Skills CLI, then run:

```bash
npx skills add hoangsvit/myasus-google-ai-benefit
```

Select your agent when prompted. To install globally for a specific agent:

```bash
npx skills add hoangsvit/myasus-google-ai-benefit --agent codex -g
```

### Agent-specific installation

| AI agent | Global installation command |
| --- | --- |
| OpenAI Codex | `npx skills add hoangsvit/myasus-google-ai-benefit -a codex -g` |
| Claude Code | `npx skills add hoangsvit/myasus-google-ai-benefit -a claude-code -g` |
| Cursor | `npx skills add hoangsvit/myasus-google-ai-benefit -a cursor -g` |
| GitHub Copilot | `npx skills add hoangsvit/myasus-google-ai-benefit -a github-copilot -g` |
| Gemini CLI | `npx skills add hoangsvit/myasus-google-ai-benefit -a gemini-cli -g` |
| Google Antigravity | `npx skills add hoangsvit/myasus-google-ai-benefit -a antigravity -g` |
| Antigravity CLI | `npx skills add hoangsvit/myasus-google-ai-benefit -a antigravity-cli -g` |
| OpenCode | `npx skills add hoangsvit/myasus-google-ai-benefit -a opencode -g` |
| OpenClaw | `npx skills add hoangsvit/myasus-google-ai-benefit -a openclaw -g` |
| Cline | `npx skills add hoangsvit/myasus-google-ai-benefit -a cline -g` |
| Roo Code | `npx skills add hoangsvit/myasus-google-ai-benefit -a roo -g` |
| Windsurf | `npx skills add hoangsvit/myasus-google-ai-benefit -a windsurf -g` |
| Kiro CLI | `npx skills add hoangsvit/myasus-google-ai-benefit -a kiro-cli -g` |
| Kimi Code CLI | `npx skills add hoangsvit/myasus-google-ai-benefit -a kimi-code-cli -g` |
| Warp | `npx skills add hoangsvit/myasus-google-ai-benefit -a warp -g` |
| Amp | `npx skills add hoangsvit/myasus-google-ai-benefit -a amp -g` |
| Replit | `npx skills add hoangsvit/myasus-google-ai-benefit -a replit -g` |
| Continue | `npx skills add hoangsvit/myasus-google-ai-benefit -a continue -g` |
| Trae | `npx skills add hoangsvit/myasus-google-ai-benefit -a trae -g` |
| Qoder | `npx skills add hoangsvit/myasus-google-ai-benefit -a qoder -g` |
| Zed | `npx skills add hoangsvit/myasus-google-ai-benefit -a zed -g` |
| Goose | `npx skills add hoangsvit/myasus-google-ai-benefit -a goose -g` |
| Droid | `npx skills add hoangsvit/myasus-google-ai-benefit -a droid -g` |
| Qwen Code | `npx skills add hoangsvit/myasus-google-ai-benefit -a qwen-code -g` |
| OpenHands | `npx skills add hoangsvit/myasus-google-ai-benefit -a openhands -g` |
| Kilo Code | `npx skills add hoangsvit/myasus-google-ai-benefit -a kilo -g` |
| Mistral Vibe | `npx skills add hoangsvit/myasus-google-ai-benefit -a mistral-vibe -g` |
| Grok Build | `npx skills add hoangsvit/myasus-google-ai-benefit -a grok -g` |
| Hermes Agent | `npx skills add hoangsvit/myasus-google-ai-benefit -a hermes-agent -g` |
| Devin for Terminal | `npx skills add hoangsvit/myasus-google-ai-benefit -a devin -g` |

For additional agents and their installation paths, see the [upstream supported-agent directory](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

### Manual usage on web assistants

| Platform | Usage |
| --- | --- |
| ChatGPT | Upload SKILL.md and ask the assistant to follow it. |
| Claude | Import as a custom skill where supported, or provide SKILL.md as instructions. |
| Gemini | Add the skill instructions to a Gem or provide SKILL.md in a conversation. |
| Other assistants | Load SKILL.md as custom instructions or context. |

These manual methods do not require Skills CLI. Native skill support varies by platform and account.

### Manage the skill

```bash
# Preview available skills
npx skills add hoangsvit/myasus-google-ai-benefit --list

# List installed skills
npx skills list

# Check for updates
npx skills check

# Update installed skills
npx skills update

# Remove the skill
npx skills remove myasus-google-ai-benefit
```

Installation does not guarantee full execution: the agent needs access to current official web sources, and some verification and redemption steps require manual user interaction.

## Example prompts

```text
List the ASUS and ROG laptop models eligible for Google AI.

Check whether my ASUS X1605VA is eligible in my region.

Help me verify the eligibility of my ASUS laptop.

My ASUS device is eligible, but I cannot find the Google AI benefit.

Help me confirm whether my Google AI subscription has been activated.
```

## How it works

```mermaid
flowchart TD
    A[Check official promotion and model list] --> B{Model matched?}
    B -->|Yes| C[Verify authorized device eligibility]
    B -->|No or uncertain| D[Review model and regional requirements]
    C --> E{Device eligible?}
    E -->|Yes| F[Claim benefit through ASUS]
    E -->|No or uncertain| G[Troubleshoot or contact support]
    F --> H[Redeem through official Google destination]
    H --> I{Subscription confirmed?}
    I -->|Yes| J[Activated]
    I -->|No| K[Troubleshoot activation]
```

## Verification statuses

| Status | Meaning |
| --- | --- |
| `UNKNOWN` | Insufficient evidence |
| `MODEL_MATCHED` | Model appears on the official list |
| `DEVICE_ELIGIBLE` | ASUS confirms device eligibility |
| `DEVICE_INELIGIBLE` | ASUS rejects device eligibility |
| `CLAIMED` | Benefit obtained; activation unconfirmed |
| `ACTIVATED` | Google subscription confirms activation |
| `BLOCKED` | A required step cannot be completed |

A model match or a successful ASUS eligibility check does not guarantee Google account eligibility or subscription activation.

## Repository structure

```text
myasus-google-ai-benefit/
├── README.md
└── SKILL.md
```

The skill can also generate a `list.md` model catalog when requested.

## Official resources

- [ASUS Google AI promotion](https://www.asus.com/content/asus-googleai/)
- [Eligible ASUS laptop models](https://www.asus.com/support/faq/1057239/)
- [How to find an ASUS serial number](https://www.asus.com/us/support/article/706/)

## Privacy and limitations

Use this skill only for devices you own or are authorized to manage. Do not publish full serial numbers, redemption codes, credentials, or payment details. Promotion availability, plan benefits, regional restrictions, and renewal terms may change; always verify them on official pages.

This is an independent community project and is not affiliated with ASUS or Google. The skill does not guarantee eligibility, issue redemption codes, or bypass verification requirements.

## Support and contributions

- [Report an issue](https://github.com/hoangsvit/myasus-google-ai-benefit/issues)
- [Telegram community](https://t.me/eplus_news)

When reporting an issue, include the model, region, observed behavior, and relevant official source. Mask personal information and device identifiers.

## Copyright

See the attribution and copyright notice in [SKILL.md](SKILL.md). No additional license is granted by this README.
