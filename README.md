<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Xiaobo Zhang (@kellyrest) — Robotics Planning, Manipulation &amp; Edge Vision" src="./assets/banner-light.svg" width="100%" />
  </picture>
</div>

<br />

### About

I am **Xiaobo Zhang** (`@kellyrest`), an M.S. student in **Artificial Intelligence** at **Northeastern University (NEU)** with a B.Eng. in **Robotics Engineering** from **Chongqing University of Posts and Telecommunications (CQUPT)**. My work focuses on **robotic motion planning &amp; control**, **closed-loop vision-language manipulation**, **physics simulation**, and **real-time edge computer vision**—bridging multimodal perception and deterministic C++/Python execution across MuJoCo, Baidu Apollo, and NVIDIA Jetson platforms.

<p>
  <a href="mailto:xiaobo_zhang7319@163.com"><img src="https://img.shields.io/badge/Email-xiaobo__zhang7319%40163.com-e8f1fb?style=flat-square&logo=maildotru&logoColor=0284c7&labelColor=dbeafe" alt="Email xiaobo_zhang7319@163.com" /></a>
  <a href="https://github.com/kellyrest"><img src="https://img.shields.io/badge/GitHub-@kellyrest-e8f1fb?style=flat-square&logo=github&logoColor=0f172a&labelColor=dbeafe" alt="GitHub @kellyrest" /></a>
  <img src="https://img.shields.io/badge/Affiliation-Northeastern_University_(NEU)-eef2ff?style=flat-square&labelColor=e0e7ff" alt="Northeastern University" />
</p>

---

### Education

| Institution | Degree &amp; Major | Period | Highlights |
| :--- | :--- | :--- | :--- |
| **Northeastern University (NEU)** | M.S. in Artificial Intelligence | `2025.09 – 2028.06` | GPA `3.62 / 4.0` · Freshman &amp; Academic Scholarships |
| **Chongqing Univ. of Posts and Telecom. (CQUPT)** | B.Eng. in Robotics Engineering | `2021.09 – 2025.06` | GPA `3.35 / 4.0` · National Encouragement Scholarship |

---

### Selected Projects

<p align="center">
  <a href="https://github.com/kellyrest/graspfruit">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/project-graspfruit-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/project-graspfruit-light.svg" />
      <img alt="graspfruit — Closed-Loop VLM Robotic Grasping &amp; 3D Motion Planning" src="./assets/project-graspfruit-light.svg" width="48.8%" />
    </picture>
  </a>
  &nbsp;
  <a href="https://github.com/kellyrest/polar_camera">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/project-polar-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/project-polar-light.svg" />
      <img alt="polar_camera — Underwater Polarization Imaging &amp; Real-Time Descattering" src="./assets/project-polar-light.svg" width="48.8%" />
    </picture>
  </a>
</p>

