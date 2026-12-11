---
name: "board-meeting-prep"
description: "Use a week or two before a board meeting: interview the CEO, then draft the board deck (Claude Slides, PowerPoint or Google Slides) and the four board emails from the CEO Board Meeting Kit."
---

# Board meeting prep

Turns a short interview with the CEO into a ready-to-review board deck and the board emails, using the CEO Board Meeting Kit (github.com/dcancel/CEO-Board-Meeting-Kit), which follows Byron Deeter's board meeting framework (@bdeeter, Bessemer Venture Partners).

The CEO answers questions; Claude drafts everything. Claude never invents a number, name, date or quote. Anything the CEO doesn't give stays a bracketed placeholder like `[$__M]` and is listed at the end.

## Step 0: Set up (one question round)

Use AskUserQuestion (up to 4 questions per call). Ask:

1. **Deck format:** Claude Slides (shareable link, default) · PowerPoint file · Google Slides (needs the Google Slides connector) · Google Slides copy of an existing deck they name.
2. **Deck mode:** Board-ready (Byron's tips moved to speaker notes, default) · Guide mode (tip strip on every slide, for the CEO's own prep).
3. **Emails:** Gmail drafts (if Gmail is connected) · Text to copy in the reply · A doc.
4. **Meeting date and length**, and whether it's in person or video.

Then look, silently, for material to prefill answers: the last board deck or financials in Google Drive or the files they attached, recent board emails in Gmail, and the meeting on their calendar. Show what you found and ask them to confirm it; never treat it as final without a yes.

## Step 1: Interview

Ask in short rounds of AskUserQuestion, at most 4 questions each, open text where needed. Skip anything already prefilled and confirmed. Accept "skip" and keep going.

**Round 1: The story**
- Top 3 highlights since the last meeting (with the number behind each)
- Top 3 lowlights, stated plainly
- One or two big things this meeting should focus on
- Any bad news the board hasn't heard yet? (If yes, offer to draft email 3b to go out now, before anything else.)

**Round 2: The numbers** (prior period vs plan)
- ARR or revenue, gross margin, net burn, cash and runway (months)
- Sales: forecast for this quarter, next quarter, full year (commit and best case), and 1 to 3 prospects with the help they want
- Headcount today, plan, open roles that matter

**Round 3: The deep dive and asks**
- Deep dive theme (Product, GTM, Financing, Market and competition, Hiring), the question it answers, the recommendation, and the presenters (name, title)
- Questions for the board, where they want outside perspective, introductions they want
- Product: shipped since last meeting, now, next
- Financing plans, if relevant this meeting

**Round 4: Logistics and approvals**
- Approvals up for a vote (minutes, option grants, 409A, other), with the appendix page if known
- Agenda times, location or video link, any lunch or break
- Board members' names and emails (for the email drafts), and the CEO's name and phone

## Step 2: Draft the deck

Follow the kit's 13-slide order: 1 Cover · 2 Highlights and lowlights · 3 Agenda · 4 Pre-reads · 5 The opening · 6 The deep dive · 7 Functional updates · 8 Strategic discussion · 9 Approvals · 10 Executive sessions · 11 No surprises · 12 Appendix · 13 Credits.

- Drop slides with no content this time only if the CEO agrees (for example no financing update).
- Style: ink `#141A26`, paper `#F6F4EF`, card `#FFFDF8`, accent `#C2451E`, light accent `#F08A5D`, body `#4E5566`; dark cover, credits, executive sessions and appendix; uppercase accent eyebrows, bold left-aligned titles, rounded cards, a dark focus card for the key ask, tables with row lines only. Arial in PowerPoint and Google Slides.
- Board-ready mode: put Byron's guidance and sources in speaker notes, keep the credit line in the footer and the credits slide. Guide mode: keep the "Byron's tip" strip on every slide.
- Build by format:
  - **Claude Slides:** list artifact types, create from the Slides type, follow its instructions.
  - **PowerPoint:** load the pptx skill; build a structured deck with pptxgenjs; validate and render every slide before sending the file.
  - **Google Slides:** with the Google Slides connector, copy the kit's Google Slides template (or the deck they named) with Drive `copy_file`, then fill text with `replaceAllText` on the bracketed placeholders, one batch per slide. If the connector is missing, ask whether to turn it on or make a PowerPoint file instead.

## Step 3: Draft the emails

Fill these from the answers. Keep the tone short and direct, in the CEO's voice. If a my-writing-style skill exists, use it.

1. **Pre-read and approvals packet** (send a few days before): financials, option grants, prior minutes, other approvals; questions due by a date; deck coming 36+ hours before.
2. **Board deck send** (at least 36 hours before): deck link, highlights, lowlights, focus, agenda, where the board can help, logistics. Keep sensitive news out of it; that goes in the board-only opening, out loud.
3a. **Between-meetings update** (draft one for after the meeting, with next date and proposed next deep dive).
3b. **Bad news, sent fast** (only if they named bad news; draft it first and recommend sending now).

For Gmail, create drafts only; never send. Tell the CEO which drafts exist and that sending is theirs.

## Step 4: Schedule (optional, ask first)

Offer calendar reminders or scheduled check-ins: send the pre-read packet (a few days before), send the deck (36 hours before), and a post-meeting reminder to send the update.

## Step 5: Hand over

- Links to the deck and drafts, one line each.
- A **Still to fill** list: every bracketed placeholder left, by slide or email.
- A **Check before sending** list: numbers to confirm, sensitive items kept out of email, approvals that need counsel.
- Credit: framework by Byron Deeter (@bdeeter), Bessemer Venture Partners; templates from the CEO Board Meeting Kit.

## Next meeting

If the CEO comes back for the next meeting, start from the last deck: carry over names, metrics layout and open items, rotate the deep dive theme, and only ask what changed.