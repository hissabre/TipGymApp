# TIP

TIP is a personal training app that runs in your phone's browser and installs to your home screen. Version 1.1.

- **Today:** who you're becoming, today's one session with a big Start button, your daily promises, recovery, and a one-line week review
- **Goals:** HYROX (Open, Pro, Doubles), 5K to marathon, ultras (50K, 50 mi, 100K), Spartan races and 75 Hard. Four quick questions, an honest check of whether your date is realistic, then a phased week-by-week plan on the days you choose
- **75 Hard:** the daily checklist with strict restart rules, an optional 2-week ramp, and auto-ticks from your workouts and photos
- **Identity:** every kept day is a vote; stages from Deciding to It's who you are; "never miss twice" nudges
- **Visuals:** real start/end photos for about 200 exercises (free-exercise-db, public domain) and a shaded 3D figure you can turn for everything else, including yoga poses
- **Train:** build a workout by body part, gear and minutes; guided stretching; the full library
- **Progress:** XP levels, badges, strength levels, calendar, photos, recovery and strain from Apple Health

All data stays on your phone. Nothing is uploaded.

## Put it online (GitHub Pages)

1. On github.com, create a new public repository, for example `tip`.
2. Click **Add file → Upload files** and drag in everything from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder). Commit.
3. Go to **Settings → Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/tip/`.

## Install it on your phone

- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.
- **Android (Chrome):** open the link, tap **⋮ → Install app** (or Add to Home screen).

It opens full-screen with the TIP icon and keeps working offline after the first visit.

## Updating

Upload the new `index.html` over the old one. To make phones pick it up right away, bump the number in `tip-v6` in `sw.js` (for example to `tip-v7`) and upload that too.

## Your data

Workouts are saved in the phone's browser storage. Use **Settings → Export backup** now and then, and keep the file somewhere safe. Deleting the home-screen app or clearing Safari data erases it.

## Progress photos

Photos are stored on your phone only (in the app's private storage). They are never uploaded and are not part of the backup file. The live camera with the alignment guide works in the installed app; if your browser blocks the camera, TIP opens your phone's camera app instead.

## Apple Health

A web app can't read Apple Health directly, so TIP offers two ways in:

**1. Full import (recommended first).** On your iPhone open Health → tap your picture → Export All Health Data → Export → Save to Files. In TIP go to Settings → Apple Health → Import Health export and choose the `export.zip`. TIP reads the last 12 months of sleep, HRV, resting heart rate, steps, active calories, body weight, height and workouts, right on your phone. Nothing is uploaded.

**2. Daily sync with a Shortcut (optional).** Build a shortcut that opens
`https://YOUR-USERNAME.github.io/tip/#health=` followed by URL-encoded JSON like
`{"date":"2026-11-09","sleep":7.2,"hrv":58,"rhr":54,"steps":8400}`.
Settings → Apple Health → "Daily sync with a Shortcut" lists the steps. Sleep may be in hours, minutes or seconds. Add a Shortcuts Automation to run it every morning.

TIP uses this to show a daily recovery score (HRV vs your 30-day baseline, resting heart rate, sleep), a strain score, insights, and Health workouts on the calendar. Low recovery holds back weight increases automatically.

## Keeping the screen on

During a workout TIP keeps the screen awake (Settings → You → Keep screen on). The lock button in Follow along blocks accidental taps; press and hold to unlock.
