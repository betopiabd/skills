# Skills

This repository holds three Claude Code skills for writing: plain-talk, write-better and asd-ste100. A skill is a folder with a `SKILL.md` file that tells the agent how to do one kind of task.

## The skills

- **plain-talk** makes the agent write plain English: the point first, short sentences in active voice, and no jargon, metaphors or filler. It loads write-better and asd-ste100 and adds our own rules. The agent uses it for all text that people read, including issues, pull requests, comments and commit messages.
- **write-better** edits prose so that it is clear and direct. It removes phrases that sound like AI output and keeps the facts and the author's style.
- **asd-ste100** applies the rules of ASD-STE100 Simplified Technical English to technical text. Sentences are short, each word has one meaning, and a condition comes before the instruction it applies to. The skill paraphrases the standard and does not copy the official dictionary.

## Install

### With the skills CLI

This command installs all three skills for your user account:

```sh
npx skills add betopiabd/skills -g -a claude-code codex -s '*' -y
```

The command puts the skills in `~/.agents/skills` and links them into `~/.claude/skills`. plain-talk can then read the other two skills from either folder. The same command works in PowerShell. To choose the agents and the skills yourself, leave out `-a`, `-s` and `-y`.

To update, run `npx skills update -g`.

### By hand

Copy the three folders to `~/.claude/skills`:

```sh
git clone https://github.com/betopiabd/skills.git
mkdir -p ~/.claude/skills
cp -r skills/plain-talk skills/write-better skills/asd-ste100 ~/.claude/skills/
```

On Windows, in PowerShell:

```powershell
git clone https://github.com/betopiabd/skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force skills\plain-talk, skills\write-better, skills\asd-ste100 "$HOME\.claude\skills"
```

To update, run `git -C skills pull` and copy the folders again.

plain-talk loads the other two skills with the Skill tool. An agent without a Skill tool reads them from `~/.agents/skills` instead. If you use such an agent, copy write-better and asd-ste100 there as well:

```sh
mkdir -p ~/.agents/skills
cp -r skills/write-better skills/asd-ste100 ~/.agents/skills/
```

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force skills\write-better, skills\asd-ste100 "$HOME\.agents\skills"
```

## Sources and licenses

We wrote plain-talk. write-better and asd-ste100 are unchanged copies from [plannotator/write-better](https://github.com/plannotator/write-better/tree/8f0ed399053508e3f4abda0a58b91c5393f9c871) at commit `8f0ed39`. Plannotator publishes them under the MIT License, and each of the two folders has a copy of that license.

ASD-STE100 is a registered trademark of ASD. ASD did not write or approve the asd-ste100 skill.
