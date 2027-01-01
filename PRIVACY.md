# Privacy

*For SwarmDeck, the Windows program, and SwarmDeck Desktop, the same program as an app in the Microsoft Store, by Tred Tech. Last changed on December 31, 2026.*

**In short:** SwarmDeck has no account, no ads and no tracking. It doesn't send anything to its maker. What you and your agents do stays on your PC, except for what goes to the services below, with your own accounts.

## What is saved on your PC

| What | Where |
|---|---|
| The list of your agents, their settings, and your notes and ratings | `%LOCALAPPDATA%\SwarmDeck`, or `.swarmdeck` in your user folder if SwarmDeck came from the Microsoft Store |
| Pictures you put into messages, and pictures SwarmDeck takes of the games you start from it, for their cards | In the same folder as the list of your agents. You can switch off the pictures on cards |
| Older versions of your projects' files, for **Undo** | In the same folder, too. Passwords in `.env` files are left out |
| Your projects | Their own folders, normally `Documents\SwarmDeck Agents` |
| The conversations with your agents | Claude Code saves them in `.claude` in your user folder |

SwarmDeck also reads the conversations of other Claude Code windows on your PC, so it can show them to you. That stays on your PC too.

SwarmDeck doesn't see or save your passwords. You sign in to Claude and GitHub in their own programs.

## What goes to others

- **Anthropic.** Your agents run in Claude Code, a program from Anthropic that you install yourself. It sends your messages with the pictures in them, and what an agent reads in your project, to Anthropic with your own Claude account. Anthropic's [privacy policy](https://www.anthropic.com/legal/privacy) covers that, and you choose in your Claude account whether they may use it to improve their models.
- **Websites.** Agents can search the web and open pages. You decide in SwarmDeck whether they have to ask you first.
- **GitHub.** If you use the GitHub buttons, your projects go to your own GitHub account. The program you download from this page also asks GitHub once a day for the newest version. Nothing about you or your projects is sent with that, and you can switch it off. The app from the Microsoft Store doesn't do this.
- **Microsoft.** If you got SwarmDeck from the Microsoft Store, Microsoft may show its maker numbers without names, such as how often it was installed or crashed. Microsoft's [privacy statement](https://privacy.microsoft.com/privacystatement) covers that.

When you press **Report**, a public page opens in your browser. Only what you write there yourself is sent.

## Deleting it

Uninstall SwarmDeck, or delete `SwarmDeck.exe`. Your agents' list, your projects and your conversations stay, so nothing is lost by accident. To delete them too, delete the folders in the table above. Other Claude Code windows use the `.claude` folder as well, so delete it only if you don't need Claude Code any more.

## Children

SwarmDeck isn't made for children, and Claude accounts are only for adults.

## Questions and changes

Ask on the [questions page](https://github.com/foqsi/SwarmDeck-Download/issues). It is public, so don't write anything private there. If something here changes, this page and the date at the top change too.
