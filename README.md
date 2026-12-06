# Golf Plan

Personal Android app for a 26-week band training plan: golf strength plus 20 kg of weight loss.
Three 30-minute sessions a week, at home, with resistance bands and a door anchor.

- 26 week tabs, three sessions each (A legs and glutes, B upper body, C full body and rotation)
- Every exercise has sets, reps, a how-to, and a photo pair of the start and finish positions that alternates to show the movement
- Tick off each line; progress is saved on the phone and survives app updates
- Weight log with a chart and a 20 kg progress bar
- Start date is settable, so the calendar shifts if you start later
- Back up and restore everything as text

## Kit
Tube bands with handles, thin loop bands, a door anchor, and the floor. Nothing else.

## Session shape (about 30 minutes)
Warm-up, one round of four moves, then three pairs of exercises done back to back with a rest after each pair, then a finisher.

| Weeks | Phase | Main block | Effort | Rest |
|---|---|---|---|---|
| 1–4 | Foundation | 2 × 12–15 | RPE 6 | 60 s |
| 5–11 | Build | 3 × 12–15 | RPE 7 | 60 s |
| 12 | Easy week | 2 × 12 | RPE 6 | 60 s |
| 13–19 | Strength | 3 × 10–12, heaviest band, 3 s lowering | RPE 8 | 75 s |
| 20 | Easy week | 2 × 10 | RPE 6 | 75 s |
| 21–26 | Power and speed | 3 × 8–10, slow down and fast up | Speed | 60 s |

Check-in weeks (weight, waist, movement, endurance markers): 1, 12, 20, 26.

## Install / update
1. Open the latest release under **Releases** on your phone.
2. Download `GolfPlan-N.apk` and open it. Allow installing from your browser if Android asks.
3. Newer builds install over the old one and keep your progress (same signing key every build).

## Editing the plan
Everything lives in `app/src/main/assets/index.html`: the `EX` exercise library, `sessionPlan()` for the three sessions, `rx()` for sets and reps, and `WARMUP` for the warm-up. Push to `main` and GitHub builds a new APK.

## Exercise photos
Photos come from [Free Exercise DB](https://github.com/yuhonas/free-exercise-db), released into the public domain under the Unlicense. They are trimmed, resized to 440 px and converted to WebP in `app/src/main/assets/img/` (about 0.7 MB in total). Some show a cable machine; a band on the door anchor is the same movement at the same height.

Note: `keystore.b64` is the app's signing key, committed on purpose so every build can update the installed app. Keep this repository private.
