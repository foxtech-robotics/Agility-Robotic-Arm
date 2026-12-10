<div align="center">

# Agility Robotic Arm based on the OpenArm

<img src="./img/Agility-A1-Black-Version__53260.webp" alt="Agility-A1 Banner" width="600">

[![ROS](https://img.shields.io/badge/ROS-Humble-orange.svg)](#-开源路线图)
[![LeRobot](https://img.shields.io/badge/Framework-LeRobot-yellow.svg)](#-开源路线图)
[![Isaac Sim](https://img.shields.io/badge/Framework-Isaac%20Sim-yellow.svg)](#-开源路线图)
[![商用合作](https://img.shields.io/badge/Commercial-Contact%20Us-red.svg)](mailto:support1@foxtechrobot.com)

[简体中文](README_CN.md) · [English](README.md) 

</div>

---

## 目录

- [项目简介](#-项目简介)
- [获取方式](#-获取方式)
- [电机套件](#-电机套件)
- [致谢](#-致谢)
- [联系我们](#-联系我们)

---

## 项目简介

Agility Robotic Arm 基于 OpenArm 平台打造，采用仿人机械臂设计，面向物理人工智能研究、操作实验以及实际场景部署。其硬件设计与软件栈完全开源，支持二次定制与机器人学习开发。
从硬件设计到软件栈全部开源，包含机械 CAD 文件、PCB 原理图、固件源代码以及上位机控制软件，大幅降低用户的开发门槛与研发成本。
全套 CAD 模型、固件、控制代码以及仿真工具均可公开获取，助力机器人编程、快速定制与产品开发。
Agility Robotic Arm 支持流畅遥操作、实时重力补偿，关节具备柔顺性与反向驱动能力，可在大量接触交互场景下实现灵巧、强劲且安全的作业。

## 获取方式

| 型号 | 资料 | 外观 | 购买渠道 |
| :--- | :--- | :--- | :--- |
| **Agility A1** | 原生<a href="https://github.com/enactic/OpenArm">openarm1.0</a> | <img src="./img/Agility-A1-Black-Version__53260.webp" alt="Agility-A1" width="100"> | [购买](https://store.foxtech.com/agility-a1-robotic-arm-fully-open-source-humanoid-robot-arm/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a1-fully-open-source-humanoid-robot-arm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2** | A2基础包(灵足电机)<br><a href="https://github.com/foxtech-robotics/openarmx_description">openarmx_description</a><br><a href="https://github.com/foxtech-robotics/openarmx_motor_manager">openarmx_motor_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_ros2">openarmx_ros2</a><br><a href="https://github.com/foxtech-robotics/openarmx_tools">openarmx_tools</a> | <img src="./img/Agility-A2-Black.webp" alt="Agility-A2" width="100"> | [购买](https://store.foxtech.com/agility-a2-dual-arm-robotic-research-platform/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-dual-arm-robotic-research-platform-based-on-the-openarm.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 Dual-Arm<br>Isomorphic Teleoperation Robot System** | 依赖Agility A2基础包<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_bimanual">openarmx_teleop_bimanual</a> | <img src="./img/A2-TG-main-2__58439.webp" alt="Agility-A2-TG" width="100"> | [购买](https://store.foxtech.com/agility-a2-isomorphic-teleoperation-set/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-isomorphic-teleoperation-set.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 + ExoArm-7 Bimanual<br>Teleoperation Kit for VLA Data Collection<br> & Robot Learning** | 依赖Agility A2基础包<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_exo">openarmx_teleop_exo</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/EAC-main-5__95010.webp" alt="Agility-A2+ExoArm-7" width="100"> | [购买](https://store.foxtech.com/agility-a2-exoarm-7-bimanual-teleoperation-kit-for-vla-data-collection-robot-learning/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-exoarm-7-bimanual-teleoperation-kit-for-vla-data-collection-amp-robot-learning.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 + ExoArm-7 Exoskeleton Arm VLA Suite** | 依赖Agility A2基础包<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_exo">openarmx_teleop_exo</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/028__82479.webp" alt="Agility A2 + ExoArm-7 Exoskeleton Arm VLA Suite" width="100"> | [购买](https://store.foxtech.com/agility-a2-robot-arm-exoskeleton-arm-vla-suite-for-embodied-ai-research-robot-learning-rapid-poc-validation/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-robot-arm-exoarm-7-exoskeleton-vla-suite.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 Isomorphic Teleoperation VLA Suite** | 依赖Agility A2基础包<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_bimanual">openarmx_teleop_bimanual</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a> | <img src="./img/VLA-main-2__79519.jpg" alt="Agility A2 Isomorphic Teleoperation VLA Suite" width="100"> | [购买](https://store.foxtech.com/agility-a2-isomorphic-teleoperation-vla-suite?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-isomorphic-vla-suite-leader-follower-dual-arm-robot-for-embodied-ai-amp-robot-learning-1.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 VR Teleoperation Dual-Arm Robot System** | 依赖Agility A2基础包<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr">openarmx_teleop_vr</a><br><a href="https://github.com/foxtech-robotics/openarmx_visio_h264">openarmx_visio_h264</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr_apk">openarmx_teleop_vr_apk</a> | <img src="./img/-11__45193.webp" alt="Agility A2 VR Teleoperation Dual-Arm Robot System" width="100"> | [购买](https://store.foxtech.com/agility-a2-vr-teleoperation-dual-arm-robot-system-embodied-ai-vla-based-learning/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-vr-teleoperation-kit-dual-arm-robot-for-embodied-ai-vla-learning.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **Agility A2 VR Teleoperation VLA Suite** | 依赖Agility A2基础包<br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr">openarmx_teleop_vr</a><br><a href="https://github.com/foxtech-robotics/openarmx_visio_h264">openarmx_visio_h264</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_vr_apk">openarmx_teleop_vr_apk</a><br><a href="https://github.com/foxtech-robotics/openarmx_vla">openarmx_vla</a> | <img src="./img/01__34631.webp" alt="Agility A2 VR Teleoperation VLA Suite" width="100"> | [购买](https://store.foxtech.com/agility-a2-vr-teleoperation-vla-suite-robot-learning-rapid-poc-validation/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/agility-a2-robot-arm-vr-teleoperation-vla-suite-robot-learning-rapid-poc-validation.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **EXO-KER Lite** | <a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/EXO-KER-main-2__15366.webp" alt="EXO-KER Lite" width="100"> | [购买](https://store.foxtech.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton-for-robot-teleoperation-open-source-development-imitation-learning-data-collection.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
| **ExoArm-7 Pro** | <a href="https://github.com/foxtech-robotics/openarmx_ker_dora">openarmx_ker_dora</a><br><a href="https://github.com/foxtech-robotics/openarmx_teleop_ker">openarmx_teleop_ker</a><br><a href="https://github.com/foxtech-robotics/openarmx_ker_manager">openarmx_ker_manager</a><br><a href="https://github.com/foxtech-robotics/openarmx_firmware_ker">openarmx_firmware_ker</a> | <img src="./img/ExoArm-7-Pro-main-2__20115.webp" alt="ExoArm-7 Pro" width="100"> | [购买](https://store.foxtech.com/exoarm-7-pro-wearable-exoskeleton-with-optional-teleoperation-data-gloves-for-embodied-ai-vla-data-collection/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/exoarm-7-pro-wearable-exoskeleton-with-optional-teleoperation-data-gloves-for-embodied-ai-vla-data-collection.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |

### 电机套件

DM 版本套件方案：

- **[机械臂本体电机套件](https://store.foxtech.com/openarm-damiao-motor-kit/?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm)** —— 仅含机械臂电机

## 致谢

** 生态与软件支持**

- [Hugging Face LeRobot](https://github.com/huggingface/lerobot) —— 优秀的端到端机器人学习框架
- [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) —— 强大的机器人仿真与合成数据平台

** 核心硬件伙伴**

- [达妙科技 Damiao Technology](https://www.damiaokeji.com/)
- [灵足时代 Robstride](https://robstride.com/)

** 致敬先驱项目**

- [OpenArm](https://openarm.dev/)
- [OpenArmX](https://openarmx.com/)

## 联系我们

- **开源进度 & 技术支持** —— 张女士：[support1@foxtechrobot.com](mailto:support1@foxtechrobot.com)
- **未来合作 & 轻量化定制** —— 张女士：[support1@foxtechrobot.com](mailto:support1@foxtechrobot.com)
