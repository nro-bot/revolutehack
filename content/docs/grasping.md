# Visual Grasping

Pick up objects the camera sees, with YOLO detection and a depth camera on the arm. From Seeed's [visual grasping demo](https://wiki.seeedstudio.com/rebot_arm_b601_rs_grasping_demo/).

- Needs: the calibrated arm, an RGB-D camera (Orbbec Gemini 2, RealSense D435i or D405) on USB 3.0

## 1. Device Permissions

```bash
sudo chmod a+rw /dev/bus/usb/*/*
sudo chmod 666 /dev/ttyUSB0
```
