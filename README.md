I've confirmed Unity is responsive again and the scene finished regenerating. Now I'm reading the code paths each change touches: turning during attacks, gravity, and how the rules page is drawn.

Unity 现在没在运行播放模式，加载的是 johnsneakers 配置。接下来我会加上那个需要写代码的新设置"下落重力"，再在 Unity 里修改配置，并先保存当前版本，方便你按 M 对比。

Saved the pre-change config as the version "调手感前". Now the code part.

Code is compiling; once it's done I'll write the config changes.

Compiled with no new errors. Now I'm writing the config changes.

The timings came out as expected. But graph.json grew by 1,800+ lines, so I'm checking where that came from to make sure nothing was written by mistake.

Only the intended items changed. Next I'll enter play mode and drive the character through these moves to check the parts that can be checked automatically. This briefly takes over Unity's play mode.

Waiting for the in-game test results.

The first automated attempt didn't respond to the simulated presses, so I'm looking into why.

Found it: the character's loaded move graph in play mode has 0 moves, so it can't act at all. I'm tracking down whether my change caused this.

Restarted play mode and am checking again whether the character loads its moves this time.

A second script recompile during play mode left the character with an empty move graph; restarting play mode fixed it, and I'm re-running the automated tests now.

Most checks passed, but the plunge landing recovery took longer than calculated, so I'm testing plunges from two heights to check consistency.

The high-plunge test was skipped because the hero was killed by a monster, but the low plunge shows landing recovery near 0.49s, not the 0.22s I calculated. I'm checking whether the skipped start of the clip is honored during landing.

The tower run was active, and the zombies had killed the character, ending the run. I'm restarting the run, moving the character away from the tower, and testing again.

Plunge landing recovery now takes about 0.23s before the next attack, whether the plunge starts from 2m or 4m, and the landing no longer lurches forward. Next I'll check the guard-into-attack transition.

Guard into attack works (the attack comes out right away). Checking whether the tower run that died during testing added points to this machine's saved progress, then exiting play mode.

I've made changes 1, 3, 4, 5, 6, 7 and 8 in your johnsneakers config. Before changing anything I saved the old config as a version named "调手感前", so you can press M in the game to compare. Nothing is committed.

**What changed (times are real seconds):**

| # | Change |
|---|---|
| 1 Wind-up | 攻击1's damage now lands at 0.09s (was 0.067), 攻击2 at 0.085 (was 0.011), 空中攻击1 at 0.089 (was 0.029). The heavy 攻击4 now keeps some of its wind-up and lands at 0.18s (was 0.072). Its tail is shorter, so the whole move went from 0.97s to 0.86s. |
| 3 Turning | Each attack can now turn around in its first 0.1s; before, attacks couldn't turn at all. |
| 4 Eaten presses | Added four links: 格挡→攻击1, 攻击4→攻击1 (from 0.57s), and 空中闪避→空中攻击1 and 空中闪避→下劈 (both from 0.24s). |
| 5 下劈 | Landing now replays the dive clip's landing part, and I added links out of it: 闪避 and 格挡 from 0.19s, 攻击1 and 起跳 from 0.22s, moving from 0.29s. I also zeroed the odd 300–480 m/s speed values in that clip. |
| 6 Dodge | Attacking out of a dodge now opens at 0.28s, after the invincibility ends at 0.27s. |
| 7 Hit pause | 攻击1: 0.03 → 0.06. 空中攻击3: 0.05 → 0.11, and its damage window is twice as long. |
| 8 Air | Air steering speed 3.81 → 5.5. Double jump opens at 0.12s after takeoff instead of 0.011s. New "下落重力" setting set to 1.6×: jump height is unchanged, the fall goes from about 0.41s to about 0.33s. |

"下落重力" needed code: one setting field, one gravity line (only applies while falling freely, not when hurt or during moves that hold you in the air), and a slider under 跳跃 in the action editor. The other changes are config only.

**Verified in play** (I drove the character with simulated presses):
- The full four-hit combo chains with the expected timings, and 攻击4→攻击1 restarts the combo.
- Dodge invincibility ends at 0.27s, and the attack comes out at 0.28s.
- Jump → double jump → 空中闪避 → 空中攻击1–3 all link up.
- 格挡→攻击1 works.
- 下劈 recovery is 0.23s whether you plunge from 2m or 4m, with no forward lurch on landing.
- Peak jump height is 2.35m and the fall is about 0.34s.
- No errors in the console.

**Not verified:**
- Turning during attacks. I couldn't simulate holding a direction, so you'll need to try it.
- What the new wind-ups look like on screen.

**Things to know:**
- The 闪避→攻击1→闪避 loop can no longer hit while invincible. Because 攻击1 can still dodge-cancel at 0.21s, the loop is still invincible more than half the time. If you want it stricter, the next step is to delay 攻击1's dodge cancel.
- Play mode was on 爬塔一局, and zombies killed the character once during my test. That run may have saved a few points to this machine (it now shows 21 points, with 激光 unlocked). I've exited play mode.
