# Last Round — a drunk-driving simulation game in CARLA

*Οδηγώντας υπό την επήρεια αλκοόλ*

**Last Round** is a short first-person serious game that simulates alcohol-impaired night-time
driving in the [CARLA](https://carla.org) open-source driving simulator. The player leaves a bar
late at night and tries to drive home through a rainy city while their control of the car and
their vision are degraded. The drive ends in a crash, followed by Greek road-safety statistics.

The game was developed by students of the Music School of Chania (Greece) for the Vodafone
Foundation *Generation Next* 2023–2024 competition. It was co-designed with, and evaluated by,
ten adults in recovery from alcohol dependence at a treatment centre in Chania.

| | |
|---|---|
| ![Start of a session](docs/car_selection.jpg) | ![Driving with blurred vision](docs/driving.jpg) |
| Start of a session | Driving at night with blurred vision |
| ![Collision](docs/crash.jpg) | ![Closing screen](docs/screen_end.png) |
| Collision | Closing screen with road-safety statistics (in Greek) |

## Paper

A. Yannakakis, S. Konstantara, M. Andreadaki and D. Oungrini. *Last Round: A Drunk-Driving
Game Co-Designed with People in Recovery.* In Proceedings of the 11th International GamiFIN
Conference (GamiFIN 2027), Pyhä, Finland. ACM. To appear.

See [`CITATION.cff`](CITATION.cff) for a machine-readable citation.

## Impairment mechanics

The game is a modified version of CARLA's `manual_control.py` example client. Impairment is
produced by replacing its deterministic keyboard-to-control mapping with a stochastic one, and
by an image-space blur.

| Mechanic | Implementation (see `drunk_driving_sim.py`) |
|---|---|
| Delayed, erratic throttle | While *W/↑* is held, throttle is updated only when the time since the last update exceeds a threshold drawn every frame from {0.1, …, 3.0} s; each update adds a random 0.1–2.0 (clipped to 1.0). Releasing the key cuts throttle to 0. |
| Delayed, over-shooting steering | Steering updates are gated the same way ({0.1, …, 2.0} s). Each update adds 0.1–5.0 to the steering command, clipped to ±0.7, so 88 % of steps jump straight to full lock. Reversing direction first resets steering to 0, so a correction needs two delayed updates. |
| Noisy braking | Each frame the brake adds a random 0.1–1.0 (no delay); ≥ 0.5 triggers a tyre-screech sound. |
| Blurred vision | Gaussian blur (Pillow) over the camera image. Its radius grows from 0 to 15 px over the 3-minute session and by 0.05 px with every driving-key press (`--blur-mode progressive`, default). **B** switches it off and on (operator override). `--blur-mode toggle` restores the competition behaviour: fixed 15 px, switched with **B**. |
| Glare | Produced by CARLA's night and rain rendering (headlights, street lights, wet-road reflections). |
| Feedback | Greek on-screen warnings on lane-marking invasion and on every collision ("Μήπως ήπιαμε λίγο παραπάνω;"). |
| Ending | *Emergent:* a collision with a vehicle or pedestrian, or any impact with normal impulse > 300 N·s. *Forced:* if no such crash has happened after 3 minutes (`--time-limit 180`), the player loses control: full throttle, steering towards the nearest vehicle ahead (or full lock into the roadside), and the next collision ends the game (after at most `--crash-timeout 8` s). Either way: tyre, scream and ambulance sounds, then a typed-out screen with road-death statistics and the question "Τελικά, λίγες ώρες περισσότερης 'διασκέδασης' αξίζουν μιά ζωή;". |

Because the delay threshold is re-drawn every frame, the effective latency is much shorter than
the threshold range suggests, and it depends on frame rate. At 60 FPS (simulated, 20 000
trials): throttle median 0.32 s (95th percentile 0.60 s), steering median 0.27 s (0.48 s).

## Requirements

* CARLA server **0.9.14 or 0.9.15** (Windows or Linux, dedicated GPU) —
  <https://github.com/carla-simulator/carla/releases>. The study used the 0.9.14 Windows build.
* Python 3.7–3.10 (CARLA wheels exist for 3.7/3.8 in 0.9.14–0.9.15)
* `pip install -r requirements.txt` (pick the `carla` version that matches your server)

## Running

```bash
# 1. start the simulator (Windows: CarlaUE4.exe ; Linux: ./CarlaUE4.sh)
# 2. optional: add traffic with the script from CARLA's PythonAPI/examples
python generate_traffic.py -n 40 -w 20
# 3. start the game (night, rain)
python drunk_driving_sim.py --town Town10HD_Opt --weather HardRainNight --res 1920x1080
```

Useful options: `--time-limit 180` (0 disables the forced crash), `--blur-mode progressive|toggle`, `--blur-radius 15` (maximum radius), `--blur-press-step 0.05`, `--blur` (toggle mode: start blurred), `--screenshot-every 5`,
`--outro-hold 10` (keep the final screen longer), `--sync`.

### Controls

W/S or ↑/↓ throttle/brake · A/D or ←/→ steer · Space handbrake · **B** blur on/off (override) ·
**F12** screenshot (saved to `./screenshots/`) · F1 HUD · H help · Esc quit.
The remaining CARLA `manual_control` keys (camera, weather, lights, recorder) are unchanged.

### Assets

Place the following files in `assets/` (not included in this repository; any short clips work):
`ambulance.mp3`, `tyres.mp3`, `screaming.mp3`, `drunk-driving-icon-RED.png`.
The game runs silently if they are missing.

## Version history

[`original/drunk_driving_sim_competition.py`](original/drunk_driving_sim_competition.py) is the
code exactly as submitted to the competition. `drunk_driving_sim.py` fixes defects and adds
reproducibility options, and adds the progressive blur and the forced crash after three minutes
described in the paper. See [`CHANGES.md`](CHANGES.md).

## Acknowledgements

We thank the participants and staff of the treatment centre, our supervising teachers Pinelopi
Kolokotroni and Aggelos Antikatzidis, and the Vodafone Foundation *Generation Next* programme.

## Licence

MIT (see [`LICENSE`](LICENSE)), retaining the original CARLA copyright notice
(© Computer Vision Center, Universitat Autònoma de Barcelona).
