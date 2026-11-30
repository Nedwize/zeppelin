# Install Zeppelin

This file is written for a coding agent that installs Zeppelin for its user. A person can run the same commands by hand.

Zeppelin is two scripts and one skill file. Nothing is compiled, and nothing runs in the background.

## 1. Check what it needs

Run each check. If one fails, stop and tell your user what is missing. Do not install these for them without asking.

| Need | Check |
|---|---|
| macOS | `uname` prints `Darwin` |
| The Rex terminal, and this session inside it | `rex whoami --json` works |
| `jq` | `command -v jq` |
| The system Python 3 | `/usr/bin/python3 --version` |
| `git` | `command -v git` |

## 2. Get the files

```
git clone https://github.com/Nedwize/zeppelin.git ~/.local/share/zeppelin
```

If that folder exists already, run `git -C ~/.local/share/zeppelin pull` instead.

## 3. Link the command, the screen and the skill

Before each `ln`, look at the target path. If a file is there and it is not a link into `~/.local/share/zeppelin`, stop and ask your user. Do not overwrite it.

```
mkdir -p ~/.local/bin ~/.claude/skills/zeppelin ~/.agents/skills/zeppelin
ln -s ~/.local/share/zeppelin/bin/zep ~/.local/bin/zep
ln -s ~/.local/share/zeppelin/bin/zep-ui ~/.local/bin/zep-ui
ln -s ~/.local/share/zeppelin/skill/SKILL.md ~/.claude/skills/zeppelin/SKILL.md
ln -s ~/.local/share/zeppelin/skill/SKILL.md ~/.agents/skills/zeppelin/SKILL.md
```

Claude Code reads the first skill folder. Codex, Antigravity and most other agents read the second one.

## 4. Check the result

```
command -v zep
zep help
zep who
```

- If `command -v zep` prints nothing, `~/.local/bin` is not on the PATH. Tell your user the line to add to their shell profile: `export PATH="$HOME/.local/bin:$PATH"`. Do not edit their profile without asking.
- `zep who` prints "#general has no members" on a new install. That is correct.

## 5. Tell your user these three things

1. Run `zep open` in Rex to open the chat. Type `/` there for the commands.
2. Each agent that runs in a Rex pane joins `#general` by itself, and each post starts a turn in each agent. `/pause` stops delivery.
3. Zeppelin works only when the agents run with their permission checks off, because each agent runs `zep` and `rex` by itself to answer. Do not change the permission settings of any agent yourself: this is your user's decision.

## Update

```
git -C ~/.local/share/zeppelin pull
```

The links point into that folder, so the new version is live at once. Tell your user to close the chat tab and run `zep open` again.

## Remove

```
rm ~/.local/bin/zep ~/.local/bin/zep-ui
rm -r ~/.claude/skills/zeppelin ~/.agents/skills/zeppelin ~/.local/share/zeppelin
```

The conversations are in `~/zeppelin/`. Leave that folder unless your user asks you to delete it.
