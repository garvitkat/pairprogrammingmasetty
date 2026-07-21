# 🚀 guet — The Best Pair Programming Tool You'll Ever Use

> **Stop losing credit for your work. Start giving credit where it's due.**
> `guet` is the fastest, friendliest way to make sure *every* developer in a pairing or mobbing session gets attributed on every single commit. No plugins. No ceremony. No forgotten `Co-authored-by` lines. Just clean, honest git history — automatically. ⚡

*(ASU SER 516 · Project 1 — a supercharged fork of the open-source [`guet`](https://github.com/chiptopher/guet), v3.0.1)*

---

## 😤 The Problem

You paired all afternoon. You solved the gnarly bug *together*. Then git commits it under **one** name — and your partner's contribution vanishes into the void. Multiply that across a whole sprint and the history is a lie.

## 🎉 The Solution

`guet` sits quietly in your git hooks and rewrites commit authorship so **everyone at the keyboard gets the credit they earned** — every commit, every time, with zero manual effort.

```bash
guet add "Jane Doe" jane@example.com jd     # register a committer
guet set jd js                              # start pairing (Jane + John)
git commit -m "we built this together"      # both are attributed. done. ✅
```

That's it. Set your pair once, and guet handles the rest for the entire session.

---

## ✨ Why guet Is Awesome

- 🧑‍🤝‍🧑 **Fair attribution, automatically** — pairs *and* mobs, no one left out.
- ⚡ **Set it and forget it** — one `guet set`, then just `git commit` like normal.
- 🪝 **Native git hooks** — works *with* git, not against it. No wrappers around your workflow.
- 🧰 **A clean command set** — `init`, `add`, `remove`, `set`, `get`, `yeet`. Learn it in a minute.
- 🧪 **Battle-tested** — a full unit + end-to-end (Dockerized) test suite backs the whole thing.
- 🐍 **Pure Python, zero fuss** — installs as a single `guet` CLI command.

### 🔌 Plus the integrations we added

This fork goes further than upstream:

- **Slack** 💬 — get a notification in your channel whenever committers are added or removed (see the Task #72 setup note below).
- **GitHub** 🐙 — tie your sessions into your GitHub workflow.
- **Taiga** 📋 — connect pairing activity to your Taiga board.
- **Developer Karma** 🌟 — a contribution-tracking twist to celebrate who's showing up.

---

## ⚡ Quick Start

```bash
# install
python setup.py install

# in your repo
guet init            # wire up the git hooks
guet add "Ada Lovelace" ada@example.com al
guet set al          # you're live — commit away
```

---

## 🛠️ The Commands

| Command | What it does |
|---|---|
| `guet init` | Install guet's git hooks in the current repo |
| `guet add` | Register a new committer (name, email, initials) |
| `guet remove` | Remove a committer |
| `guet set` | Choose who's pairing right now |
| `guet get` | See current committers / session |
| `guet yeet` | Uninstall guet from the repo 👋 |

---

## 📣 Slack Integration (Task #72 · User Story #29)

If you want to test the add/remove-committer Slack notifications: you'll need a Slack App installed in a channel. This task pushes add/remove notifications to that channel. We've left placeholders in the code — **update `webhook.json` with your webhook URL** and make sure the App is installed in the channel.

We already have a working setup for this. Reach out to us if you'd like to be added — we'll invite you to the Slack workspace.

---

## ❤️ Built With Care

Made for humans who pair, mob, and want their git history to tell the truth. Give it a spin — we think you'll love it.
