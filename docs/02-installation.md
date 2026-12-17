# Installation

Three steps: get a Claude subscription, install Claude Code, and add Office Hours. Takes about 10 minutes.

Never used a terminal before? Read [What Is a Terminal? →](./00-what-is-a-terminal.md) first. It takes 2 minutes and will make everything below make sense.

---

## Step 1: Open Your Terminal

**Mac:** Press `Cmd + Space` to open Spotlight. Type `Terminal`. Press Enter.

**Windows:** Press the Windows key. Type `PowerShell`. Press Enter. (Or install [Windows Terminal](https://aka.ms/terminal) from the Microsoft Store for a nicer experience.)

You'll see a window with a blinking cursor. This is where everything happens.

---

## Step 2: Get a Claude Subscription

Claude Code requires a paid Claude subscription. The free tier does not work.

- **Claude Pro ($20/month):** Works great. [Sign up here →](https://claude.ai)
- **Claude Max ($100/month):** More usage, faster. Worth it if you use it heavily.

If you already have a Claude Pro or Max subscription, you're set.

---

## Step 3: Install Claude Code

Mac:
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows (PowerShell):
```powershell
irm https://claude.ai/install.ps1 | iex
```

This takes about 30 seconds.

---

## Step 4: Verify the Installation

Close and reopen your terminal (important — this refreshes your path). Then:

```bash
claude --version
```

You should see a version number. If you do, Claude Code is installed.

Now start it once to log in:

```bash
claude
```

It will ask how you want to authenticate. Choose **"Claude account with subscription"** and follow the prompts to log in through your browser.

Once logged in, you can type `/doctor` to run a system check. You should see all green. Press `Ctrl+C` to exit when done.

---

## Step 5: Add Office Hours

Start Claude Code:

```bash
claude
```

Then type these two lines inside Claude Code, pressing Enter after each:

```
/plugin marketplace add femibrin/office-hours
/plugin install office-hours@femibrin
```

The first line tells Claude Code where Office Hours lives. The second installs it. You only do this once.

**See an error about git?** On a Mac, open a new terminal window and run `xcode-select --install`, follow the prompts, then try again.

---

## Verify Everything Works

Inside Claude Code, type:

```
/office-hours:start
```

If you see the "Welcome to Office Hours" message with the tool list, you're ready to go. If the command isn't found, close Claude Code, run `claude` again, and retry.

---

## Troubleshooting

**"command not found: claude"**
Close and reopen your terminal. If it still doesn't work, try opening a new terminal tab (`Cmd+T` on Mac).

**Authentication issues with Claude**
Make sure your Claude subscription is active at [claude.ai](https://claude.ai). Then run `claude` and re-authenticate.

**"I'm stuck"**
Close the terminal, open a new one, and start from Step 5. If Claude Code and Office Hours are installed, you just need to run `claude` and type `/office-hours:start`.

---

## Optional: Voice Input with Wispr Flow

If you'd rather talk than type, install [Wispr Flow](https://www.wispr.flow/) before starting. It lets you dictate anywhere on your Mac — including inside the terminal. You'll see multiple-choice prompts in every tool, so you can just say "option 2" instead of typing it.

This is completely optional. Everything works perfectly by typing.

---

**Next:** [Your First Session →](./03-first-session.md)
