# Board meeting prep skill

A Claude skill a CEO runs a week or two before each board meeting. Claude asks a short series of questions, then drafts the board deck and the board emails from this kit, filled in with the answers.

The skill's instructions are in [board-meeting-prep/SKILL.md](board-meeting-prep/SKILL.md). A ready-to-upload copy is [board-meeting-prep.zip](board-meeting-prep.zip).

## What it does

1. **Setup.** You pick the deck format (Claude Slides, PowerPoint, or Google Slides), the deck mode (board-ready, with Byron's tips in the speaker notes, or guide mode, with a tip on every slide), where the emails go (Gmail drafts or text to copy), and the meeting date and length.
2. **Prefill.** If you've connected Google Drive, Gmail, or Google Calendar, Claude looks for your last board deck, financials, board emails, and the meeting itself, and asks you to confirm what it found.
3. **Interview.** Four short rounds of questions:
   - The story: highlights, lowlights, what the meeting should focus on, and any bad news the board hasn't heard
   - The numbers: revenue, margin, burn, cash and runway, the sales forecast, key prospects, and hiring
   - The deep dive and your asks: theme, recommendation, presenters, questions for the board, introductions, product, and financing
   - Logistics and approvals: votes, agenda times, location, board members, and your contact details
4. **Drafts.** The 13-slide deck in the format you chose, plus the emails from [emails/](../emails/README.md): the pre-read packet, the deck send, the between-meetings update, and, only if you named bad news, the bad-news email first.
5. **Handover.** Links to the deck and drafts, a list of every placeholder still to fill, and a check-before-sending list. Optionally, reminders for the send deadlines.

Claude never invents a number, name, date, or quote. Anything you don't give stays a bracketed placeholder like `[$__M]`. Emails are saved as drafts only, never sent.

## Install

**Claude (web, desktop, or mobile app):** Download [board-meeting-prep.zip](board-meeting-prep.zip). In Claude, go to Customize > Skills and upload it. On Team and Enterprise plans, an owner may need to turn on skills, or can upload it once for the whole organization.

**Claude Code:** Copy the `board-meeting-prep` folder into `~/.claude/skills/` (just for you) or into `.claude/skills/` in a project.

## Use it

Start a chat a week or two before the meeting and say something like:

> Help me prep for my board meeting on [date].

or name it directly: `/board-meeting-prep`.

For the Google Slides option, turn on the Google Slides connector. For Gmail drafts and calendar reminders, turn on the Gmail and Google Calendar connectors.

At the next meeting, run it again and give Claude the last deck. It carries over what hasn't changed, rotates the deep dive theme, and only asks what's new.

## Credit

Framework: Byron Deeter (@bdeeter), Bessemer Venture Partners. [Thread](https://x.com/bdeeter/status/2130751912144257199).
