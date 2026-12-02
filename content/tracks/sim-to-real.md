# Sim to Real

Teleoperate a simulated reBot arm in Isaac Sim, record datasets there, train a policy on them, then run it on the real arm.

## Links

- [reBot Arm in Isaac Sim](https://wiki.seeedstudio.com/rebot_arm_b601_rs_isaacsim/): Seeed's wiki guide to simulating this arm, with the [rebot-arm-dli-isaacsim](https://github.com/Seeed-Projects/rebot-arm-dli-isaacsim) project behind it. See the Sim to Real tutorial step.
- [Isaac Sim download](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/download.html#isaac-sim-latest-release) and [install guide](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/quick-install.html): the simulator, as a standalone build for Linux or Windows.
- [Train an SO-101 Robot From Sim-to-Real With NVIDIA Isaac](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/): NVIDIA's free course, with its [workshop code](https://github.com/isaac-sim/Sim-to-Real-SO-101-Workshop).
- [LeRobot: ACT](https://huggingface.co/docs/lerobot/act): training and running the policy on the real arm.
- [ACT paper](https://arxiv.org/abs/2304.13705) and [domain randomization paper](https://arxiv.org/abs/1703.06907).

## Videos

- [Train an SO-101 Robot From Sim-to-Real](https://www.youtube.com/playlist?list=PL2bKqBZg-pzVQspO8-wieuIFctBdz_Tr_): the NVIDIA course, as a playlist.
- [From Zero to Teleop: LeRobot SO-101 + Isaac Sim](https://www.youtube.com/watch?v=mQ7O73dEDcU): step by step to a pick-and-place in sim.
- [Dual xArm imitation learning with LeRobot ACT](https://www.youtube.com/watch?v=wBwZH6POk38): what a trained ACT policy looks like on real arms.
