I'm reading the hero's move config and the timing code to understand what each parameter means, then I'll go through it from a game-feel angle.

I'm now looking up the actual length of each clip in Unity, so I can turn these parameters into real playback time.

Unity isn't responding right now (it may still be stuck on the save dialog from before), so I'll read the clip lengths from the generated action pack files instead.

I've worked out the real-time windows. Now I'm checking dodge invulnerability and travel distance, then I'll write up the conclusions.

I've read through 六响's moves (your johnsneakers config) and converted every parameter into real seconds after speed changes and skipped stretches. Short answer: **yes, there are problems.** The biggest are that hits land before the swing is visible, the long combo pays less than mashing two hits, and you can't turn around mid-combo. Everything below is calculated from the config and code; I haven't played it, because Unity isn't responding right now (probably still the unanswered dialog from before).

**Ground combo in real time:**

| Move | Total | Damage at | Next hit from | Movable from | Distance |
|---|---|---|---|---|---|
| 攻击1 | 0.36s | 0.067s | 0.25s | 0.33s | 0 m |
| 攻击2 | 0.34s | **0.011s** | 0.24s | no move link | 0.4 m |
| 攻击3 | 0.97s | 0.107s / 0.308s | 0.54s | 0.51s | **0 m** |
| 攻击4 (heavy) | 0.97s | **0.072s** | — | 0.61s | 2.1 m |

### Problems, most serious first

1. **Damage lands before the swing is visible.**
   - 攻击2 hits at 11ms, but switching from one combo hit to the next blends for 40ms. The enemy is hit while the previous swing's pose is still showing.
   - 攻击1 hits at 67ms, inside the 80ms blend out of standing. 空中攻击1 hits at 29ms.
   - The worst is 攻击4, the heavy finisher. The first 0.47s of its clip (the wind-up) is skipped entirely, so the heavy blow comes out in 72ms. Its weight comes only from the 0.8s of recovery afterwards. The blow should be built up beforehand, not dragged out afterwards.
   - Suggestion: give light hits at least 0.08–0.1s before damage and the heavy hit 0.15–0.2s, and take the time back from 攻击4's tail.

2. **The full combo pays less than mashing two hits.** Damage is fixed in code at 12 per light hit and 25 per heavy:
   - 攻击1→2, then start over: about 34 damage per second.
   - The full combo of four: about 28 damage per second, while locked in for 2.6s.
   - 攻击3 stands completely still for 1 second.

   Players will learn to stop after two hits, so the finisher has no reason to exist. Within the config, the only lever is shortening 攻击3/4. Making damage configurable is a code change, so I'd want to discuss it with you first.

3. **You can't turn around during attacks.** 攻击转身 is set to 2 (never) and 横版自动朝向 is off. In the tower, zombies come from both sides, and you're locked facing one way for the whole 2.6s combo. Suggestion: set it to 1 (each hit can turn in its first 0.15s), or turn on auto-facing.

4. **Several places eat presses.** A press waits only 0.2s, and it only waits for a link the current move actually has:
   - 格挡 only links to 闪避. After letting go of guard, lowering it takes 0.37s, and an attack pressed in that time is lost.
   - 攻击4 has no attack link, so an attack pressed in its first ~0.77s is lost.
   - 空中闪避 has no links at all, so it can't go straight into an air attack or 下劈.
   - Suggestion: add 格挡→攻击1, a 攻击4→攻击1 link late in the move, and 空中闪避→空中攻击1/下劈.

5. **下劈's landing recovery changes with fall height.** There's no landing clip and no links out of it. After landing you wait for whatever is left of the loop clip, anywhere from 0 to 0.71s, so it feels random. Its speed curve also contains values of 300–480 m/s, which look like leftovers from automatic sampling and are worth cleaning up.

6. **Dodging is too safe.**
   - You're invincible for the first 0.27s of a 0.53s dodge, but you can attack out of it from 0.23s, while still invincible.
   - 攻击1 can dodge-cancel from 0.19s.
   - Together, 闪避→攻击1→闪避 repeats every 0.41s with more than half the time invincible, at roughly the same damage rate as the full combo.
   - Suggestion: open the dodge's attack link only after the invincibility ends (from about 0.27s).

7. **Hit pause doesn't match the hits.**
   - 攻击1 pauses 0.03s, half the default light pause of 0.06s, so the first hit has almost no impact.
   - 空中攻击3 is a knockdown finisher, yet it pauses only 0.05s and its damage window is only 27ms.
   - 攻击4 and 下劈 pause 0.14s, which is right.
   - Suggestion: raise the air finisher to 0.1s or more.

8. **Air movement feels stiff, which matters for the tower's zigzag climb.**
   - Air steering speed is 3.81 m/s, only 63% of the 6.04 m/s run speed, so standing jumps adjust sideways slowly.
   - Rising and falling use the same gravity, which feels floaty.
   - Double jump is available 11ms after takeoff, so the two jumps don't really have a rhythm.

**What's already good:** running stops in about 0.08s, which is crisp. Hit reactions can be broken by dodge or guard at 0.25s, which is reasonable. Presses made during 攻击3 are held for 攻击4, so mashing works there.

Want me to change these in your config? I'd start with items 1, 3 and 4, which hurt the feel most and are all config-only. Item 2 means making damage configurable in code, so I'd ask you first.
