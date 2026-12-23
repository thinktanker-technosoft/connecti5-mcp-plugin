<div align="center">

![Connecti5](assets/logo.svg)

# Connecti5 for Claude

**Search your professional network, prepare for meetings, and save contacts and notes, all from Claude.**

[![License: MIT](https://img.shields.io/badge/License-MIT-0C3762)](LICENSE) [![Model Context Protocol](https://img.shields.io/badge/Model_Context_Protocol-compatible-0C3762?logo=modelcontextprotocol&logoColor=white)](https://modelcontextprotocol.io) [![Sign-in: OAuth](https://img.shields.io/badge/Sign--in-OAuth-F16C20)](#sign-in-and-permissions)

[Website](https://connecti5.com/) · [Install](#install) · [Skills](#skills) · [Privacy](#data-and-privacy) · [Support](#support)

</div>

---

Connecti5 helps you keep and use your professional network. This plugin connects Claude to your own Connecti5 account through the hosted Connecti5 MCP server, and adds skills that teach Claude how to search your contacts, brief you before meetings, and save contacts, notes and meetings for you.

## What you can do

- **Search your network:** ask who you know in plain language, or find contacts by name, company, category, tag, city or distance.
- **Prepare for a meeting:** get a short brief with the meeting details, who you are meeting, your past notes and suggested talking points. You can also ask for a draft elevator pitch, which is written by Google Gemini, not by Claude.
- **Save contacts and notes:** add or update contacts, log notes, and schedule or cancel meetings. Claude shows you each change and asks before saving it.

## Install

You need an existing [Connecti5](https://connecti5.com/) account.

### Claude Code

```text
/plugin install connecti5 --marketplace techadmin-thinktanker/connecti5-mcp-plugin
```

If your version of Claude Code doesn't support that command, add the marketplace first:

```text
/plugin marketplace add techadmin-thinktanker/connecti5-mcp-plugin
/plugin install connecti5@connecti5
```

Then run `/mcp`, choose the Connecti5 server and sign in.

### Claude apps

1. Install the Connecti5 plugin from Claude's plugin directory.
2. On the plugin's page, connect the Connecti5 connector.
3. Sign in with your Connecti5 email and the 6-digit code sent to you.

## Skills

Claude picks the right skill from what you ask.

| Skill | What it does | Try asking |
| - | - | - |
| [search-my-network](skills/search-my-network/SKILL.md) | Finds people in your network by need, name, company, category, tag or place | "Who do I know in real estate?" |
| [prepare-for-meeting](skills/prepare-for-meeting/SKILL.md) | Writes a one-minute brief for an upcoming meeting | "Prepare me for my next meeting." |
| [save-contacts-and-notes](skills/save-contacts-and-notes/SKILL.md) | Adds and updates contacts, notes and meetings after you approve each change | "Add a note to a contact that we discussed pricing today." |

## Tools the skills use

| Area | Tools |
| - | - |
| Search | `ask_my_network`, `find_contacts`, `find_contacts_near`, `list_categories` |
| Contacts | `get_contact`, `create_contact`, `update_contact`, `delete_contact` |
| Notes | `list_notes`, `get_note`, `create_note`, `delete_note` |
| Meetings | `list_meetings`, `get_meeting`, `create_meeting`, `cancel_meeting`, `generate_elevator_pitch` |

## Other AI models used

Some Connecti5 tools use an AI model other than Claude:

| Feature | Who runs the AI model | What it does | What it receives |
| - | - | - | - |
| Elevator pitch (`generate_elevator_pitch`) | **Google** (Gemini) | Writes the pitch text you read | The business name, description, audience and other details given for the pitch |
| Network search (`ask_my_network`) | **Google** (Gemini), **Groq**, or a model hosted by Connecti5, depending on the service's configuration | Interprets your question and ranks matching contacts. It returns contacts from your own network, not AI-written text | Your question and details of contacts that may match |

Claude writes everything else, including meeting briefs and talking points.

## Sign-in and permissions

- You sign in to Connecti5 through OAuth. The plugin contains no passwords, keys or tokens.
- Claude works as you, and only with data from your own account.
- Every change is previewed first. Nothing is saved until you approve it, and deletions need an explicit yes.

## Data and privacy

- The plugin runs no code on your device and stores nothing itself. It contains only instructions for Claude and the address of the Connecti5 connector.
- Requests go only to `https://app.connecti5.com/api/mcp`, signed in as you. Only data from your own account is returned.
- Connecti5 processes your requests to answer them. Elevator pitches are written by Google Gemini, and network search also uses AI models. See [Other AI models used](#other-ai-models-used).
- Scheduling a meeting emails an invitation to the person you invite, and cancelling one can notify them.
- Contacts, meetings and notes you create are stored in your Connecti5 account until you delete them.

Read the [privacy policy](https://connecti5.com/privacy-policy) and the [terms](https://connecti5.com/terms-conditions).

## Troubleshooting

| Problem | What to do |
| - | - |
| Claude says the Connecti5 tools aren't available | Connect the Connecti5 connector and sign in, then ask again. |
| The sign-in code doesn't arrive | Check your spam folder, and check that you used your Connecti5 account's email. |
| An approval has expired | Approvals last five minutes. Ask Claude to prepare the change again. |

## Support

- **Help with your account or the service:** [connecti5.com/contact](https://connecti5.com/contact)
- **Problems with this plugin:** [open an issue](https://github.com/techadmin-thinktanker/connecti5-mcp-plugin/issues). Leave out personal data.
- **Security issues:** report them privately, as described in the [security policy](SECURITY.md).

See the [contributing guide](CONTRIBUTING.md) to suggest a change and the [changelog](CHANGELOG.md) for what's new.

## License

[MIT](LICENSE). The license covers only the files in this plugin, not the Connecti5 service, name or logo.