- **[`graspfruit`](https://github.com/kellyrest/graspfruit)** *(2026.09 – 2026.12)* — Closed-loop vision-language robotic grasping and 3D obstacle avoidance in **MuJoCo (UR5e + Robotiq 2F-85)**. Integrates RGB-D 3D scene graphs + leader-line Set-of-Mark (SoM) with **Qwen3-VL**, **SAM 2.1**, and **OpenCLIP (CUDA)** (`77.8% → 100%` grounding accuracy, Box IoU `0.423 → 0.885`); synthesizes 6D grasps via **GraspNet + PCA** and plans collision-free trajectories with **6-DoF RRT-Connect + Minimum-Jerk** under pure contact physics with force-based slip re-grasping. Verified by an offline ground-truth evaluator and **262 automated tests** (`22.2% → 0%` wrong-target drop rate, neighbor perturbation `63 mm → 0.32 mm`, `9/9` full-table sorting).
- **[`polar_camera`](https://github.com/kellyrest/polar_camera)** *(2026.02 – 2026.09)* — Real-time underwater polarization imaging and descattering system on **NVIDIA Jetson Orin Nano (Linux ARM64)**. Connects industrial 4-channel polarization cameras (Lucid / Daheng / Hikvision GigE sync) via C++ zero-copy POSIX shared memory (`/polarization_shm`) to a **TensorRT 10.3 FP16** Transformer engine—achieving **50%+ FPS speedup at 1080P** and **&lt; 120 ms end-to-end latency**, validated across controlled turbid-water experiments against RGB baselines.
- **Baidu Apollo Autonomous Driving Simulation** *(2024.05 – 2024.08 · National First Prize)* — Built C++ simulation &amp; module integration workflows on **Baidu Apollo** covering urban roads, highways, and parking scenarios (lane change, overtaking, autonomous parking, and pull-over). Tuned planning and longitudinal/lateral speed-control modules for smoother trajectories and stable car-following, winning **National First Prize** at the 26th China Robotics and AI Competition (Apollo Track).
- **[`A-Review-of-Polarization-Image-Denoising-Techniques`](https://github.com/kellyrest/A-Review-of-Polarization-Image-Denoising-Techniques)** — Structured LaTeX literature survey on polarization image denoising algorithms and physical priors.

<details>
<summary><strong>Demo Preview</strong> — <code>graspfruit</code> v0.3 pure-physics 9/9 sorting &amp; 3D obstacle avoidance (MuJoCo)</summary>
<br />

| Overhead Decision View (3D Scene Graph / SoM) | Front Execution View (Pure Contact Physics) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/kellyrest/graspfruit/main/docs/media/v0.3_physics_sort_all_overhead_2x.gif" alt="graspfruit overhead demo" width="100%" /> | <img src="https://raw.githubusercontent.com/kellyrest/graspfruit/main/docs/media/v0.3_physics_sort_all_front_2x.gif" alt="graspfruit front demo" width="100%" /> |

</details>

---

### Honors &amp; Awards

| Award | Competition |
| :--- | :--- |
| **National First Prize** | 26th China Robotics and Artificial Intelligence Competition (Baidu Apollo Autonomous Driving) |
| **National First Prize** | China Robot Competition &amp; RoboCup Open |
| **National Second Prize** | Siemens Cup China Intelligent Manufacturing Challenge |
| **National Third Prize** | Robocom Robotics Developer Competition |
| **First Prize (Chongqing)** | 14th Chinese Mathematics Competitions (CMC) |

---

### Technical Stack

| Category | Tools &amp; Frameworks |
| :--- | :--- |
| **Languages &amp; Core** | ![C++](https://img.shields.io/badge/C%2B%2B-e8f1fb?style=flat-square&logo=cplusplus&logoColor=0284c7) ![Python](https://img.shields.io/badge/Python-e8f1fb?style=flat-square&logo=python&logoColor=0284c7) ![CMake](https://img.shields.io/badge/CMake-e8f1fb?style=flat-square&logo=cmake&logoColor=2563eb) ![Linux](https://img.shields.io/badge/Linux-e8f1fb?style=flat-square&logo=linux&logoColor=334155) ![Git](https://img.shields.io/badge/Git-e8f1fb?style=flat-square&logo=git&logoColor=ea580c) ![LaTeX](https://img.shields.io/badge/LaTeX-e8f1fb?style=flat-square&logo=latex&logoColor=334155) |
| **Robotics &amp; Planning** | ![MuJoCo](https://img.shields.io/badge/MuJoCo-eef2ff?style=flat-square&labelColor=eef2ff) ![ROS](https://img.shields.io/badge/ROS-eef2ff?style=flat-square&logo=ros&logoColor=4f46e5) ![Baidu Apollo](https://img.shields.io/badge/Baidu_Apollo-eef2ff?style=flat-square&labelColor=eef2ff) ![RRT-Connect](https://img.shields.io/badge/6--DoF_RRT--Connect-eef2ff?style=flat-square&labelColor=eef2ff) ![IK &amp; Minimum-Jerk](https://img.shields.io/badge/IK_%2F_Minimum--Jerk-eef2ff?style=flat-square&labelColor=eef2ff) ![UR5e](https://img.shields.io/badge/UR5e_%2B_Robotiq_2F--85-eef2ff?style=flat-square&labelColor=eef2ff) |
| **Perception &amp; VLM** | ![PyTorch](https://img.shields.io/badge/PyTorch-f0f9ff?style=flat-square&logo=pytorch&logoColor=ea580c) ![OpenCV](https://img.shields.io/badge/OpenCV-f0f9ff?style=flat-square&logo=opencv&logoColor=059669) ![Qwen3-VL](https://img.shields.io/badge/Qwen3--VL_%2F_SoM-f0f9ff?style=flat-square&labelColor=f0f9ff) ![SAM 2.1](https://img.shields.io/badge/SAM_2.1-f0f9ff?style=flat-square&labelColor=f0f9ff) ![OpenCLIP](https://img.shields.io/badge/OpenCLIP-f0f9ff?style=flat-square&labelColor=f0f9ff) ![GraspNet](https://img.shields.io/badge/GraspNet-f0f9ff?style=flat-square&labelColor=f0f9ff) |
| **Edge &amp; Deployment** | ![TensorRT](https://img.shields.io/badge/TensorRT_FP16-ecfdf5?style=flat-square&logo=nvidia&logoColor=16a34a) ![CUDA](https://img.shields.io/badge/CUDA-ecfdf5?style=flat-square&logo=nvidia&logoColor=16a34a) ![Jetson Orin](https://img.shields.io/badge/Jetson_Orin_Nano-ecfdf5?style=flat-square&logo=nvidia&logoColor=16a34a) ![vLLM / llama.cpp](https://img.shields.io/badge/vLLM_%2F_llama.cpp-ecfdf5?style=flat-square&labelColor=ecfdf5) ![POSIX SHM](https://img.shields.io/badge/POSIX_SHM-ecfdf5?style=flat-square&labelColor=ecfdf5) |

---

### Connect

Feel free to reach out for research collaboration or robotics planning, control, and simulation internship opportunities:

<p>
  <a href="mailto:xiaobo_zhang7319@163.com"><img src="https://img.shields.io/badge/Email-xiaobo__zhang7319%40163.com-e8f1fb?style=flat-square&logo=maildotru&logoColor=0284c7&labelColor=dbeafe" alt="Email" /></a>
  <a href="https://github.com/kellyrest"><img src="https://img.shields.io/badge/GitHub-@kellyrest-e8f1fb?style=flat-square&logo=github&logoColor=0f172a&labelColor=dbeafe" alt="GitHub" /></a>
</p>
