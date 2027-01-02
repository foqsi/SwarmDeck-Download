# The SwarmDeck guide

Everything on the screen of SwarmDeck, from top to bottom: what it is called, what it does and how to get there. Setting it up, updating it and what to do
when something doesn't work are on the [download page](https://github.com/foqsi/SwarmDeck-Download).

If you are an agent that helps someone with SwarmDeck: you can't see their screen, so ask what they see. Use the names in this guide exactly.
Capital letters may differ on screen.

- [How do I...?](#how-do-i)
- [Words and colors](#words-and-colors)
- [The screen at a glance](#the-screen-at-a-glance)
- [The menus](#the-menus) and [the signs next to them](#the-signs-next-to-the-menus)
- [The numbers at the top](#the-numbers-at-the-top) and [keeping a part of your plan](#your-plan)
- [The row above the cards](#the-row-above-the-cards)
- [Files](#files)
- [A card](#a-card), [several agents at once](#several-agents-at-once), [the table](#the-table), [the activity log](#the-activity-log) and [sessions in other windows](#open-in-other-windows)
- [An open agent](#an-open-agent), [undo](#undo) and [the Claude app](#the-claude-app)
- [When an agent asks you something](#when-an-agent-asks-you-something)
- [The card menu](#the-card-menu)
- [The windows](#the-windows): getting started, new agent, import, quick chat, night mode, morning report, tasks, search, and more
- [Permissions](#permissions), [labels](#labels), [GitHub](#github)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Models and effort](#models-and-effort)
- [Good to know](#good-to-know)
- [Let an agent explain SwarmDeck](#let-an-agent-explain-swarmdeck)

## How do I...?

| I want to | Do this |
|---|---|
| start a project | **File > New agent...** (Ctrl+N), describe it, press **Start agent** |
| give a game another look | choose an **Art style** in the New agent window. For a game you already have, tell its agent: "Give the game a new art style: watercolor. Keep how it plays." It writes that into `ART.md` and keeps to it |
| work on something I already have | **File > Import project...** (Ctrl+I): a GitHub link or a folder on this PC |
| ask something that isn't about a project | **File > Quick chat...** (Ctrl+Q) |
| see what an agent wrote | click its card; its conversation opens on the right |
| change something in a project | click its card, write in the message field, press Enter. It also works while the agent is busy |
| answer an agent | click the amber card, or **NEXT REQUEST** at the top right (Ctrl+J) |
| go on with a chat in the Claude app or on my phone | **CLAUDE APP** in the open agent, then **Use it in the Claude app too** |
| open a link an agent sent me | click it in the conversation. Right-click copies it |
| try what was built | **PLAY** on the card (F5 for the open agent) |
| take back what an agent did | point at your message in the conversation and press **Go back to before this**, or right-click the card and choose **Undo its work...** (Alt+U) |
| show an agent what I mean | take a picture with Windows+Shift+S, click the message field, press Ctrl+V. **+** next to the field adds a picture from a file |
| send the same instruction often | save it under **Agents > Saved and timed tasks...** (Ctrl+Shift+J), then right-click a card and choose **Saved tasks** |
| have something done at a certain time | right-click the card, **Send a task later...** |
| find something somebody wrote | **Edit > Search all conversations...** (Ctrl+Shift+F) |
| close the games I started | **File > Close games** (Ctrl+Shift+X) |
| stop an agent for a while, then go on | the pause button on the card, later the green button in the same place (F6) |
| break off what it is doing now | the red stop button on the card (F7). It then waits for your message |
| pause or continue everything | **Agents > Pause all** (Ctrl+Shift+P), **Agents > Resume all** (Ctrl+Shift+R) |
| stop the questions about commands | click **COMMANDS** on the card and choose **Allow all commands**; for everybody, **Permissions > Allow all commands** |
| stop the questions about the web | click **COMMANDS** on the card and tick **Use the web without asking**; for everybody, **Permissions > Allow web** |
| still be asked when something is unclear | click **QUESTIONS** on the card and choose **Ask me**. It works together with **Allow all commands** |
| stop its questions, too | click **QUESTIONS** on the card and choose **Let it decide**; for everybody, **Permissions > Every agent decides itself** |
| see a plan before it starts | click **QUESTIONS** on the card and choose **Plan first** |
| take a permission back | **Permissions > Make every agent ask again**, or click **Allow web** there again |
| let agents work at night | **Permissions > Night mode...** (Ctrl+Shift+N) |
| see what they did at night | click **MORNING REPORT** at the top, or **Agents > Morning report...** (Ctrl+Shift+B) |
| keep a part of my plan for myself | click **WEEKLY LIMIT** or **5-HOUR LIMIT** at the top and choose where agents stop, such as 80% |
| use less of my plan | a smaller **MODEL** or lower **EFFORT** on the card, or fewer **Slots** in the **Agents** menu |
| see what an agent uses of my PC | **CPU**, **GPU** and **RAM** on its card. Rest the mouse on them for more |
| keep my PC and my room cooler | **Agents > Cool mode** (Ctrl+Shift+K), and **Limit** below it |
| let agents test their games while I'm away | **Permissions > Let agents test games** (Ctrl+Shift+E). Switch it off when you're back: then you test. See [Who tests the games](#who-tests-the-games) |
| tell several agents the same | **Agents > Message all...** (Ctrl+Shift+M), or select them first and press **MESSAGE** |
| do something with several agents | tick the box at the top left of each card, or Ctrl+click the cards. Then use the buttons above the cards. See [Several agents at once](#several-agents-at-once) |
| delete several projects | select them, press **DELETE** above the cards (Del), check the list and type `DELETE`. They go to the Recycle Bin |
| know what a line in a menu does | rest the mouse on it: the explanation appears next to the menu |
| find an agent | the search field above the cards (Ctrl+F) |
| see only one kind of project | **LABEL: ALL** above the cards. **View > Sort by > Label** groups them instead |
| see only what needs me | click **NEED YOU** at the top; click it again to see all |
| find a project's files | the folder button on its card, or **FILES** above the cards |
| put a project on GitHub | **PUSH** on its card. The first time it asks for a name and who may see it |
| show a project to everybody, or offer it for download | right-click its card, **GitHub > Make a public page...** See [A public page](#a-public-page) |
| rename, rate, pin, remove or delete | right-click the card |
| put my pinned agents in order | drag a pinned card to another place. It lifts up and follows the mouse |
| make everything bigger or smaller | Ctrl and **+** or **-**. Alt+0 goes back to the normal size |
| know which model or effort to choose | point at it in the list: it says what it is for |
| change colors | **View > Color theme** |
| change a shortcut | **Edit > Keyboard shortcuts...** (F1), click one, press the new keys |
| hear a sound when an agent needs me | **Edit > Alerts > Flash and play a sound** |
| get a newer SwarmDeck | click **VERSION ... IS OUT** at the top, or **Help > Look for updates...** If you have it from the Microsoft Store, the Store does it by itself |
| see how it works without an account | **Help > Look at the demo...**: a second window with made-up agents |
| report an answer that is harmful or offensive | point at the answer and press **Report**, or **Help > Report an AI answer...** |
| see the welcome window again | **Help > Getting started...** |
| check that this PC has what agents need, or sign in to Claude | **Help > Getting started...**, then **YOUR PC** at the top of that window |

## Words and colors
An **agent** is one Claude working in one project folder. Its **card** shows how it is doing.

| Status | Color | Meaning |
|---|---|---|
| Queued | gray | waits for a free slot or for your plan limit; it starts by itself |
| Starting | gray | Claude is being started |
| Working | green | busy. You can still write to it |
| Needs you | amber | waits for your permission or your answer |
| Done | theme color | finished. A message gives it more work, also when it is asleep |
| Paused | gray | stopped in the middle of its work, by you or because SwarmDeck was closed. **Resume** continues |
| Error | red | something failed; the card says what. **Resume** tries again |

Elsewhere, the theme color marks what is chosen or can be chosen, green is running, amber needs attention and red is a failure or can't be undone easily.
Point at a button to read what it does and which shortcut it has. A gray button also says why it can't be used.

## The screen at a glance
From top to bottom:

1. **The menus**: File, Edit, View, Agents, Permissions, Help. On their right, signs for what needs attention.
2. **The numbers**: how many agents need you, work, wait and so on. On the right the time and your Claude plan's limits.
3. **The row above the cards**: files, filters, search, and how the agents are shown.
4. **The agents**, as cards or as a table. The file tree can be on their left, an open agent is on their right, and the activity log can be below them.

Drag the edge between two parts to change their width. SwarmDeck remembers its size, its place and how you set it up.

## The menus
Rest the mouse on a line of any menu to read what it does, or why it is gray.

**File**

| Item | Shortcut | What it does |
|---|---|---|
| New agent... | Ctrl+N | starts a new project |
| Import project... | Ctrl+I | brings in a project from GitHub or from a folder on this PC, and gives it an agent |
| Quick chat... | Ctrl+Q | asks Claude a quick question. It says **Quick chat: read the answer** when there is one |
| Close games | Ctrl+Shift+X | closes everything you started with Play. What a game hasn't saved is lost. A game in a browser tab isn't counted; close the tab yourself |

**Edit**

| Item | Shortcut | What it does |
|---|---|---|
| Find an agent | Ctrl+F | goes to the search field |
| Search all conversations... | Ctrl+Shift+F | finds messages you or an agent wrote. See [Search](#the-windows) |
| Select all agents | Ctrl+A | selects every agent in the list. See [Several agents at once](#several-agents-at-once) |
| Select none | Esc | nothing is selected any more |
| Model for every agent | | Opus, Sonnet, Haiku or Fable, also for agents you create later |
| Effort for every agent | | Low, Medium, High, Very high or Max, also for agents you create later |
| Alerts | Ctrl+Shift+S | what happens when an agent needs you, finishes or fails while you're in another window: Off, Flash the taskbar button, or Flash and play a sound |
| Keyboard shortcuts... | F1 | shows them all and lets you change them |

**View**

| Item | Shortcut | What it does |
|---|---|---|
| Files | Ctrl+B | the file tree on the left |
| Activity log | Ctrl+H | what every agent did last, at the bottom |
| Cards, Table | Ctrl+T switches | a card for every agent, or every agent on one line |
| Sort by | Ctrl+Shift+O: next | Order added, Name, Status, Progress, Last active, API value or Label. Pinned agents stay on top, in your own order once you have arranged them |
| Pictures on the cards | | the newest picture of each project on its card. Switched off, SwarmDeck doesn't take any either |
| CPU, GPU and RAM | | how much of your PC each agent uses. Switched off, the cards are a little lower and SwarmDeck doesn't measure it |
| Color theme | Ctrl+Shift+T: next | Cockpit, Phosphor, Synthwave, Blueprint or Daylight |
| Zoom in, Zoom out | Ctrl+Plus, Ctrl+Minus | everything bigger or smaller, from 70% to 200%. In a small window it stops earlier, so that everything still fits |
| Normal size | Alt+0 | back to 100% |

**Agents**

| Item | Shortcut | What it does |
|---|---|---|
| Next request | Ctrl+J | opens the next agent that waits for you |
| Message all... | Ctrl+Shift+M | sends one message to several agents |
| Saved and timed tasks... | Ctrl+Shift+J | instructions you send often, and ones that are sent at a time you choose. See [Tasks](#the-windows) |
| Morning report... | Ctrl+Shift+B | what each agent did last night. See [Morning report](#the-windows) |
| Pause all | Ctrl+Shift+P | stops every agent |
| Resume all | Ctrl+Shift+R | continues the agents that were stopped in the middle of their work or by an error, as slots become free. Finished ones stay as they are |
| Slots, − and + | Ctrl+Page down, Ctrl+Page up | how many waiting agents may work at the same time, 1 to 32. Agents you start yourself don't wait for a slot |
| Cool mode | Ctrl+Shift+K | all agents together use only a part of your processor, so it makes less heat. They need longer for it. While it's on, the top right shows **COOL MODE** with the limit; click that to switch it off |
| Limit, − and + | | how much of the processor that is, 10% to 90%. It counts at once, also for agents that are working. Below it you see how much they use now |
| Week: stop at, 5 hours: stop at | | keeps a part of your Claude plan free for you. See [Your plan](#your-plan) |

**Permissions** (explained under [Permissions](#permissions))

| Item | Shortcut | What it does |
|---|---|---|
| Allow all commands | Ctrl+Shift+C | every agent runs commands without asking, also ones you create later. It asks you to confirm. Click it again to take it back |
| Make every agent ask again | | takes that back, also when only some agents have it |
| Allow web | Ctrl+Shift+W | every agent uses the web without asking, also ones you create later. Click it again to take it back |
| Every agent asks me | | agents ask you when something is unclear |
| Every agent decides itself | | agents take what seems best instead of asking, also ones you create later |
| Let agents test games | Ctrl+Shift+E | on: agents open and play their games to test them. Off, as at first: they only build, and you test. See [Who tests the games](#who-tests-the-games) |
| Night mode... | Ctrl+Shift+N | agents work alone until a time you choose. While it is on, the item says until when, and a click ends it |

**Help**

| Item | Shortcut | What it does |
|---|---|---|
| Getting started... | | opens the welcome window of the first start again |
| Keyboard shortcuts... | F1 | the same as in the Edit menu |
| Look at the demo... | | opens a second window with made-up agents. You can try everything there; nothing in it is real, and it needs no Claude account |
| Report an AI answer... | | for an answer that is harmful, offensive or illegal. See [Report an answer](#the-windows) |
| Privacy... | | opens a page that says what SwarmDeck saves and who gets to see what |
| Look for updates... | | says whether there is a newer SwarmDeck, and which version you have. When there is one, it is called **Get version ...** With the app from the Microsoft Store it is called **Updates...** and opens the Store |

### The signs next to the menus
They appear only while they matter. In a narrow window the less important ones are left out.

- **NEXT REQUEST (2)**, amber: agents that wait for you. Click to open the next one.
- **CLAUDE ANSWERED** or **CLAUDE IS ANSWERING**: your quick chat. Click to open it.
- **ALL COMMANDS ALLOWED** or **COMMANDS ALLOWED: 3**, amber: agents that run commands without asking. Click to make them ask again.
- **NIGHT MODE UNTIL 09:00**: click to end night mode.
- **AGENTS TEST GAMES**: agents may open their games at any time. Click when you want to test them yourself again.
- **COOL MODE 50%**: all agents together use at most that much of your processor. Click to switch it off. It is amber when the limit doesn't work on this PC.
- **PLAN LIMIT REACHED**, amber: agents wait, because the limit you set for your plan is reached. Click to change it. See [Your plan](#your-plan).
- **MORNING REPORT**: a night is over and you haven't looked at the report yet. Click to open it.
- **VERSION 1.3 IS OUT**: there is a newer SwarmDeck. Click to see what is new and how to get it. The app from the Microsoft Store doesn't show it.

## The numbers at the top
- **NEED YOU, WORKING, QUEUED, PAUSED, ERRORS, DONE** count your agents. Click one to see only those; click it again to see all. Alt+1 to 6 does the same.
- **API VALUE**: what the work of all agents would cost at API prices. It is an estimate, not a bill.
- The time and date.
- **WEEKLY LIMIT** and **5-HOUR LIMIT**: how much of your Claude plan is used, and when it starts again. "--" means that no agent has worked in this period yet.
  Click one to choose where agents stop; a small line then marks that place.

In a narrow window, the ones on the right are left out one by one; the 5-hour limit stays longest.
A box with **Setup needed** appears below when Claude Code can't be found on this PC.

### Your plan
Agents use the same Claude plan as you do. So that they don't use up all of it, choose where they stop: click **WEEKLY LIMIT** or **5-HOUR LIMIT** at the top, or open the
**Agents** menu.

- **Week: stop at** and **5 hours: stop at** go from 5% to 95%. **Off** is the standard.
- When that much is used, agents stop and wait. They go on by themselves when the limit resets, or when you raise it.
- If you write to an agent or press **START NOW**, it answers anyway. Quick chats are never stopped.
- The numbers come from Claude while agents work, so it can get a little more than you chose.

## The row above the cards
From left to right:

- **FILES** shows or hides the file tree (Ctrl+B).
- **ALL, NOT PLAYED, PLAYED, NEEDS WORK** show only some projects, and "2/3 played" counts them. They appear once there is something to play.
  While agents are selected, the buttons for [several agents](#several-agents-at-once) are here instead.
- **Find an agent** searches names, labels, folders and what agents are doing (Ctrl+F).
- **LABEL: ALL** shows only one kind of project (Ctrl+Shift+L: the next one).
- **SORT: ...** is the order of the agents.
- The two icons for **cards** and **table** (Ctrl+T).
- The **keyboard** opens the shortcuts (F1).
- The **half-filled circle** changes the color theme.
- The **>_** sign at the very right shows or hides the activity log (Ctrl+H).

In a narrow window sort, label and search are left out, in that order. **Ctrl+0** shows every agent again, whatever you chose here.

## Files
**FILES** (Ctrl+B) shows a tree of your projects on the left.

- It starts with every folder closed. Click a folder to look inside, and again to close it.
- The **folder icon** at the end of a row opens that folder in Explorer. The one at the top opens the folder with all projects. **«** hides the tree.
- Double-click a file to open it. Pictures, sounds, videos, web pages and documents open in their usual program, other text opens in Notepad.
  Programs and scripts are never run from here, only shown in their folder. **PLAY** is for running a project.
- Right-click a row for **Open**, **Show in Explorer** and **Copy its path**.
- If you open an agent while the tree is there, its folder comes into view.
- **OTHER PLACES** lists projects that are not in the usual folder.
- Hidden files are left out, and a folder shows its first 1000 entries.

## A card
Click a card to open the agent. Right-click it for [its menu](#the-card-menu). From top to bottom:

- **Top line**: a light in the color of the status, the number of the card (Ctrl+1 to 9 opens it), a pin if you pinned it, the name and the status.
  Point at the card and a box appears in place of the number. Tick it to [select](#several-agents-at-once) the agent.
- **What it is doing now**, and on the right the GitHub buttons: **PUSH** uploads, **PULL** gets the newest version, and the arrow leaving a box opens
  the project's GitHub page. A number says how much is waiting. See [GitHub](#github).
- **The label** and the folder the project is in. Click it to change the label.
- **Signs**, if there are any: PLAYED, UPDATED SINCE YOU PLAYED, NOT PLAYED, your rating (LOVE IT, OK, NEEDS WORK), IN CLAUDE APP, and NIGHT 09:00 for night mode.
- **The newest picture** of the project, if there is one. Point at it to see it bigger, click it to open it. Agents save pictures when they test their work, in the
  folder `shots`, and SwarmDeck takes one of a game's window now and then while you play. **View > Pictures on the cards** switches them off.
- **Your note**, and the end of its last message.
- **CONTEXT**: how full the memory of the conversation is. **API VALUE**: what its work would cost at API prices. **ACTIVE**: when it last did something.
  **LAST HOUR**: how busy it was.
- **The bar** with a number such as 3/5: how much of its own checklist is done.
- **CPU, GPU, RAM**: how much of your processor, graphics card and memory the agent uses now. The line below each one shows its part of the whole PC.
  That is Claude itself, every program the agent has started, and its game while you play it with **PLAY**. A game that opens in your browser isn't counted,
  because your browser is yours. An agent that is paused uses nothing and shows `--`. **View > CPU, GPU and RAM** switches the line off.
- **COMMANDS, QUESTIONS, MODEL, EFFORT**: click one to change it for this agent. It counts at once, also while the agent works.
  - COMMANDS is what it may do without asking: ASK FIRST, ALLOW ALL or ASK ALWAYS. See [Permissions](#permissions).
  - QUESTIONS is who decides when something is unclear: ASK ME, IT DECIDES or PLAN FIRST. See [Permissions](#permissions).
  - MODEL is Opus, Sonnet, Haiku, Fable or Default, which leaves the choice to Claude Code. See [Models and effort](#models-and-effort).
  - EFFORT is Low, Medium, High, Very high, Max or Default. Higher thinks longer and uses more of your plan. Default is your own Claude Code setting
    and counts from the agent's next start.
  - Point at a model or an effort level to read what it is for, how fast it is and how much it uses.
- **The buttons** at the bottom, from left to right:
  - **PLAY** starts what the agent built. It is there once there is something to start, and green when you haven't tried it yet.
  - **Pause**. On a stopped agent it is a green **Resume** button; on a waiting one it starts the agent now. On a finished agent it puts the agent to
    sleep, which frees memory; a message wakes it.
  - **Stop** (red) breaks off the current task. The agent then waits for your message.
  - **The speech bubble** sends a message without opening the agent.
  - **The folder** opens the project's folder.
  - **...** opens the menu.

A card that asks for something turns amber and shows the request instead. See [When an agent asks you something](#when-an-agent-asks-you-something).

## Several agents at once
Select agents to do something with all of them. It works with cards and in the table.

**Selecting**
- Point at a card and tick the **box** at its top left, or hold **Ctrl** and click the card. Once one is selected, every card shows its box.
- Hold **Shift** and click another card to select everything in between.
- **Ctrl+A** selects every agent in the list. Choose a label or search for something first to get only those.
- **Esc** or **NONE** selects nothing any more. A normal click still opens an agent, and the selection stays.

**The buttons above the cards**
- **3 SELECTED**: point at it to read the names. It also tells you if some of them are not in the list now, for example because of a search.
- **ALL**, **NONE**, **MESSAGE**, **PAUSE**, **RESUME** and **DELETE** (Del). In a narrow window some are left out. They are all in the menu, too.
- **MORE**, or a right-click on one of the selected cards, opens a menu for all of them: **Message...**, **Saved tasks**, **Pause**, **Resume**, **Stop current task**,
  **Pin to top**, **Unpin**, **Mark as played**, **Mark as not played**, **My rating**, **Label**, **Commands**, **Questions**, **Model**, **Effort**,
  **GitHub** (Pull, Push and Check for updates), **Select none**, **Remove from dashboard...** and **Delete projects and files...**
  A number such as **Pause (2)** says for how many of them it counts.
- **Push** uploads only what is already saved in a project's history. If a project has changed files, use **PUSH** on its card, so you see what goes out.

**Removing and deleting several**
- **Remove from dashboard...** takes the agents away, their files stay. **Delete projects and files...** moves the whole project folders to the Recycle Bin.
- A window lists all of them first. Some may stay, with the reason in amber: an agent that is working, or a project outside SwarmDeck's own folder.
  **PAUSE THEM** pauses the ones that are working, so they can go, too.
- To delete, type `DELETE` and press **MOVE 3 TO RECYCLE BIN**.

## The table
**View > Table** (Ctrl+T) shows every agent on one line, with the same information and buttons as the cards:
AGENT, LABEL, FOLDER, STATUS, DOING, LAST HOUR, PROGRESS, COMMANDS, QUESTIONS, MODEL, EFFORT, CONTEXT, API VALUE, ACTIVE, CPU, GPU, RAM, GITHUB and the buttons.
In a narrow window the less important columns are left out. A dot after the name means that you played it: green, or amber if it changed since.

## The activity log
**View > Activity log** (Ctrl+H) lists at the bottom what every agent did, the newest first. Click a line to open that agent. Failures are red.
It is left out while the window is too low for it.

## Open in other windows
Below the cards, **OPEN IN OTHER WINDOWS** lists Claude sessions that run in VS Code or a terminal. Click one to read along. You can't write to it from here.
**CONTINUE HERE** makes a copy of the conversation as a new agent; the original stays where it is. If both work in the same folder, stop the original first.

## An open agent
Click a card, or press Ctrl+1 to 9, and the agent opens on the right. Alt+Down and Alt+Up go to the next and previous one.

- **Buttons at the top**: **PLAY** (F5); **PAUSE**, **RESUME** or **START NOW**, whichever fits (F6); **STOP** for the current task (F7);
  **MORE** for the menu (Ctrl+.); **CLOSE** (Esc).
- Below them the status, the label, **CLAUDE APP** (see [The Claude app](#the-claude-app)), and **VIEW**, **PULL** and **PUSH** for GitHub.
- **COMMANDS, QUESTIONS, MODEL, EFFORT** and the same numbers as on the card, then your note.
- **The checklist**, such as "3 of 5 done · next: ...". Click it to show or hide the whole list (Ctrl+G).
- **The conversation.** What the agent did in between is folded into lines such as "12 steps"; click one to see the steps, and a step to see its details.
  Point at a message for **Copy**, at one of yours for **Go back to before this** (see [Undo](#undo)), and at an answer for **Report**. **Jump to latest** appears when you have scrolled up (Alt+End).
- **Links** in the conversation are underlined. A click opens a web page in your browser, and a file or folder of the project the same way as in
  [Files](#files): programs and scripts are never run, only shown in their folder. Point at a link to see where it really goes, right-click it to copy it.
  This works in **Quick chat** too. A page such as `http://localhost:3000` only opens while the agent's web server runs.
- **The message field** at the bottom (Ctrl+M). Enter sends, Ctrl+Enter starts a new line. A working agent gets your message right away and keeps working,
  a paused or finished one starts again. What you typed but didn't send stays there.
- **Pictures** in a message: paste one with Ctrl+V, or press **+** next to the field and choose **Add a picture...** Windows+Shift+S takes a picture of a part of your screen.
  They are shown above the field until you send them; the **x** takes one out again. A message can have 10.
- **+** also has your **Saved tasks**, **Save this text as a task...** and **Send this text later...**

## Undo
SwarmDeck saves the files of a project each time you send its agent a message. If you don't like what came out of it, go back:

1. Point at your message in the conversation and press **Go back to before this**. Or choose **Undo its work...** in the card menu (Alt+U) and pick the moment.
2. The window lists the files that would change: **goes back** to the older version, **returns** because it was deleted since, or **goes away** because it is new.
3. Press **UNDO**. If the agent is working, press **PAUSE IT FIRST** before that.

- **You can take it back.** The files of now are saved first and appear in the same list as "Before you went back to: ...".
- The agent is told about it with your next message, so it doesn't work on with files that are gone.
- If there is a packaged build, it stays the newer one. **Then let the agent make the finished build again** solves that.
- **What undo doesn't touch**: saved games and everything else the project's `.gitignore` names, passwords in `.env` files, downloaded packages, builds, files over 50 MB, and
  files outside the project's folder. What is already on GitHub or online stays there, too.
- It needs Git. The last 40 moments are kept for each agent, on your PC. Very big projects can't be saved; the window then says so.
- Undo is for what an agent did since version 1.9. There is nothing to go back to from before that.

## The Claude app
An agent's conversation can be in the Claude app too: on this PC, on your phone and at claude.ai. Both sides show the same, and you can write on either.

- Press **CLAUDE APP** in the open agent, or choose **Claude app** in its menu, then **Use it in the Claude app too**. In the app, look under **Code** for the
  agent's name. **Open it at claude.ai** opens it in the browser.
- **Quick chat** has the button too.
- When the agent asks you something, you can answer on either side.
- It works while SwarmDeck is open, the PC is awake and the agent isn't paused or put to sleep. After a restart the agent is there again by itself, unless it was
  paused in the middle of its work: then it waits for **Resume**.
- The button is blue while it is connected, and amber when the connection is lost. SwarmDeck then tries again by itself.
- The conversation goes through your own Claude account, so whoever is signed in there can read it and tell the agent what to do. It is off until you switch it on,
  for each agent separately.

## When an agent asks you something
The card turns amber, **NEXT REQUEST** appears at the top right, and the taskbar button flashes if you're in another window. The title says what it is about:

| Title | Your choices on the card | In the open agent |
|---|---|---|
| Wants to run a command | ALLOW, DENY, ALLOW ALL | Allow, Allow all commands, Deny |
| Wants to search the web, Wants to read a web page | ALLOW, DENY, ALWAYS, FOR ALL | Allow, Always allow, Allow for all agents, Deny |
| Wants to edit a file, Wants to use ... | ALLOW, DENY | Allow, Always allow (not for every request), Deny |
| Has a question | ANSWER opens the agent | choose or type an answer, then Send answer. Let it decide leaves this one to the agent, Always let it decide all of them |
| Plan ready for review | REVIEW opens the agent | Approve plan, or Keep planning |

If several things wait, questions and plans come first, so you can answer them while a command still waits.

- **Allow** counts for this one time. **ALLOW ALL** and **Allow all commands** let this agent run every command from now on.
- **ALWAYS** lets this agent use the web from now on, **FOR ALL** every agent. For other requests, point at **Always allow** to read what it covers.
- When you deny something in the open agent, you can type in **Or say what to do instead**. For a plan it is **What should change?**
- A card shows **REVIEW** when the request is too long for it. Buttons that don't fit are left out, and the open agent has them all.
- The buttons work once the request has been on screen for a moment, so that a click meant for something else can't allow it.
- From the keyboard: Alt+A allows or sends your answer, Alt+D denies. What Claude marks as dangerous has a red text and needs the mouse to allow.

## The card menu
Right-click a card, press **...** on it, or press **MORE** in the open agent (Ctrl+.).

- **Play**, **Mark as played**, **Mark as not played**
- **My rating**: Love it, OK, Needs work, No rating
- **Label**: Automatic, a usual one, or your own
- **Add a note...** or **Edit note...**: only you see it, the agent doesn't
- **Ask for a change...**: sends a message
- **Saved tasks**: sends one of them right away. **Send a task later...**: at a time you choose
- **Undo its work...**: see [Undo](#undo)
- **Resume**, **Start now**, **Pause** or **Put to sleep**, whichever fits, and **Stop current task**
- **Select** or **Take out of the selection** (Ctrl+click): see [Several agents at once](#several-agents-at-once). A right-click on one of several selected cards opens
  the menu for all of them instead
- **Pin to top**, **Unpin**, and for pinned agents **Move earlier** and **Move later**. You can also drag a pinned card, or its line in the table, to another
  place among the pinned ones: it lifts up and follows the mouse, the others make room, and cards it can't trade places with fade. Esc cancels. Agents that need you are above the pinned ones until you answer, then they go back to their place.
- **Commands**, **Questions**, **Model**, **Effort**: the same as on the card
- **GitHub**: see [GitHub](#github)
- **Claude app**: see [The Claude app](#the-claude-app)
- **Rename**, **Open folder**
- **Remove from dashboard...**: the agent goes, its files stay. Pause it first.
- **Delete game and files...**: moves the whole project folder to the Recycle Bin and removes the agent. You have to type the folder's name. It works only for
  projects in SwarmDeck's own folder that nothing else uses, and only while the agent isn't working.

At the bottom are the folder, what the work would cost at API prices, and how full the conversation's memory is.
**Played** is set when you press PLAY and becomes UPDATED SINCE YOU PLAYED when the project changes afterwards. Marks, ratings and notes are only for you.

## The windows
**Getting started** opens by itself at the first start, and later with **Help > Getting started...**. **NEXT** (Enter) and **BACK** go through its pages, a
click on a name at the top opens that page, and **SKIP** (Esc) closes it. **LOOK AT THE DEMO** opens a second window with made-up agents.
- **WELCOME**: what SwarmDeck does, and the folder your projects go to.
- **YOUR PC**: whether Claude Code, your Claude account, Git, Node.js and the GitHub CLI are ready. **GET IT** opens the download page, **SIGN IN** signs in
  to Claude, and **CHECK AGAIN** looks once more. An amber dot next to the name means that agents can't start yet.
- **THE CARDS**: click a status to see what a card looks like then. Point at the buttons of that card to read what they do.
- **PERMISSIONS**: when new agents ask you, about commands and about questions. See [Permissions](#permissions).
- **START**: choose a color theme, then **New agent**, **Import a project** or **Quick chat**. **LOOK AROUND FIRST** closes the window.

**New agent** (Ctrl+N)
- **What should it make?** is the first task. The more you say, the better.
- **Name** is optional; without one, the first words of the task are used.
- **Commands**, **Questions**, **Model**, **Effort** and **Use the web without asking** can be changed later on the card. Your choices are kept for the next agent.
- **Label** decides the folder. With **Game** there are three more choices:
  - **Art style**: **Surprise me** picks three styles at random, and the agent takes the one that suits the game best, so your games don't all look the same. Or choose one, such as
    Pixel art, Clay or Comic book. **As I describe it** adds nothing. If you describe a look in your task, yours counts.
  - **Made with**: the library or engine, such as PixiJS and Phaser for 2D or Three.js and Babylon.js for 3D. Normally the agent decides.
  - **Make it ready for Steam**: the agent packages the game for Steam, and keeps lists of licenses and of what AI made.
  - Your choices are added to the first message. The agent writes the look it decided on into `ART.md` in the project.
- **Folder** shows where the project goes. **Change** lets you choose another one. Two agents can't share a folder.
- **Start agent** starts it right away.

**Import project** (Ctrl+I)
- Paste a GitHub link, pick one of your own repositories from the list, or press **Browse** for a folder on this PC.
- For a folder, choose **Work on a copy** (the original stays as it is) or **Work in that folder itself**.
- **First task for the agent** is filled in: it reads the project and tells you about it, without changing anything. Write something else if you like.
- **IMPORT AND START AGENT**. If the project has Claude settings that could start programs on your PC, SwarmDeck warns you first; **START ANYWAY** goes on.

**Quick chat** (Ctrl+Q)
- For quick questions to Claude that have nothing to do with your projects. It can search the web, but it can't see or change your files or your agents.
- You can close it while Claude answers (Esc, **CLOSE**, or a click next to it). A sign at the top says when the answer is there.
- **EARLIER** has your last ten chats, **NEW CHAT** starts an empty one. **MODEL** and **EFFORT** start at Sonnet and Low, and your choice is kept.

**Night mode** (Ctrl+Shift+N)
- Agents work alone until the hour you choose. They run commands without asking, answer their own questions, try again after errors and wait for plan limits.
- Edits outside their folder and commands that Claude marks as dangerous are declined. So is the web, unless you allowed it before.
- New work stops at 85% of your weekly limit, or at the limit [you chose](#your-plan).
- **Also resume agents that were stopped in the middle of their work** starts those too.
- At the end, or when you click the sign at the top, agents ask you again, and the morning report is ready.
- Leave SwarmDeck open and the PC on. SwarmDeck keeps the PC awake while agents work.

**Morning report** (Ctrl+Shift+B)
- Lists every agent that worked in the last night, first the ones that need you, then the ones that failed, then the finished ones.
- For each one: what it finished from its checklist, what went wrong, its last message and the newest picture.
- **ANSWER** or **OPEN** opens the agent, **PLAY** starts what it built, **UNDO** shows what it changed in that night and can take it back.
- **LAST 24 HOURS** shows the same for the last day, also without night mode.

**Tasks** (Ctrl+Shift+J)
- **SAVED TASKS**: instructions you send often. Some are there already; change or delete them as you like. **SEND TO...** sends one to the agents you tick. Working agents get it
  right away, the others start on it when a slot is free.
- **AT A SET TIME**: **NEW TIMED TASK** asks for the agent, the day, the time and what it should do: once, every day, Monday to Friday or every week.
- SwarmDeck has to be open and the PC on. A task that was missed is sent at the next start. If the agent is busy, it finishes that first.

**Search** (Ctrl+Shift+F)
- Finds messages with all of your words in the conversations of all your agents, also old ones that are no longer shown. Capital letters don't matter.
- Click one to read all of it. **GO TO THIS MESSAGE** opens the agent at that place.

**Message several agents** (Ctrl+Shift+M): to **The selected agents**, if you selected some, to the **Agents working now**, or to **All agents in the current list**, which means the ones you see. The others
start on it when a slot is free.

**Keyboard shortcuts** (F1): see [Keyboard shortcuts](#keyboard-shortcuts).

**Report an answer** (**Report** next to an answer when you point at it, or **Help > Report an AI answer...**)
- For answers that are harmful, offensive or illegal. **OPEN THE PAGE** opens a form for the maker of SwarmDeck in your browser. You need a GitHub account for it.
- That page is public, so leave out everything private. SwarmDeck sends nothing by itself; **COPY THE ANSWER** copies it, so you can paste it there.

**Updates** (**Help > Look for updates...**)
- This is for `SwarmDeck.exe` from the download page. The app from the Microsoft Store is updated by the Store.
- SwarmDeck looks for a newer version when it starts, and once a day after that. It only tells you; it never changes itself.
- When there is one, the window says what is new and what to do. **DOWNLOAD** opens its page on GitHub, and **SHOW MY FILE** opens the folder with the
  `SwarmDeck.exe` you are using, so you can replace it.
- **LATER** keeps the sign at the top. **SKIP THIS VERSION** hides it until the version after that.
- Untick **Look for updates once a day** if you don't want it. SwarmDeck sends nothing about you or your projects.

## Permissions
Two choices for every agent, and neither changes the other. An agent can run all commands and still ask you what you want.

**COMMANDS** on its card is what it may do without asking:

| Choice | On the card | What it means |
|---|---|---|
| Ask before commands | ASK FIRST | edits files in its own folder freely, asks before most commands. This is the standard |
| Allow all commands | ALLOW ALL | runs any command without asking, also ones that reach outside its folder |
| Ask before everything | ASK ALWAYS | asks before every edit and most commands |

**QUESTIONS** on its card is who decides when something is unclear:

| Choice | On the card | What it means |
|---|---|---|
| Ask me | ASK ME | asks you when something important is unclear, and waits for your answer. This is the standard |
| Let it decide | IT DECIDES | doesn't stop to ask. It takes what seems best and tells you at the end |
| Plan first | PLAN FIRST | shows you a plan and starts when you approve it. After that it is ASK ME |

**Use the web without asking** is below the choices for COMMANDS: it covers searching the web and reading web pages.

- An agent may also start with a plan on its own. The button then shows PLAN FIRST until you approve the plan.
- Commands that Claude marks as dangerous, such as deleting a system folder, and edits outside the agent's folder still ask.
- Agents are told to stay in their own folder, but an allowed command can reach others. Allow all commands only if you accept that.
- The **Permissions** menu does the same for every agent at once.

### Who tests the games
**Permissions > Let agents test games** (Ctrl+Shift+E) is one switch for all agents whose project has the label Game.

- **Off**, as at first: agents don't open their games, not even hidden, and take no screenshots. They build the game and check the code. Then they tell you what to try, and keep a list
  of it in `AGENTS.md` under **To test**. Tell them what you noticed while playing; they write that down too.
- **On**, for when you don't use your PC: agents open and play their games, take screenshots, compare them with `ART.md` and fix what they find. They also go through the list of what
  nobody has tried yet. **AGENTS TEST GAMES** is at the top right while it's on.
- You can change it at any time. Agents that are working hear about it at once, the others with your next message.
- It stays as it is until you change it, also after night mode ends and after a restart.
- It is an instruction to the agents, not a lock. If you ask one in a message to start the game, it does.

## Labels
- A label says what a project is: Game, App, Website, Server, Tool, Bot, Library, Mod, Extension, Experiment, Other, or one you type yourself (up to 24 characters).
- Click the label on a card to change it (Ctrl+L for the open agent). **Automatic** goes by the files in the folder.
- The label decides the folder: a game is in `games`, an app in `apps`, and "My Kind" in `my-kind`. With another label the project moves there once its agent rests.
  The agent keeps its conversation and is told about the new place. Projects outside SwarmDeck's folder stay where they are.
- If another program uses the folder, the project stays where it is and keeps working. SwarmDeck says which program it is, and **TRY AGAIN** moves it later.

## GitHub
SwarmDeck uses the PC's own `git` and the GitHub CLI (`gh`), signed in as you. It stores no passwords or tokens.

- **PUSH** uploads. If files have changed, it first shows them and asks what changed. A project that isn't on GitHub yet gets a repository from the same button:
  private, unless you choose public.
- **PULL** gets the newest version. It never overwrites your changes: unsaved ones stop it, and if both sides have changed, **LET THE AGENT MERGE THEM** solves it.
  Pause the agent first.
- **The arrow leaving a box** (**VIEW** in the open agent) opens the project's page in your browser. It is gray until something was pushed.
- Before every upload, files that look like passwords or keys and files over GitHub's size limit are pointed out.
  `.env` files, `node_modules` and builds are left out.
- **GitHub** in the card menu has the rest: **Publish to GitHub...**, **Commit changes...** (saves them only on this PC), **Pull**, **Push**, **Check for updates**,
  **Open on GitHub**, **Copy link**, **Invite someone...**, **Release a playable build...** (uploads the newest packaged build) and **Sign in to GitHub**.
- A **packaged build** is what the agent makes for others. SwarmDeck looks for it in the project's folders `dist` and `release`: the unpacked build of an Electron app, which it
  uploads as a zip file, or else the newest single file, such as a `.zip` or `.exe`.
- The numbers are checked after an agent finishes, and every ten minutes for all projects.

### A public page
Your project can stay private and still have a page that everybody can see. The page is a repository of its own. It gets what is in the folder `public-page` of your project,
and nothing else: your source code and its history are never on it.

1. Right-click the card and choose **GitHub > Make a public page...**
2. Choose what it is for. **Releases**: people download the finished program there. **Showcase**: a description and pictures, nothing to download.
3. Press **LET THE AGENT WRITE IT**. The agent writes the text and takes pictures of the project, in the folder `public-page`.
4. When it's done, choose **Make a public page...** again. **LOOK AT IT** opens the folder. **PUT IT ONLINE FOR EVERYONE** does what it says.

From then on, the same menu has:

- **Push to public page...**: shows what has changed in the folder and puts it online. To change the page, tell the agent what should be different, then push.
- **Release a build there...**: offers the newest packaged build for download, with a version and notes.
- **Open public page** and **Copy its link**.
- **Forget public page**: SwarmDeck no longer offers to push to it. The page stays online until you delete it on GitHub.
  Making a page with the same name later finds it again.

Your email address isn't on the page: uploads carry GitHub's no-reply address.

## Keyboard shortcuts
F1 lists them all. Click one there and press other keys to change it; Backspace removes it, **RESET** brings the old one back. These are the standard ones:

**General**

| Shortcut | What it does |
|---|---|
| Ctrl+N | New agent |
| Ctrl+I | Import a project |
| Ctrl+Q | Open a quick chat |
| Ctrl+F | Find an agent |
| Ctrl+Shift+F | Search all conversations |
| F1 | Show these shortcuts |

**Move around**

| Shortcut | What it does |
|---|---|
| Ctrl+1 to 9 | Open an agent by its number |
| Alt+Down | Next agent |
| Alt+Up | Previous agent |
| Ctrl+J | Next agent that needs you |
| Ctrl+M | Write to the open agent |
| Alt+End | Go to its latest message |
| Alt+Page up | Scroll the conversation up |
| Alt+Page down | Scroll the conversation down |

**The open agent**

| Shortcut | What it does |
|---|---|
| F5 | Play |
| F6 | Pause or resume |
| F7 | Stop its current task |
| Alt+A | Allow its request, or send your answer |
| Alt+D | Deny its request |
| Ctrl+L | Change its label |
| Ctrl+D | Pin to the top, or unpin |
| Alt+Shift+Up | Move it earlier among the pinned ones |
| Alt+Shift+Down | Move it later among the pinned ones |
| Ctrl+E | Edit your note |
| Ctrl+K | Mark as played, or not played |
| Ctrl+Shift+1 to 4 | Rate: 1 love it, 2 OK, 3 needs work, 4 none |
| F2 | Rename |
| Ctrl+O | Open its folder |
| Ctrl+G | Show or hide its checklist |
| Alt+U | Undo its work |
| Ctrl+Shift+U | Push to GitHub |
| Ctrl+Shift+D | Pull from GitHub |
| Ctrl+Shift+G | Open its GitHub page |
| Ctrl+. | Open its menu |

**Every agent**

| Shortcut | What it does |
|---|---|
| Ctrl+Shift+M | Message several agents |
| Ctrl+Shift+J | Saved and timed tasks |
| Ctrl+Shift+P | Pause all |
| Ctrl+Shift+R | Resume all |
| Ctrl+Shift+X | Close all games you started |
| Ctrl+Shift+C | Allow all commands, or take it back |
| Ctrl+Shift+W | Allow the web for every agent, or take it back |
| Ctrl+Shift+N | Night mode on or off |
| Ctrl+Shift+B | Morning report |
| Ctrl+Shift+K | Cool mode on or off |
| Ctrl+Shift+E | Let agents test games, or leave it to you |
| Ctrl+Page up | One more slot |
| Ctrl+Page down | One slot fewer |
| Ctrl+Shift+S | Alerts: off, flash or sound |

**What you see**

| Shortcut | What it does |
|---|---|
| Alt+1 to 6 | Only one status: need you, working, queued, ... |
| Ctrl+Shift+L | Only the next label |
| Ctrl+0 | Every agent again |
| Ctrl+T | Cards or table |
| Ctrl+B | Show or hide the files |
| Ctrl+H | Activity log on or off |
| Ctrl+Shift+O | Next sort order |
| Ctrl+Shift+T | Next color theme |
| Ctrl+Plus, Ctrl+Minus | Everything bigger or smaller |
| Alt+0 | Normal size |

Always the same: Ctrl+A selects all agents, Ctrl+click and Shift+click select some, Del deletes the selected ones or the open one after asking you,
Esc selects none or closes what is open, Enter sends, Ctrl+Enter starts a new line, and a click with the right mouse button (or the Menu key) opens a card's menu.
Shortcuts with Ctrl or Alt and the F keys also work while you type. The ones for the open agent need an agent that is open.

## Models and effort
SwarmDeck shows this when you point at a model or an effort level. It follows Anthropic's own descriptions (December 2026).

| Model | What it is for | Speed | Usage |
|---|---|---|---|
| Opus | big jobs in many steps, such as building a program. The best one to start with | medium | high |
| Sonnet | the best mix of speed and intelligence, for lighter work with a clear goal | fast | medium |
| Haiku | simple tasks and quick questions | fastest | lowest |
| Fable | your hardest and longest jobs, when Opus isn't enough. Some plans don't include it: then it costs extra, and Claude doesn't ask first | medium | highest |
| Default | the model set in your own Claude Code; if you never chose one, usually Opus | | |

| Effort | What it is for |
|---|---|
| Low | small changes and questions where you look at every result. Fastest, uses the least, checks its own work less |
| Medium | everyday work with a clear goal, such as adding a feature |
| High | tricky work, such as finding a bug in a project that already exists. Thinks longer and checks more |
| Very high | long and difficult jobs |
| Max | the hardest problems you want solved without you. Uses the most, and is often only a little better than Very high |
| Default | the level set in your own Claude Code; if you never chose one, usually Medium |

## Good to know
- **Closing SwarmDeck** pauses every agent. Afterwards, **Agents > Resume all** continues the ones that were working. Games stay open.
- **Agents know nothing about SwarmDeck.** They can't see your screen or press its buttons. [One can learn it from this guide](#let-an-agent-explain-swarmdeck).
- **PLAY** uses a file named `Play.cmd` (or `index.html`) in the project's folder. If it is missing, ask the agent to make one.
- **Every project has the same files**, which agents keep up to date. New projects start with them; in older ones, agents add them when they next change something.
  - `README.md` says what the project is and how to start and build it, as on GitHub.
  - `AGENTS.md` has the checklist you see on the card, under **Progress**, and what was decided and why, under **Design decisions**. In older projects the checklist may
    still be in `PROGRESS.md`; that works too.
  - In a game, `AGENTS.md` also says what the game is and what makes it fun, how to work on it, what nobody has tried yet, which ideas are open, and what you said after playing.
  - `ART.md` is only for games: your wishes, the style, colors with their codes, typefaces, shapes, light, menus, motion, sound, and what would spoil the look. What you say about the
    look goes there first, then into the game. Agents add details, but only you change the style. You can also write in it yourself.
- **A long conversation** fills its memory (CONTEXT). Claude Code shortens it by itself, so you don't have to do anything.
- **The window** opens with the size and place it had when you closed it.
- **Your settings and the list of agents** are in `%LOCALAPPDATA%\SwarmDeck`; the projects are in their own folders.
- **The app from the Microsoft Store** has them in the folder `.swarmdeck` in your user folder instead, and Windows leaves that alone when you uninstall the app. At its first start
  it takes over the agents and settings of your `SwarmDeck.exe`. From then on, use only one of the two.

## Let an agent explain SwarmDeck
Agents can't see your screen, and SwarmDeck doesn't tell them what its buttons do. An agent that should help you with SwarmDeck needs two files in its folder:

1. Make a folder named `SwarmDeck Helper`. Open the [download page](https://github.com/foqsi/SwarmDeck-Download), open **README.md** and **GUIDE.md** there one after
   the other, and save each with the **Download raw file** button into that folder.
2. In SwarmDeck, choose **File > Import project**, press **Browse** and pick the folder.
3. As the first task, write: *Read README.md and GUIDE.md in your folder. They describe SwarmDeck, the program I'm using right now. You can't see my
   screen. When I ask how to do something, answer from these files in short steps, with the exact names of the buttons. If the files don't say it,
   tell me so instead of guessing. Don't change anything.*
4. Press **IMPORT AND START AGENT**, then ask your questions in its message field.

- **It should see your screen?** Press Windows+Shift+S and mark a part of it, then click the message field and press Ctrl+V.
- **Quick chat** can't do this job: it never sees files.
- After an update of SwarmDeck, replace the two files, so the helper knows the new buttons.
