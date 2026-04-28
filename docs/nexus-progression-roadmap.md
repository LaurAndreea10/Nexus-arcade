# NEXUS ARCADE — Progression Fantasy Roadmap

## Core fantasy

**Enter the Nexus. Conquer three reflex worlds. Convert skill into energy. Climb the Nexus ranks.**

NEXUS ARCADE should feel less like a collection of mini-games and more like a connected arcade progression system. The player is not just selecting modes; they are entering a futuristic test chamber where each world trains a different skill and feeds the same Nexus rank.

## Player promise

In every short session, the player should understand:

1. What skill they are testing.
2. What resource they are earning.
3. How that resource improves their Nexus rank.
4. What score, medal, or unlock they can chase next.

## Connected mode identity

| World | Skill fantasy | Resource earned | Player feeling |
| --- | --- | --- | --- |
| Synth Memory | Pattern recognition and focus | Focus | “I decoded the signal.” |
| Gravity Hunt | Aim, timing, and accuracy | Precision | “I hit the impossible target.” |
| Particle Dash | Movement and reaction speed | Reflex | “I survived the flow.” |

All three resources contribute to the same global **Nexus Rank**.

## Rank system

Recommended rank ladder:

1. **Spark** — first entry into the Nexus.
2. **Circuit** — understands basic patterns.
3. **Pulse** — builds combos consistently.
4. **Core** — strong across all three worlds.
5. **Nexus** — mastery state.

Each rank should unlock at least one visible reward:

| Rank | Unlock idea |
| --- | --- |
| Spark | Base neon theme |
| Circuit | New particle burst effect |
| Pulse | Alternate portal glow |
| Core | New result-screen animation |
| Nexus | Master badge and menu aura |

## Home screen upgrade

The home screen should sell the game in five seconds.

Recommended layout:

- Big title: **NEXUS ARCADE**
- Subtitle: **Enter the Nexus. Train Focus, Precision, and Reflex.**
- Rank card: current Nexus Rank, XP bar, next unlock.
- Daily Challenge button as the strongest call to action.
- Three portal cards:
  - Synth Memory / Focus
  - Gravity Hunt / Precision
  - Particle Dash / Reflex
- Local leaderboard preview.
- Recent medal or achievement highlight.

## Run types

### Quick Run

A short 60-second session in one selected world. Best for mobile retention and instant replay.

### Daily Run

A deterministic daily challenge that chooses one world and a fixed modifier. The player gets one featured score per day.

Example daily modifiers:

- Double combo XP.
- Smaller targets.
- Faster Particle Dash gates.
- Memory cards start hidden faster.
- Bonus orbs are worth more.

### Endless Mode

The current escalating difficulty loop. Best for high-score players.

### Challenge Mode

Preset scenarios with medals. Good for future updates.

## Results screen requirements

Every run should end with a satisfying summary:

- Final score.
- Medal: Bronze, Silver, Gold, or Nexus.
- Earned resource: Focus, Precision, or Reflex.
- Nexus XP gained.
- Best combo.
- New local best indicator.
- Rank progress bar.
- Instant Retry button.
- Menu button.

## Local progression model

Use `localStorage` for the first release. No server is required.

Suggested saved data:

```js
{
  nexusXp: 0,
  focus: 0,
  precision: 0,
  reflex: 0,
  rank: 'Spark',
  bestCombo: 0,
  bestScores: {
    synthMemory: 0,
    gravityHunt: 0,
    particleDash: 0,
    dailyRun: 0
  },
  localLeaderboard: {
    synthMemory: [],
    gravityHunt: [],
    particleDash: [],
    dailyRun: []
  },
  medals: {
    synthMemory: null,
    gravityHunt: null,
    particleDash: null
  },
  unlockedThemes: ['base-neon'],
  tutorialsSeen: {
    synthMemory: false,
    gravityHunt: false,
    particleDash: false
  }
}
```

## Medal thresholds

Start with simple score thresholds, then tune after testing.

| Medal | Meaning |
| --- | --- |
| Bronze | Player completed the run. |
| Silver | Player performed above average. |
| Gold | Strong score and combo. |
| Nexus | Excellent score, high combo, and few mistakes. |

## One-screen tutorials

Each world should show one tutorial screen only the first time.

### Synth Memory

Match symbol pairs. Avoid corrupted cards. Build combo for more Focus.

### Gravity Hunt

Tap targets before they vanish. Avoid red traps. Bonus orbs multiply Precision.

### Particle Dash

Drag or steer the particle through gates. Collect orbs. Survive longer for more Reflex.

## Mobile polish checklist

High priority before Play Store:

- Instant retry.
- Large touch targets.
- Haptic feedback on success, fail, combo, and rank up.
- Short sound effects for hit, match, fail, medal, and rank up.
- Clear score text during gameplay.
- No tiny UI elements near screen edges.
- Pause/resume when the app loses focus.
- Safe-area padding for notches.
- 60-second mode available from the home screen.

## Implementation phases

### Phase 1 — Core product identity

- Add rank names: Spark, Circuit, Pulse, Core, Nexus.
- Add Focus, Precision, Reflex resources.
- Update home screen text and mode cards.
- Add Daily Challenge button.
- Add local best score per mode.

### Phase 2 — Replay loop

- Add 60-second Quick Run mode.
- Add results screen medal calculation.
- Add instant Retry.
- Add local top 5 leaderboard.
- Add first-time tutorial modal per mode.

### Phase 3 — Polish

- Add haptic feedback wrapper.
- Add richer sound cues.
- Add rank-up animation.
- Add unlockable visual themes.
- Add better mobile pause/resume handling.

### Phase 4 — Store readiness

- Add Play Store description using the core fantasy.
- Add screenshots that show portals, rank, results, and daily run.
- Add privacy note if using only local storage.
- Prepare future Google Play Games Services leaderboard integration.

## Play Store positioning

Suggested short description:

**Enter the Nexus and master three futuristic arcade worlds of memory, precision, and reflex.**

Suggested long opening:

**NEXUS ARCADE** is a futuristic skill arcade where every run powers your Nexus rank. Train Focus in Synth Memory, Precision in Gravity Hunt, and Reflex in Particle Dash. Chase medals, beat your local scores, complete daily challenges, and climb from Spark to Nexus mastery.

## Definition of 10/10

NEXUS ARCADE feels complete when a new player can say:

> “I enter the Nexus, play quick skill challenges, earn resources, improve my rank, unlock effects, and always have a reason to retry.”
