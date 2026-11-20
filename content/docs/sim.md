# Sim to Real

Teleoperate a simulated reBot Arm in Isaac Sim, record a dataset, train on it. From Seeed's [rebot-arm-dli-isaacsim](https://github.com/Seeed-Projects/rebot-arm-dli-isaacsim) project and [wiki guide](https://wiki.seeedstudio.com/rebot_arm_b601_rs_isaacsim/).

Needs an NVIDIA RTX GPU with 12 GB VRAM, Isaac Sim 6.1, and the calibrated leader arm.

## 1. Isaac Sim

Standalone Linux build, about 13 GB. Seeed tests with 6.1; 6.2 is the [latest](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html#isaac-sim-latest-release).

- Isaac Sim 6.1.0: [x86_64](https://downloads.isaacsim.nvidia.com/isaac-sim-standalone-6.1.0-linux-x86_64.zip), [aarch64](https://downloads.isaacsim.nvidia.com/isaac-sim-standalone-6.1.0-linux-aarch64.zip)
- Isaac Sim 6.2.0: [x86_64](https://downloads.isaacsim.nvidia.com/isaac-sim-standalone-6.2.0-linux-x86_64.zip), [aarch64](https://downloads.isaacsim.nvidia.com/isaac-sim-standalone-6.2.0-linux-aarch64.zip)

Then, following NVIDIA's [install guide](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/quick-install.html):

```bash
unzip isaac-sim-standalone-6.1.0-linux-x86_64.zip -d ~/isaacsim
cd ~/isaacsim
./post_install.sh
```

## 2. The Project

```bash
sudo apt install -y git-lfs
cd ~
git clone https://github.com/Seeed-Projects/rebot-arm-dli-isaacsim.git
cd rebot-arm-dli-isaacsim
git lfs install
git lfs pull
```

## 3. Teleoperate in the Simulation

```bash
cd ~/rebot-arm-dli-isaacsim
./run.sh --leader-port /dev/ttyUSB0
```

Click the Isaac Sim viewport first so it has keyboard focus. Keys while recording:

- **S**: start or stop an episode.
- **C**: discard the episode.

Episodes are saved as a LeRobot dataset in `datasets/rebot_stationery_front_side`.

## 4. Visualize and Replay

```bash
lerobot-dataset-viz \
    --repo-id local/rebot_stationery_front_side \
    --root ~/rebot-arm-dli-isaacsim/datasets/rebot_stationery_front_side \
    --episode-index 0
```

```bash
cd ~/rebot-arm-dli-isaacsim
./run.sh --no-start-bridge --no-recording --no-dr
~/rebot_lerobot/lerobot/.venv/bin/python scripts/replay_episode.py --episode 0
```
