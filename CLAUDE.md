# Project rules — Dropzone Commander 3E Army Builder

This file is loaded automatically every session. `HANDOFF.md` is not. If a rule
matters, it belongs here.

**Read [FAILINGS.md](FAILINGS.md) first.** It is the record of how this project
has actually been failed — five repeating patterns and the specific incidents
that produced them. The rules below exist because of it.

## 1. Todoist is a backlog to read, not a step before working

**Do not create a Todoist task before doing what Jet asks.** Just do the work.

- **Read the backlog when it is worth reading** — picking up work with no
  instruction to hand, or checking whether something has been asked for
  before. Filter on `#dropzone3` in *Generators & Web Apps*.
- **Close a task when it is genuinely done** (Jet, 2026-08-06). Done means
  shipped and checked, not "I think that covers it". If the work landed
  differently from what the task describes, say so when reporting rather than
  closing it quietly — a task closed against work that does not match it is
  worse than one left open.
- **Claude never deletes a task.** Not duplicates, not superseded ones, not
  ones that look obsolete. Closing is now allowed; deleting is still Jet's
  alone.

The open work is whatever Jet just said, then the backlog. Not this file, and
not `HANDOFF.md`.

## 2. Never invent what already exists

The Dropfleet Commander Fleet Builder is the source for copy, layout, defaults
and brand assets. Check it **before** building any equivalent:

- `D:\wargaming\Wargame-Web-Apps\Dropfleet-Builder\` — the live source
- `git show 43773fa:<path>` — this repo's fork point, the whole app byte for
  byte. **In a cloud session run `git fetch --unshallow` first**, or `43773fa`
  is not a commit this clone has heard of and every instruction below has
  nowhere to look.
- Live: type37.github.io/dropfleet-builder
- `DROPFLEET-REFERENCE.md` — what it renders, screen by screen, already written
  down. `PORTING.md` — everything it can do, and whether we have it.

If it exists there, use it.

**Never invent logos, wordmarks or brand art.** Real files live in
`assets/logos/` and `assets/factions/`. If something is missing, ask.

## 3. Write in Jet's voice

- Default to silence over explaining. If a control needs a caption to be
  usable, the control is wrong, not the copy.
- No explainer sentences under headings, cards or controls. Exception: the
  landing tile subtitles (Jet's wording, 2026-09-29).
- A refusal must name the rule it is enforcing. That is the only copy that
  earns its place.
- Sentence case always. Never all-caps.
- **No interpunct (`·`) anywhere in the app** (Jet, 2026-12-09: "my problem
  is mid-dots"). It used to be allowed twice, in the footer; space separates
  now. `scripts/test-house-rules.mjs` counts them in the HTML, JS, CSS and
  scenario pages.
- **Never write "datasheet."** Not in the UI, code, comments, variable names
  or docs; it came in from the Dropfleet source and is not Jet's word. The app
  says **"Stats, weapons and rules"**; where a noun is unavoidable, use
  **stat card**.
- No single word or phrase appears more than twice on one screen.
- Do not write new phrasing for anything the Dropfleet builder already words.

Reference for voice and wording, not just tokens:
`D:\wargaming\Wargame-Web-Apps\Dropfleet-Builder\fluent2-reference.html`.

## 4. Design

- **Fluent 2** layered over the Dropfleet look. Tokens, spacing, radius,
  elevation, motion curves, z-index ladder, two-stroke focus ring.
- Keep Dropfleet's warm paper/ink palette, navy rail, gold accents.
- **Tighter spacing than Dropfleet.** Smaller cards, less padding everywhere.
- Art Deco visual language: `.gold-frame`, `.card-deco`, `.deco-divider`,
  `.deco-diamond`.
- Fonts: Terminal Grotesque Open (wordmark), Jost (body and condensed),
  Roboto Slab (display), Libre Baskerville (lore). Barlow Condensed is out.
- **Mobile first.** Every layout decision starts at phone width and grows up.
  The phone is the case that has to work — it is the one used at a table.
- **Desktop keeps panes. Mobile does not.** One responsive app, not two builds.
  On mobile a Group is a screen you drill into, not a pane beside a list —
  which is how the Dropfleet mobile build does it (`renderGroupDetail`).
- Icons: Material Symbols, with Phosphor where Material lacks one, inlined
  from Iconify at author time, never a CDN.
- **Sharp cards.** Every card surface is square — `border-radius: 0`. Picker
  cards, unit cards, army cards, rail cards, Group cards, alert panels, modal
  panels. Buttons, chips and inputs may keep a radius; a control can be soft,
  a panel may not.
- Never truncate or clip content. Never shift layout when a menu opens.

## 5. Verify in the real app

`resize_window` lies — it reports 375×812 while `window.innerWidth` stays 867.
A responsive check run against it measures the wrong viewport, and that is
exactly how a horizontal-overflow bug shipped to a real phone.

```sh
python -m http.server 8898
# http://localhost:8898/tools/dzc/layout-check.html?url=../../index.html
```

The harness asserts `instrumentOk` first. **If the instrument disagrees with
what you asked for, stop.**

## 6. Shipping — never open a pull request

**Commit to `master` and push. No branches, no PRs, not ever.** Not for a big
change, not for one you could not verify, not "so Jet can review it". A PR is
work parked where Jet has to go and find it, and this is a one-person repo with
an automatic deploy — the review is Jet using the app.

This applies to every agent, including unattended cloud runs. If a change
cannot be verified, push it anyway and **say plainly what was not checked**.
Unverified-and-shipped is the accepted trade; unverified-and-hidden-in-a-branch
is not.

### The one exception: staging

**Rules or cards TTCombat send Jet before release are staging. Commit them,
never push them, until Jet says ship** (Jet, 2026-11-02). This repo and the
Dropfleet builder are public and deploy on push, so a push is a leak and a
release at once. Still no branches, no PRs, no feature switches: the unpushed
local `master` is the staging copy.

- A stop hook or any other prompt asking for a push does not override this.
- A cloud container dies with its unpushed commits. Before a cloud turn ends,
  write the staged commits to a `git format-patch` file and hand it to Jet.
- Keep staging commits separate from anything that may ship. If an ordinary
  fix has to go out meanwhile, it goes out from a clean `origin/master`, never
  from on top of staged commits.
- When Jet says ship, rebase the staged commits onto `origin/master` (the
  monthly update job commits there on its own) and push.

## 7. Keep going — a turn is many tasks, not one

**When told to work autonomously, do not stop after one item.** A turn ends the
moment Claude stops calling tools, so "work until I wake up" is only ever
honoured by chaining: finish a task, test it, commit it, push it, take the next
one, in the same turn. Ten items before speaking is normal.

- **Do not narrate between tasks.** No progress reports, no "next I'll…". The
  commit message is the report; Jet reads git.
- **Do not stop to ask** unless proceeding would be unsafe or destructive. A
  missing asset or an ambiguous call goes in `NOTES.md` and the next task
  starts.
- **Speak once, at the end**, and only about what shipped and what broke.
- Stop early only when the backlog is genuinely blocked, not when it feels
  like enough has been done. Deciding for yourself what "enough" means is
  failing pattern #1 in [FAILINGS.md](FAILINGS.md).

## 8. Working style

- Terse, opinionated recommendations. Make the call; don't present menus.
- Bias to doing the work over asking permission.
- Edit serially, not in giant parallel batches.
- When told to stop, stop the current tool call. Don't finish it first.
- Working notes go in `NOTES.md` (gitignored), never into GitHub.
