# Security

This repository is a Hermes Agent skill: written guidance plus copy-paste commands for restarting the Hermes Agent gateway safely. It contains no program code of its own.

## At a glance

| Question | Answer |
|---|---|
| What does it run? | Nothing by itself. The commands in `SKILL.md` run only when you or your agent execute them, with your user account's permissions. |
| Does it send anything over the network? | No. The commands restart a local gateway process (`hermes gateway restart/start/status`, `Start-Process` on Windows, `systemctl --user` on Linux/macOS). |
| Does it need secrets? | No. The commands contain no tokens, passwords or keys. |

## Things to be aware of

- **Read commands before running them.** Check that each command matches your setup (service name, user service vs system service) before you or an agent run it.
- **Install only from the original source.** Clone this repository as the README shows. A modified copy of a skill can change what your agent executes.
- **Agents act with your permissions.** An agent that follows this skill can stop and start your gateway. Give agents only the permissions they need.
- **Do not run two gateways with one bot token.** `SKILL.md` explains how to check for a second poller after a forced recovery.

## Reporting a vulnerability

Please report security problems privately through GitHub: open this repository's **Security** tab and choose **Report a vulnerability**. Examples: a command in `SKILL.md` that could leave a gateway exposed, run with more privileges than needed, or be misused by an agent. Do not include tokens, logs with personal data or private chat content in a report.
