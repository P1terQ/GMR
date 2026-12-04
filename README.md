# GMR

GMR（General Motion Retargeting）用于将人体动作重定向到 Unitree G1/H2 等人形机器人。

GitHub：[P1terQ/GMR](https://github.com/P1terQ/GMR)

## 运行环境

- Linux
- Python 3.10
- MuJoCo
- mink IK

## 支持输入

- SMPL-X / AMASS
- BVH / LAFAN1
- GVHMR
- Xsens
- OptiTrack / FBX

## 输出

GMR 输出机器人动作 `.pkl`，常见字段包括 root position、root quaternion、DoF position 和 fps。输出可以继续用于 `whole_body_tracking`、`AMP_mjlab` 或 `RoboJuDo`。

## 主要入口

```text
scripts/smplx_to_robot.py
scripts/bvh_to_robot.py
scripts/gvhmr_to_robot.py
scripts/fbx_offline_to_robot.py
scripts/vis_robot_motion.py
general_motion_retargeting/
```

SMPL-X、AMASS 或 GVHMR 输入需要单独准备对应 body model。详细命令见本 README 后续章节。
