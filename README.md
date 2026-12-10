<div align="center">

# Agility Robotic Arm based on the OpenArm

<img src="./img/Agility-A1-Black-Version__53260.webp" alt="Agility-A1 Banner" width="600">

[![ROS](https://img.shields.io/badge/ROS-Humble-orange.svg)](#-open-source-roadmap)
[![LeRobot](https://img.shields.io/badge/Framework-LeRobot-yellow.svg)](#-open-source-roadmap)
[![Isaac Sim](https://img.shields.io/badge/Framework-Isaac%20Sim-yellow.svg)](#-open-source-roadmap)
[![Commercial Partnership](https://img.shields.io/badge/Commercial-Contact%20Us-red.svg)](mailto:support1@foxtechrobot.com)

[简体中文](README_CN.md) · [English](README.md)

</div>

---

## Table of Contents

- [Project Overview](#-project-overview)
- [How to Get It](#-how-to-get-it)
- [Motor Kit](#-motor-kit)
- [Acknowledgements](#-acknowledgements)
- [Contact Us](#-contact-us)

---

## Project Overview

The Agility Robotic Arm is built on the OpenArm platform and uses a humanoid robotic arm design aimed at physical AI research, manipulation experiments, and real-world deployment. Both its hardware design and software stack are fully open source, supporting secondary customization and robot learning development.

Everything from hardware design to the software stack is open source, including mechanical CAD files, PCB schematics, firmware source code, and host-side control software, greatly lowering the development barrier and R&D cost for users.

The full set of CAD models, firmware, control code, and simulation tools is publicly available, facilitating robot programming, rapid customization, and product development.

The Agility Robotic Arm supports smooth teleoperation and real-time gravity compensation. Its joints offer compliance and back-drivability, enabling dexterous, powerful, and safe operation in scenarios with extensive contact interaction.

## How to Get It

| Model | Resources | Appearance | Purchase Channel |
| :--- | :--- | :--- | :--- |
| **Agility A1** | Native <a href="https://github.com/enactic/OpenArm">openarm1.0</a> | <img src="./img/Agility-A1-Black-Version__53260.webp" alt="Agility-A1" width="100"> | [Buy Now](https://store.foxtech.com/agility-a1-robotic-arm-fully-open-source-humanoid-robot-arm/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a1-fully-open-source-humanoid-robot-arm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2** | A2 base kit (Robstride motors)<br><a href="https://github.com/foxtech-robotics/openarmx_description">openarmx_description</a><br><a href="https://github.com/foxtech-robotics/openarmx_motor_manager">openarmx_motor_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_ros2">openarmx_ros2</a><br><a href="https://github.com/foxtech-robotics/openarmx_tools">openarmx_tools</a> | <img src="./img/Agility-A2-Black.webp" alt="Agility-A2" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-dual-arm-robotic-research-platform/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-dual-arm-robotic-research-platform-based-on-the-openarm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 Dual-Arm<br>Isomorphic Teleoperation Robot System** | Requires the Agility A2 base kit<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_bimanual">openarmx_teleop_bimanual</a> | <img src="./img/A2-TG-main-2__58439.webp" alt="Agility-A2-TG" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-isomorphic-teleoperation-set/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-isomorphic-teleoperation-set.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 + ExoArm-7 Bimanual<br>Teleoperation Kit for VLA Data Collection<br> & Robot Learning** | Requires the Agility A2 base kit<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_exo">openarmx_teleop_exo</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/EAC-main-5__95010.webp" alt="Agility-A2+ExoArm-7" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-exoarm-7-bimanual-teleoperation-kit-for-vla-data-collection-robot-learning/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-exoarm-7-bimanual-teleoperation-kit-for-vla-data-collection-amp-robot-learning.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 + ExoArm-7 Exoskeleton Arm VLA Suite** | Requires the Agility A2 base kit<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_exo">openarmx_teleop_exo</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/028__82479.webp" alt="Agility A2 + ExoArm-7 Exoskeleton Arm VLA Suite" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-robot-arm-exoskeleton-arm-vla-suite-for-embodied-ai-research-robot-learning-rapid-poc-validation/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-robot-arm-exoarm-7-exoskeleton-vla-suite.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 Isomorphic Teleoperation VLA Suite** | Requires the Agility A2 base kit<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_bimanual">openarmx_teleop_bimanual</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a> | <img src="./img/VLA-main-2__79519.jpg" alt="Agility A2 Isomorphic Teleoperation VLA Suite" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-isomorphic-teleoperation-vla-suite?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-isomorphic-vla-suite-leader-follower-dual-arm-robot-for-embodied-ai-amp-robot-learning-1.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 VR Teleoperation Dual-Arm Robot System** | Requires the Agility A2 base kit<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr">openarmx_teleop_vr</a><br><a href="https://github.com/foxtech-robotics/openarmx_visio_h264">openarmx_visio_h264</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr_apk">openarmx_teleop_vr_apk</a> | <img src="./img/-11__45193.webp" alt="Agility A2 VR Teleoperation Dual-Arm Robot System" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-vr-teleoperation-dual-arm-robot-system-embodied-ai-vla-based-learning/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-vr-teleoperation-kit-dual-arm-robot-for-embodied-ai-vla-learning.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 VR Teleoperation VLA Suite** | Requires the Agility A2 base kit<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr">openarmx_teleop_vr</a><br><a href="https://github.com/foxtech-robotics/openarmx_visio_h264">openarmx_visio_h264</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr_apk">openarmx_teleop_vr_apk</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a> | <img src="./img/01__34631.webp" alt="Agility A2 VR Teleoperation VLA Suite" width="100"> | [Buy Now](https://store.foxtech.com/agility-a2-vr-teleoperation-vla-suite-robot-learning-rapid-poc-validation/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/agility-a2-robot-arm-vr-teleoperation-vla-suite-robot-learning-rapid-poc-validation.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **EXO-KER Lite** | <a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/EXO-KER-main-2__15366.webp" alt="EXO-KER Lite" width="100"> | [Buy Now](https://store.foxtech.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton-for-robot-teleoperation-open-source-development-imitation-learning-data-collection.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **ExoArm-7 Pro** | <a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/ExoArm-7-Pro-main-2__20115.webp" alt="ExoArm-7 Pro" width="100"> | [Buy Now](https://store.foxtech.com/exoarm-7-pro-wearable-exoskeleton-with-optional-teleoperation-data-gloves-for-embodied-ai-vla-data-collection/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/exoarm-7-pro-wearable-exoskeleton-with-optional-teleoperation-data-gloves-for-embodied-ai-vla-data-collection.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |

### Motor Kit

DM-version kit options:

- **[Robotic Arm Body Motor Kit](https://store.foxtech.com/openarm-damiao-motor-kit/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm)** —— Robotic arm motors only

## Acknowledgements

**Ecosystem and Software Support**

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot) —— An excellent end-to-end robot learning framework
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) —— A powerful robot simulation and synthetic data platform

**Core Hardware Partners**

- [Damiao Technology](https://www.damiaokeji.com/)
- [Robstride](https://robstride.com/)

**Tribute to Pioneering Projects**

- [OpenArm](https://openarm.dev/)
- [OpenArmX](https://openarmx.com/)

## Contact Us

- **Open Source Progress & Technical Support** —— Anni Zhang: [support1@foxtechrobot.com](mailto:support1@foxtechrobot.com)
- **Future Collaboration & Lightweight Customization** —— Anni Zhang: [support1@foxtechrobot.com](mailto:support1@foxtechrobot.com)