# SwarmDeck

**A Windows program that runs many Claude agents at once, and shows you on one screen what each of them is doing.**

![The dashboard: eight agents as cards, some with a picture of their game. Three wait for an answer, two are working, and one each is done, paused and stopped by an error](pictures/dashboard.png)

**[Download the newest SwarmDeck.exe](https://github.com/foqsi/SwarmDeck-Download/releases/latest)** · [Set it up](#set-it-up) · [What it can do](#what-it-can-do) · [The guide](GUIDE.md) · [Help](#if-something-doesnt-work) · [Privacy](PRIVACY.md)

## What is it?
An **agent** is Claude working on a project on your PC. You say what you want, such as "a small puzzle game about lighthouses" or "a website for my band", and it
writes the files, runs them, tests them and tells you when it's done. That is what Claude Code does.

One agent is easy to follow. With five or ten you lose track: which one is done, which one waits for an answer? SwarmDeck puts them all on one screen:

- Every agent is a **card**. Green means it's working, amber means it needs you, red means something went wrong.
- You answer questions, send messages, and pause or continue agents without searching for windows.
- When something is finished, you press **Play** and try it.

SwarmDeck needs no account of its own. The agents work with your own Claude plan.

## Set it up
**You need** Windows 10 or 11 (64-bit) and a Claude plan that includes Claude Code, such as Pro or Max. The free plan isn't enough.

**1. Open SwarmDeck.**
[Download SwarmDeck.exe](https://github.com/foqsi/SwarmDeck-Download/releases/latest), move it to a place where it can stay, such as a folder in your Documents, and
double-click it. There is nothing to install. If Windows shows a blue warning, see [If Windows warns you](#if-windows-warns-you).

**2. Look at "Your PC".**
A welcome window opens. Press **NEXT** once: this page shows what your PC has and what is missing.

![The page Your PC of the welcome window: Claude Code, Git and Node.js are ready, the Claude account has a button to sign in, and the GitHub CLI is optional](pictures/setup.png)

**3. Get what is missing.** **GET IT** opens the right download page.

| | What for | Do you need it? |
|---|---|---|
| **Claude Code** | it runs the agents | yes |
| **Git** | keeps the history of your projects, so nothing gets lost | recommended |
| **Node.js** (LTS) | agents build games, apps and websites with it | recommended |
| **GitHub CLI** | puts projects on GitHub | only if you want that |

There are two ways to get Claude Code. Choose one:
- **You use VS Code:** install the extension named **Claude Code** by Anthropic. This is where **GET IT** leads.
- **You don't:** press the Windows key, type `PowerShell`, open it, paste this line and press Enter: `irm https://claude.ai/install.ps1 | iex`

Then press **CHECK AGAIN**. After installing Git, Node.js or the GitHub CLI, close SwarmDeck and open it again, so that your agents find them too.
**Help > Getting started** brings the window back.

**4. Sign in.** Press **SIGN IN** next to **Your Claude account**. A window opens and leads you to your browser. When "Your Claude account" says **READY**, agents can work.

**5. Decide when agents ask you.** The page **PERMISSIONS** has two choices, and neither changes the other:
- **COMMANDS** is what an agent may do without asking.
- **QUESTIONS** is who decides when something is unclear: you or the agent.

![The page Permissions of the welcome window: on the left what agents may do without asking, on the right who decides when something is unclear](pictures/permissions.png)

If you're not sure, leave it as it is: agents then ask before most commands, and when something is unclear. You can change both at any time, for each agent.

**6. Start your first agent.**
Press **New agent** (Ctrl+N), write what it should make, and press **Start agent**. The more you say, the better.

![The window for a new agent, with a task, a name, and choices for commands, questions, art style, library, model, effort and label](pictures/newagent.png)

- Its card turns **green**: it's working. Click the card to read along or to write to it.
- **Amber**: it has a question or wants permission. Answer on the card.
- When it's done, press **PLAY**. To change something, click the card and tell it.

That's all. To look around first without using your plan, choose **Help > Look at the demo**. It opens a second window with made-up agents, like the ones in these pictures.

## What it can do
**Follow many agents**
- Cards or a table, search, sorting, labels, pins, ratings, notes, and a log of what everybody did.
- A tree of all your files, and the conversation of every agent with links you can click.
- A flash or a sound when an agent needs you.
- The limits of your Claude plan at the top.
- The newest picture of every project on its card.
- How much of your processor, graphics card and memory each agent uses.
- **Search** in all conversations at once (Ctrl+Shift+F).
- **Select several** and message, pause, label, push or delete them together. Deleted projects go to the Recycle Bin.
- Every line of a menu explains itself when you rest the mouse on it.

**Stay in control**
- Every agent has four buttons, on its card, in the table and when you open it:
  - **COMMANDS**: it asks before commands, asks before everything, or runs all commands.
  - **QUESTIONS**: it asks you, decides itself, or shows you a plan first.
  - **MODEL** and **EFFORT**: which Claude works, and how hard it thinks. Point at one to read what it is for.
- Let an agent run all commands and still answer its questions yourself. Or let it decide everything.
- **Slots** decide how many work at the same time. **Night mode** lets them work alone until a time you choose. **Cool mode** keeps your PC cooler.
- **Who tests the games** is up to you. While you use your PC, agents only build and tell you what to try. When you leave, one switch lets them play and test on their own.
- **Undo**: you don't like what came out? Go back to before one of your messages, and the files are as they were.
- **Morning report**: after a night, one page shows what each agent finished, what failed and what needs you.
- Keep a part of your Claude plan for yourself: choose where agents stop, such as 80% of the week.

**More than a list**
- **Play** starts what an agent built.
- **Pictures in messages**: show an agent what you mean. Paste a picture with Ctrl+V.
- **Saved tasks** for instructions you send often, and **timed tasks** that start by themselves, for example every morning at eight.
- **Games that don't all look the same**: pick an **Art style** for a new game, such as pixel art, watercolor or clay, or let SwarmDeck surprise you. **Made with** sets the library or engine.
- **Quick chat** (Ctrl+Q) is for questions to Claude that have nothing to do with your projects.
- **Claude app**: go on with the same conversation on your phone or at claude.ai.
- **GitHub**: import a project, and pull, push or publish with a button. A project can also get a **public page**, for downloads or as a showcase, while its source stays private.
- **The same files in every project**: a README, the checklist with what was decided, and for games a precise description of their look that the agent keeps to, and what you said after playing.
- Shortcuts for nearly everything (F1), five color themes, and a zoom (Ctrl and + or -).

**An agent asks something.** Click its amber card to read the conversation, and choose an answer. **Let it decide** leaves this one to the agent, **Always let it decide** all of them.

![An open agent asks which art style its game should use, with three suggestions to choose from](pictures/question.png)

**After a night.** The morning report shows what every agent did, with buttons to try it, to undo it or to answer.

![The morning report lists the agents that need you first, then errors and finished work, with pictures of the games](pictures/morning.png)

**You don't like it?** Choose a moment, look at what will change, and press **UNDO**. Even that can be taken back.

![The undo window lists two moments to go back to and the files that go back or go away](pictures/undo.png)

**Many at once.** The table shows every agent on one line, here in Daylight, one of the five color themes.

![Every agent on one line in a light color theme, with status, progress, commands, questions, model, effort and GitHub buttons](pictures/table.png)

**What the colors mean.** The welcome window shows it with an example.

![The welcome window explains the five states of a card next to an example](pictures/welcome.png)

**[The guide](GUIDE.md)** explains every button, menu and shortcut, and answers "How do I...?" questions. You can also
[let an agent explain SwarmDeck to you](GUIDE.md#let-an-agent-explain-swarmdeck).

## Good to know
- **Your plan:** several agents use it up faster than one. When a limit is reached, agents wait and go on by themselves. A smaller model, lower effort or fewer slots use less.
- **Your files:** agents work in their own folder and are told to stay there, but a command you allow can reach other folders too. Allow all commands only if you accept that.
- **Your projects** are in `SwarmDeck Agents` in your Documents, each in its own folder. The list of agents and your settings are in `%LOCALAPPDATA%\SwarmDeck`.
- **Closing SwarmDeck** pauses the agents. When you open it again, choose **Agents > Resume all**.
- **What SwarmDeck sends:** it asks GitHub once a day whether there is a newer version, and nothing about you or your projects goes along. You can switch that off. Your agents talk
  to Claude through Claude Code, with your account. [Privacy](PRIVACY.md) says it in full.

## Updates
When there is a newer version, SwarmDeck shows **VERSION ... IS OUT** at the top. It never changes itself:

1. Click the sign, then **DOWNLOAD**.
2. Close SwarmDeck. Agents that are working are paused.
3. Replace the old `SwarmDeck.exe` with the new one and open it. Then choose **Agents > Resume all**.

Your agents, projects and settings stay.

## If Windows warns you
The program isn't signed with a paid certificate, so Windows doesn't know who made it.

- **"Windows protected your PC"**: if you trust where the file came from, choose **More info**, then **Run anyway**.
- **Windows Security removes it as a virus**: leave your protection on, and ask the person you got the link from. Every release lists the SHA-256 of its file, so you can check
  that yours is the same: `Get-FileHash .\SwarmDeck.exe` in PowerShell.

## If something doesn't work
Not in this list? [Ask here](https://github.com/foqsi/SwarmDeck-Download/issues/new/choose). You need a GitHub account, and everybody can read it. This is also the place to report a bad AI answer.

**Starting**
- **Something is missing, but what?** Look at **Help > Getting started > YOUR PC**.
- **"Claude Code was not found"**: get Claude Code (step 3 above), then close SwarmDeck and open it again.
- **"Not logged in"**: press **SIGN IN** in **Help > Getting started > YOUR PC**, then send the agent a message to go on.
- **Opening SwarmDeck again only shows the window you already have**: that's intended.

**Agents**
- **An agent does nothing**: read the line at the top of its card. *Waiting for a free slot* means that enough others are working. *Waiting for your plan limit to reset* goes on
  by itself. An amber card waits for you.
- **There is no PLAY button**: there is nothing to start yet. Ask the agent: "Make a Play.cmd that starts it."
- **It asks for permission all the time**: click **COMMANDS** on its card and choose **Allow all commands**. It still asks you when something is unclear. The guide says what
  each choice allows.
- **It asks too many questions**, or **it never asks**: click **QUESTIONS** on its card.
- **The limits at the top show "--"**: they are known once an agent has worked.

**GitHub and folders**
- **"Git isn't installed"** or **"This needs the GitHub CLI"**: install it (step 3 above), then open SwarmDeck again.
- **PULL is gray**: pause the agent first. **The button with the arrow is gray**: nothing has been pushed to GitHub yet.
- **"Not everything could be moved"**: another program uses that project's folder. Close it, then press **TRY AGAIN**.

---
SwarmDeck is made by Tred Tech. It is an independent project and isn't made or supported by Anthropic. [Licenses](LICENSES.txt) of the software inside it.
