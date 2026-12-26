<div align="center">

# Vision-Based Object Tracking with DJI Tello

### A palm-sized drone that follows a colored target

**Phan Van Hoang Anh**<br><sub>Intelligent Systems Laboratory (ISLab), HCMUTE · 2022</sub>

<p>
<img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python: 3">
<img src="https://img.shields.io/badge/OpenCV-vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV: vision">
<img src="https://img.shields.io/badge/Drone-DJI%20Tello-333333?style=flat-square&logo=dji&logoColor=white" alt="Drone: DJI Tello">
</p>

</div>

---

<p align="center"><img src="assets/tello_internals.jpg" width="36%" alt="The DJI Tello with its lower cover removed, showing the downward-facing sensors"></p>

## TL;DR

The drone streams video to a computer, which finds a yellow target and flies the drone so that the target stays centered and about 30 cm away.

## Method

```mermaid
flowchart LR
  V[Tello video] --> H[Color threshold]
  H --> C[Regions above<br/>1000 px²]
  C --> E1[Horizontal error]
  C --> E2[Vertical error]
  C --> E3[Distance error]
  E1 --> Y[Yaw]
  E2 --> Z[Up / down]
  E3 --> X[Forward / back]
  Y & Z & X --> RC[RC command]
```

**Distance from one camera.** For a target of known width $W$ that appears $w$ pixels wide, with focal length $f$ in pixels:

```math
d = \frac{W f}{w}, \qquad W = 5.5\ \mathrm{cm},\; f = 440
```

**Control.** Independent loops drive yaw, height and distance. Commands are limited to ± 100, and targets touching the image border are ignored.

| Axis | Error gain | Error-difference gain |
|---|---|---|
| Yaw | 0.35 | 0.05 |
| Height | 0.5 | 0 |
| Distance | 0.7 | 0.6 |

## Quick start

```bash
git clone https://github.com/hoanganhidi0822/Dji-Tello.git
cd Dji-Tello/Color_Obj_Tracking
pip install djitellopy opencv-python numpy
python Object_tracking.py
```

Connect the computer to the Tello Wi-Fi first. **The drone takes off as soon as the script starts.**

| Key | Action |
|---|---|
| `q` | Land and quit |
| `p` / `m` | Increase / decrease distance gain |
| `=` / `-` | Increase / decrease yaw gain |

> [!WARNING]
> Fly in an open space with propeller guards, and keep a hand near the `q` key.

## Repository structure

| Path | Purpose |
|---|---|
| `Color_Obj_Tracking/` | Color tracking and control |
| `DroneFaceTracking-master/` | Third-party face tracking example |

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
