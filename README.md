# SwarmDeck

A fast Windows dashboard for running many Claude Code agents at once. Start an agent, watch its progress, answer its questions, change what it does,
and play what it built.

**[Download the newest SwarmDeck.exe](https://github.com/foqsi/SwarmDeck-Download/releases/latest)**

![The dashboard: eight agents as cards. Three wait for an answer, two are working, and one each is done, paused and stopped by an error](pictures/dashboard.png)

## What it does
- Every agent is a card with its status, progress and last reply. There is also a table, search, sorting and an activity log.
- Start, pause, resume and message many agents, and answer their questions in one place.
- Choose what agents may do: ask first, allow all commands, allow the web, or work alone at night.
- **Play** starts what an agent built. Pin, rate and label your projects, and add notes.
- **Ask Claude** answers quick questions, apart from your projects.
- Import, pull, push and publish projects on GitHub.
- Choose a model and an effort level for every agent. Point at one to read what it is for.
- Shortcuts for nearly everything, five color themes, and a zoom: Ctrl and + or - makes everything bigger or smaller.

## What it looks like
The agents in these pictures are made up. Start SwarmDeck with `--demo` to see them yourself.

**Answer an agent.** Amber cards wait for you. Click one to read the conversation and choose an answer.

![An open agent asks which art style its game should use, with three suggestions to choose from](pictures/question.png)

**See many at once.** The table shows every agent on one line, here in Daylight, one of the five color themes.

![Every agent on one line in a light color theme, with status, progress, permissions, model and GitHub buttons](pictures/table.png)

**Find your way.** The window at the first start shows what the cards and their colors mean.

![The welcome window explains the five states of a card next to an example](pictures/welcome.png)

## What you need
- Windows 10 or 11 (64-bit)
- Claude Code with your own Claude account: install the "Claude Code" extension in VS Code
- [Git](https://git-scm.com/download/win) and [Node.js](https://nodejs.org), which agents use to build things
- Optional: the [GitHub CLI](https://cli.github.com), to put projects on GitHub

A window at the first start shows what is ready on your PC, and helps you sign in to Claude.

## Start
1. Download `SwarmDeck.exe`, put it where you want to keep it, and open it. There is nothing to install.
2. Choose **File > New agent** (Ctrl+N), describe what it should make, and start it.
3. When its card turns amber, it needs an answer from you. When it is done, press **Play**.

Projects go into `SwarmDeck Agents` in your Documents, each in its own folder. Your settings and the list of agents are in `%LOCALAPPDATA%\SwarmDeck`.
To look around without using your plan, start it with `--demo`.

Agents work in their own folder and are told to stay there, but commands you allow can reach other folders too. Allow all commands only if you accept that.

## Updates
SwarmDeck shows **VERSION ... IS OUT** at the top when there is a newer one. It never changes itself: download the new file, close SwarmDeck, and replace
the old file. Your agents, projects and settings stay. Version 1.1 and older don't check yet.

## If Windows warns you
The program isn't signed, so Windows may show "Windows protected your PC". If you trust where it came from, choose **More info**, then **Run anyway**.
If Windows Security blocks it as a virus, leave your protection on. Every release lists the SHA-256 of its file, so you can check that yours is the same:
`Get-FileHash .\SwarmDeck.exe` in PowerShell.

SwarmDeck is an independent project. It isn't made or supported by Anthropic. [Licenses](LICENSES.txt) of the software inside it.
