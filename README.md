# Golf Plan

Personal Android app for a 26-week gym plan: golf strength plus 20 kg of weight loss.
Three sessions a week, incline walking in every session, built around a full commercial gym.

- 26 week tabs, three sessions each (A lower, B upper, C full body and rotation)
- Every exercise has sets, reps, a how-to, and a photo pair of the start and finish positions that alternates to show the movement
- Tick off each line; progress is saved on the phone and survives app updates
- Weight log with a chart and a 20 kg progress bar
- Start date is settable, so the calendar shifts if you join the gym later
- Back up and restore everything as text

## Install / update
1. Open the latest release under **Releases** on your phone.
2. Download `GolfPlan-N.apk` and open it. Allow installing from your browser if Android asks.
3. Newer builds install over the old one and keep your progress (same signing key every build).

## Phases
| Weeks | Phase | Main lifts |
|---|---|---|
| 1–4 | Foundation | 2–3 × 12–15, RPE 6 |
| 5–11 | Build | 3 × 12 then 3 × 10, RPE 7–8 |
| 12 | Deload | 2 sets, RPE 6 |
| 13–19 | Strength | 4 × 8 then 4 × 6, RPE 8 |
| 20 | Deload | 2 sets, RPE 6 |
| 21–26 | Power and speed | Power 3–4 × 5 fast, strength 3 × 5 |

Check-in weeks (weight, waist, movement, 8-rep strength markers): 1, 12, 20, 26.

## Editing the plan
Everything lives in `app/src/main/assets/index.html`: the `EX` exercise library, `sessionPlan()` for the session layouts, `rx()` for sets and reps, and `cardio()` for the walking. Push to `main` and GitHub builds a new APK.

Note: `keystore.b64` is the app's signing key, committed on purpose so every build can update the installed app. Keep this repository private.

## Exercise photos
Photos come from [Free Exercise DB](https://github.com/yuhonas/free-exercise-db), released into the public domain under the Unlicense. They are trimmed, resized to 440 px and converted to WebP in `app/src/main/assets/img/` (about 1.2 MB in total). All 51 exercises have photos. Three mobility drills were swapped for equivalents that exist in the dataset — 90-90 hip switches became hip circles on all fours, the open book became a seated spinal rotation, and ankle rocks became a wall calf stretch — and the cable lift reuses the wood chop frames in reverse, since it is the same movement running the other way. The generated stick figures remain in the code only as a fallback if an image fails to load.
