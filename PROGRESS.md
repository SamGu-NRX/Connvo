# Progress snapshot: Connvo (20261207)

The local checkout `~/Programming Projects/kgu-continuation/Connvo` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

Overview: Connvo exists for the moment when a “quick chat” turns into a partnership. We combine an adaptive personality quiz, intentional AI matchmaking, and live collaboration tools so every conversation feels effortless and human.



## State

- Checkout branch: `kgu-continuation` at `cc33929259`
- Snapshot branch: `archive/progress-20261207-Connvo` (HEAD plus the uncommitted work listed below)
- Last commits:
- cc33929 2026-10-07 fix: wait for a replacement picture still loading on the first screen
- c59a20a 2026-10-07 fix: one readiness check at a time; wait for text where paints are not reported
- 51a022b 2026-10-07 fix: show only text in place on arrival; wait for the first screen; shorter comment
- 5b5fa09 2026-10-06 fix: resume kgu.one's dots from the frame the browser held
- 96d397e 2026-10-06 fix: carry kgu.one's dot field and the click's time
- aa8ed92 2026-10-06 fix: no dots on a page that starts hidden, or after a stall
- d5875b7 2026-10-06 fix: update kgu.one's arrival script
- 8769138 2026-10-06 feat: carry kgu.one's departure dots into the first paint

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/Connvo` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/Connvo.git "$HOME/Programming Projects/kgu-continuation/Connvo"
git -C "$HOME/Programming Projects/kgu-continuation/Connvo" checkout archive/progress-20261207-Connvo
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/Connvo/." "$HOME/Programming Projects/kgu-continuation/Connvo/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
