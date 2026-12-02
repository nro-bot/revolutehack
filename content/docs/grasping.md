# Visual Grasping

Pick up objects the camera sees, with YOLO detection and a depth camera on the arm. From Seeed's [visual grasping demo](https://wiki.seeedstudio.com/rebot_arm_b601_rs_grasping_demo/).

- Needs: the calibrated arm, an RGB-D camera (Orbbec Gemini 2, RealSense D435i or D405) on USB 3.0

## 1. Device Permissions

```bash
sudo chmod a+rw /dev/bus/usb/*/*
sudo chmod 666 /dev/ttyUSB0
```

## 2. Install

The project ships a conda file. The same environment with UV:

```bash
git clone https://github.com/Seeed-Projects/reBot-DevArm-Grasp.git rebot_grasp
cd rebot_grasp
uv venv --python 3.10
source .venv/bin/activate
```

```bash
uv pip install "numpy<2.0"
```

```bash
uv pip install "scipy>=1.10"
```

```bash
uv pip install "pin==3.9.0"
```

```bash
uv pip install "matplotlib>=3.10.0"
```

```bash
uv pip install "pyyaml>=6.0"
```

Pinocchio is published on PyPI as `pin`. Then PyTorch, with the CUDA build if you have an NVIDIA GPU:

```bash
uv pip install -r requirements-pytorch.txt --index-url https://download.pytorch.org/whl/cu128
```

```bash
# CPU only
uv pip install -r requirements-pytorch.txt --index-url https://download.pytorch.org/whl/cpu
```

Then the project's dependencies and the arm SDK:

```bash
uv pip install -r requirements.txt -c requirements-pytorch.txt
git clone https://github.com/Seeed-Projects/reBotArm_control_py.git sdk/reBotArm_control_py
uv pip install -e sdk/reBotArm_control_py
python -c "import torch, cv2, pinocchio; from ultralytics import YOLO; print('OK', torch.__version__, torch.cuda.is_available())"
```
