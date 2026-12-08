# Changes from the competition version (`original/drunk_driving_sim_competition.py`)

Gameplay mechanics (throttle/steering/brake randomisation, blur radius, end conditions, texts)
are unchanged. Fixes:

1. **Keyboard events were swallowed.** `SoundManager.handle_events()` called
   `pygame.event.get()` every frame, emptying the queue before `KeyboardControl.parse_events()`
   ran; key toggles (B, Esc, H, F1, …) therefore worked only sporadically. Only sound
   end-events are now consumed. Driving keys were unaffected (they use `key.get_pressed()`).
2. **Blur only flickered.** The previous frame was blurred and flipped, then the sharp camera
   frame was drawn over it and flipped again. Render order is now camera → blur → HUD.
   B now toggles blur on and off (previously on only).
3. **Collisions with moving vehicles did not end the game** unless the impulse exceeded 300,
   because vehicle display names (e.g. "Tesla Model3") never contain "Car". Vehicles and
   walkers are now matched by `type_id`. Crash sounds play on every fatal collision.
4. **Hard-coded asset paths** (`E:\Carla_WindowsNoEditor\PythonAPI\examples\`) replaced by
   `./assets/`; missing assets no longer crash the game.
5. `np.bool` (removed in NumPy ≥ 1.24) → `bool`; HUD no longer crashes when no monospace font
   is installed; empty lane-invasion events guarded; client timeout 2000 s → 60 s;
   final statistics text is word-wrapped and scales with resolution.

Additions: `--town`, `--weather`, `--blur`, `--blur-radius`, `--screenshot-every`,
`--outro-hold`; F12 screenshots; automatic screenshots of the crash frame and the final screen.

# Progressive blur and forced crash

Added after the competition version, to match the game as described in the GamiFIN 2027 paper.
Both can be switched off to reproduce the earlier behaviour (`--blur-mode toggle --time-limit 0`).

1. **Progressive blur** (`--blur-mode progressive`, default). The Gaussian blur radius is
   `min(R, R * t / T + k * n)`, where `R` = `--blur-radius` (15 px), `t` the time played,
   `T` = `--time-limit` (180 s), `n` the number of driving-key presses (W/A/S/D and arrows)
   and `k` = `--blur-press-step` (0.05 px). **B** remains an operator override.
2. **Forced crash** (`--time-limit 180`). After `T` seconds without a fatal crash, player input
   is ignored: full throttle, steering towards the nearest vehicle ahead within 60 m, otherwise
   full lock to one side. Any collision in this phase ends the game; if none occurs within
   `--crash-timeout` (8 s), the crash sequence is triggered anyway.
