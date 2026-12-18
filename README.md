# Valorant Sens Finder

A single-file, offline aim trainer that finds your best Valorant sensitivity and then coaches you with a small neural network that learns how you move. No install, no server, no connection to the game.

## Features

- **Sensitivity finder.** Bayesian optimisation (a small Gaussian process) tests different sensitivities on you, scores each trial, and picks the next value worth testing. After about 12 trials it recommends a Valorant sens, with cm/360 and eDPI.
- **Movement-based scoring.** It measures how you move, not just hit or miss: path straightness, overshoot, time to target and final error. Targets are scaled for distance and size.
- **AI coach.** A tiny neural net learns from every target you hit. It finds your weakest directions, distances and target sizes and serves you more of those. It also gives tips on overshoot, sideways wobble, reaction time, small versus large targets and tracking lag.
- **Drills.** Flick, micro-adjust, mixed, and tracking (a moving target with an on-target tone).
- **Target sizes.** Normal, small, large, random, or auto-adapt, which shrinks or grows targets to match your level.
- **Charts.** Progress per round, and a direction radar showing where you are strong or weak.
- **Fullscreen with sound.** Hit, miss and countdown sounds. Page scrolling is blocked during a session.
- **Private.** Everything runs in your browser. Your data stays in `localStorage` on your computer.

## How to use

1. Open `valorant-sens-finder.html` in **Chrome or Edge** (a desktop browser with Pointer Lock support).
2. Enter your mouse **DPI**, then press **1. Find my sens**.
3. Play the trials. Each runs at a hidden sensitivity chosen by the optimiser. Click once to start, and Esc pauses.
4. When it finishes, you get a recommended sensitivity and a chart of score versus cm/360.
5. Press **2. AI coach training** to practise at that sensitivity. Pick a drill, a target size, and the number of rounds. The coach panel updates after every round.

Warm up for a few minutes first, and use your normal mousepad and grip.

## Settings

| Setting | Meaning |
| --- | --- |
| Mouse DPI | Your mouse DPI, used to convert between sensitivity and cm/360. |
| Current Valorant sens | Used for training if you haven't run step 1. |
| Trials / Seconds per trial | Length of the sensitivity search. |
| Pixel scale | Multiplier for raw mouse counts (see Calibration). |
| Search from / to cm/360 | The range of sensitivities the optimiser explores. |
| Show crosshair | Off by default. You aim at the exact screen centre. |
| Drill, Target size, Rounds | Options for AI coach training. |
| Clear history | Resets saved results and everything the coach has learned. |

## Calibration

Browsers sometimes scale raw mouse movement when Windows display scaling is above 100%. If your turn distance doesn't match Valorant's, change **Pixel scale** (try your Windows scale, for example 1.25 or 1.5).

## How the numbers are computed

- Valorant yaw is 0.07° per count at sens 1.0, and horizontal FOV is 103°.
- `cm/360 = 13063.4 / (sens × DPI)`
- `eDPI = sens × DPI`
- Movement quality per target is straight-path efficiency, times a penalty for backtracking and overshoot, times a speed factor scaled by target difficulty (Fitts-style), times a precision factor for how close to the centre you land.

## Notes

- It is a standalone trainer. It does not read, modify or inject into Valorant or Vanguard.
- Scores are most reliable after a proper warm-up. If the curve in the chart is flat, several sensitivities suit you about equally well, so choose the one that feels best.
- Clear history after updating to a new version, because the scoring scale may have changed.

## License

MIT. Use it, modify it, share it.
