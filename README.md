# Claude Code Skills

Skills that make Claude Code write better code, starting with WordPress.

Watch how to install and build them: [How to Install Skills in Claude Code (+ Make It Write Real WordPress Code)]([YouTube link])

## Skills

| Skill | What it does |
| --- | --- |
| [wordpress-dev](skills/wordpress-dev/SKILL.md) | Makes Claude write WordPress code the way WordPress developers write it: escaped output, sanitized input, nonces and capability checks, prefixed names, translatable strings, proper enqueuing, block theme best practices, and a PHPCS check before it finishes. |

## Install

### Option 1: from the marketplace (recommended)

Inside Claude Code:

```
/plugin marketplace add imranhsayed/claude-code-skills
/plugin install wordpress-skills@imranhsayed-skills
```

Run `/skills` to check it's installed.

### Option 2: by hand

Copy a skill folder into one of these locations:

```bash
# Personal: works in all your projects
cp -r skills/wordpress-dev ~/.claude/skills/

# Project: commit it so your whole team gets it
cp -r skills/wordpress-dev .claude/skills/
```

`SKILL.md` must sit directly inside the skill folder. Run `/skills` to confirm it shows up. No restart needed.

## Use it

You don't need to mention the skill. Ask Claude Code for any WordPress theme, plugin, block or PHP that runs inside WordPress and it loads the rules on its own.

## Make it yours

Fork this repo and add your agency's naming conventions, folder structure and rules. Keep every line a rule Claude can follow. Put longer reference docs in separate files next to `SKILL.md` and link to them, so Claude only reads them when it needs them.

## Contribute

What rule would you add? Open an issue or a pull request. If you find this useful, please star the repo.
