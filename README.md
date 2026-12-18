# Archie Lai

Electrical Engineering and Automation undergraduate · Robotics & 3D perception

[Email · Archie_Lai@163.com](mailto:Archie_Lai@163.com)

I’m interested in how robots respond when the world changes mid-task. What should a rover do when its planned route is blocked? How can a drone stay on course in a gust of wind?

## Robotics projects

### Indoor drone navigation under wind disturbances

**Team captain · 自由之翼 · National First Prize, RAICOM 2026**

I led our team in an indoor flight challenge with obstacles and wind disturbances. Our drone had to navigate a sequence of waypoints, bringing perception, path planning and flight control together on a single platform.

### Grid navigation for a mobile robot

**Team member · National First Prize, CRAIC 2026**

I competed on a three-person autonomous navigation team. Our navigation simulator represents the course as a 9 × 9 grid. One case I find interesting is a blocked passage between two cells that are both still reachable. Closing only that edge lets A* find a detour without discarding either cell.

## A question I’m exploring

**How close can clutter get to a car before a 3D segmentation algorithm starts treating it as part of the vehicle?**

I’m interested in using simulated point clouds to isolate this failure mode. One experiment I’d like to run is to move an object closer to the car while keeping the camera poses fixed, then measure how many background points are classified as part of the car.

## Tools I use

- **Robotics and simulation** · ROS, Python, MATLAB, Simulink
- **Vision and point clouds** · YOLO, Open3D, NumPy
- **Industrial automation** · Siemens TIA Portal, S7-PLCSIM, WinCC

<details>
<summary>中文简介与竞赛经历</summary>

我是电气工程及其自动化专业本科生。我关注机器人在环境变化时如何调整动作，也喜欢用仿真把实机上遇到的问题拆开验证。

- **自主飞行** · 担任自由之翼队长，团队获 2026 睿抗机器人开发者大赛飞行具身协同挑战竞赛全国总决赛一等奖。
- **移动机器人** · 作为三人团队成员，获第二十八届中国机器人及人工智能大赛机器人任务挑战赛（自主巡航）全国总决赛一等奖。
- **三维感知** · 我想研究在相机视角不变时，杂物与车身的距离如何影响点云分割，尤其是哪些背景点会被误判为车身。

</details>
