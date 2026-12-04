# GMR 使用说明（精简版）

这是 G1/H2 motion retarget 中文使用说明。GMR 使用 MuJoCo + mink 将 SMPL-X、BVH、GVHMR、Xsens、OptiTrack 等人体动作转换为机器人动作 `.pkl`。生成结果可继续交给 `whole_body_tracking`、`AMP_mjlab` 或 `RoboJuDo`。

## 本次整理版说明

GitHub 仓库：[P1terQ/GMR](https://github.com/P1terQ/GMR)

本仓库用于 G1/H2 motion retarget。整理版保留 G1/H2 代码和必要机器人资源，不包含 SMPL-X body model。处理 SMPL-X、AMASS 或 GVHMR 时，需要按下文说明自行准备对应 body model。生成的 `.pkl` 通常作为 `whole_body_tracking`、`AMP_mjlab` 或 `RoboJuDo` 的上游动作数据。

推荐入口是 `scripts/`，首次使用建议先运行一个动作的重定向和可视化，再批量生成训练数据。

GMR（General Motion Retargeting）把人体动作重定向到不同的人形机器人上。这个仓库最常用的功能是：

1. 读取人体动作数据，例如 SMPL-X/AMASS、GVHMR、BVH、Xsens、OptiTrack。
2. 通过 MuJoCo + mink 做 IK 重定向。
3. 输出机器人动作 `.pkl`，可用于可视化、录视频或后续训练/模仿学习。

项目入口基本都在 `scripts/`，核心代码在 `general_motion_retargeting/`。

## 安装

建议使用 Python 3.10：

```bash
conda create -n gmr python=3.10 -y
conda activate gmr
pip install -e .
```

如果 MuJoCo 渲染报 `libstdc++` 相关错误，可再装：

```bash
conda install -c conda-forge libstdcxx-ng -y
```

## 准备 SMPL-X 模型

如果要处理 SMPL-X、AMASS 或 GVHMR 数据，需要从 SMPL-X 官网下载 body models，并放到：

```text
assets/body_models/smplx/
  SMPLX_NEUTRAL.pkl
  SMPLX_FEMALE.pkl
  SMPLX_MALE.pkl
```

如果安装的 `smplx` 包默认找 `.npz`，而你下载的是 `.pkl`，需要把环境里的 `smplx/body_models.py` 中默认 `ext` 从 `npz` 改成 `pkl`。

## 支持的机器人名称

命令里的 `--robot` 使用下面这些字符串：

```text
unitree_g1
unitree_g1_with_hands
unitree_h1
unitree_h1_2
unitree_h2
booster_t1
booster_t1_29dof
stanford_toddy
fourier_n1
engineai_pm01
kuavo_s45
hightorque_hi
galaxea_r1pro
berkeley_humanoid_lite
booster_k1
pnd_adam_lite
tienkung
pal_talos
fourier_gr3
```

不是每种输入格式都支持所有机器人。当前实际配置见 `general_motion_retargeting/params.py` 的 `IK_CONFIG_DICT`。

## 最常用：SMPL-X/AMASS 到机器人

单个动作文件，打开 MuJoCo 窗口并保存结果：

```bash
python scripts/smplx_to_robot.py \
  --smplx_file /path/to/motion.npz \
  --robot unitree_g1 \
  --save_path retargeting_data/unitree_g1/motion.pkl \
  --rate_limit
```

批量转换一个文件夹：

```bash
python scripts/smplx_to_robot_dataset.py \
  --src_folder /path/to/smplx_folder \
  --tgt_folder retargeting_data/unitree_g1 \
  --robot unitree_g1 \
  --num_cpus 4
```

批处理默认不弹可视化窗口，适合生成训练数据。加 `--override` 会覆盖已有 `.pkl`。

## BVH 到机器人

LAFAN1 或 Nokov 单文件：

```bash
python scripts/bvh_to_robot.py \
  --bvh_file /path/to/motion.bvh \
  --format lafan1 \
  --robot unitree_g1 \
  --save_path retargeting_data/unitree_g1/motion.pkl \
  --rate_limit
```

`--format` 可选：

```text
lafan1
nokov
```

LAFAN1 批量转换：

```bash
python scripts/bvh_to_robot_dataset.py \
  --src_folder /path/to/lafan1_bvh_folder \
  --tgt_folder retargeting_data/unitree_g1_lafan1 \
  --robot unitree_g1
```

## Xsens BVH 到机器人

Xsens 离线 BVH 建议使用 3D Studio Max 格式导出。

第一次处理前，先用工具生成/调整 `offsets.json`：

```bash
pip install PyQt6 PyQt6-Qt6 PyQt6-sip

python general_motion_retargeting/utils/xsens_vendor/mujoco_xsens_bvh_view.py \
  --bvh_file /path/to/xsens.bvh \
  --scale 0.01 \
  --reset_to_zero
```

然后重定向：

```bash
python scripts/xsens_bvh_to_robot.py \
  --bvh_file /path/to/xsens.bvh \
  --robot unitree_h1_2 \
  --save_path retargeting_data/unitree_h1_2/xsens.pkl \
  --scale 0.01 \
  --reset_to_zero \
  --bvh_format 3DSM
```

常用参数：

```text
--scale          位移单位缩放，例如厘米数据通常用 0.01
--start/--end    只处理部分帧
--reset_to_zero  把初始位移和 Z 轴朝向归零
```

## GVHMR 视频结果到机器人

先在 GVHMR 仓库中从单目视频提取人体姿态，得到类似：

```text
GVHMR/outputs/demo/<name>/hmr4d_results.pt
```

再用 GMR 转成机器人动作：

```bash
python scripts/gvhmr_to_robot.py \
  --gvhmr_pred_file /path/to/hmr4d_results.pt \
  --robot unitree_g1 \
  --save_path retargeting_data/unitree_g1/gvhmr.pkl \
  --rate_limit
```

## OptiTrack/FBX 到机器人

离线 FBX 需要先用第三方 FBX importer 把 `.fbx` 转成人体 motion `.pkl`，然后运行：

```bash
python scripts/fbx_offline_to_robot.py \
  --motion_file /path/to/optitrack_motion.pkl \
  --robot unitree_g1 \
  --save_path retargeting_data/unitree_g1/optitrack.pkl \
  --rate_limit
```

在线 OptiTrack 需要 Motive/NatNet 网络流：

```bash
python scripts/optitrack_to_robot.py \
  --server_ip <motive_server_ip> \
  --client_ip <this_machine_ip> \
  --use_multicast False \
  --robot unitree_g1
```

## Xsens MVN 在线流

需要先安装 `xsens_mvn_robot_python`，并在 Xsens MVN 中开启 Network Streamer，只勾选 Position + Orientation (Quaternion)。

```bash
python scripts/xsens_live_streaming.py \
  --port 9763 \
  --robot unitree_g1 \
  --human_height 1.75 \
  --save_dir retargeting_data/xsens_live
```

按 `Ctrl+C` 结束。设置 `--save_dir` 后会保存本次直播重定向结果。

## 可视化已经保存的机器人动作

单个 `.pkl`：

```bash
python scripts/vis_robot_motion.py \
  --robot unitree_g1 \
  --robot_motion_path retargeting_data/unitree_g1/motion.pkl
```

文件夹：

```bash
python scripts/vis_robot_motion_dataset.py \
  --robot unitree_g1 \
  --robot_motion_folder retargeting_data/unitree_g1
```

文件夹可视化快捷键：

```text
[       上一个动作
]       下一个动作
space   暂停/继续
```

录视频：

```bash
python scripts/vis_robot_motion.py \
  --robot unitree_g1 \
  --robot_motion_path retargeting_data/unitree_g1/motion.pkl \
  --record_video \
  --video_path videos/motion.mp4
```

## 输出 `.pkl` 格式

GMR 保存的机器人动作是一个 pickle dict：

```python
{
    "fps": float_or_int,
    "root_pos": np.ndarray,      # shape: [T, 3]
    "root_rot": np.ndarray,      # shape: [T, 4], xyzw 顺序
    "dof_pos": np.ndarray,       # shape: [T, num_dofs]
    "local_body_pos": np.ndarray | None,
    "link_body_list": list[str] | None,
}
```

注意：

- 保存文件里的 `root_rot` 是 `xyzw`。
- MuJoCo 内部使用 `wxyz`，`load_robot_motion()` 会自动转换。
- 单文件转换脚本通常不计算 `local_body_pos`，批量转换脚本会额外做 FK 并保存该字段，更适合直接作为训练数据。

## 转成 CSV

如果要给 beyondmimic 等工具使用，可以把一个文件夹里的 GMR `.pkl` 转成 CSV：

```bash
python scripts/batch_gmr_pkl_to_csv.py \
  --folder retargeting_data/unitree_g1
```

输出会写到：

```text
retargeting_data/unitree_g1/csv/
```

## 代码里怎么直接调用

最小示例：

```python
from general_motion_retargeting import GeneralMotionRetargeting

retargeter = GeneralMotionRetargeting(
    src_human="smplx",
    tgt_robot="unitree_g1",
    actual_human_height=1.75,
)

# human_frame 是 dict:
# {
#   "pelvis": (position_xyz, quaternion_wxyz),
#   ...
# }
qpos = retargeter.retarget(human_frame)
root_pos = qpos[:3]
root_rot_wxyz = qpos[3:7]
dof_pos = qpos[7:]
```

`src_human` 必须和配置表匹配，常见值：

```text
smplx
bvh_lafan1
bvh_nokov
bvh_xsens
fbx
fbx_offline
xsens_mvn
xrobot
```

## IK 配置

每个输入格式和机器人组合都有一个 JSON 配置，位置在：

```text
general_motion_retargeting/ik_configs/
```

配置入口在：

```text
general_motion_retargeting/params.py
```

如果要支持新机器人或新数据格式，通常需要：

1. 把机器人 MuJoCo XML/URDF 和 mesh 放进 `assets/`。
2. 在 `ROBOT_XML_DICT`、`ROBOT_BASE_DICT`、`VIEWER_CAM_DISTANCE_DICT` 注册机器人。
3. 新建对应的 IK JSON。
4. 在 `IK_CONFIG_DICT` 中注册 `src_human -> robot -> json`。

`DOC.md` 里有 IK JSON 字段说明。

## 常见问题

- `KeyError` 出现在 `IK_CONFIG_DICT`：说明这个输入格式和机器人组合还没有 IK 配置。
- `KeyError` 出现在 `ROBOT_XML_DICT`：说明机器人还没有在 `params.py` 注册。
- MuJoCo 窗口打不开：先确认当前机器有图形环境；服务器上可能需要 EGL/虚拟显示等额外配置。
- SMPL-X 读取失败：检查 body model 路径、`gender` 字段，以及 `.pkl/.npz` 后缀是否和 `smplx` 包配置一致。
- Xsens BVH 姿态不对：先运行 `mujoco_xsens_bvh_view.py` 调整并生成 `offsets.json`。

## 原项目资料

- Project: https://github.com/YanjieZe/GMR
- Paper: https://arxiv.org/abs/2510.02252
- TWIST: https://arxiv.org/abs/2505.02833
- License: MIT

如果使用本仓库，请引用原项目论文和仓库。


# h2 retarget

  python scripts/smplx_to_robot.py \
    --smplx_file /path/to/motion.npz \
    --robot unitree_h2 \
    --save_path retargeting_data/unitree_h2/motion.pkl \
    --rate_limit

  LAFAN1 BVH：

  python scripts/bvh_to_robot.py \
    --bvh_file /path/to/motion.bvh \
    --format lafan1 \
    --robot unitree_h2 \
    --save_path retargeting_data/unitree_h2_lafan1/motion.pkl \
    --rate_limit
