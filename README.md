# robot-compiler-examples

Public example notebooks for robot-compiler.

These notebooks are generic: they take the `.zip` robot package you export from the
robot-compiler Web UI and run on it. No knowledge of the robot-compiler codebase is required.

## Walking Reinforcement Learning (GPU, Google Colab)

Train a walking policy for your assembled robot on a free Colab GPU using the
[Genesis](https://github.com/Genesis-Embodied-AI/Genesis) simulator and
Stable-Baselines3 (PPO).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iory/robot-compiler-examples/blob/main/robot_walking_rl.ipynb)

1. Export the **ROS Package (ZIP)** of your robot from the robot-compiler Web UI.
2. Open the notebook in Colab (button above) and set the runtime to **T4 GPU**
   (`Runtime > Change runtime type > T4 GPU`).
3. Upload the ZIP into the Colab file manager and run the cells.
