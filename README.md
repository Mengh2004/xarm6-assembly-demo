# 基于多模态感知的机械臂智能轴孔装配系统设计研究

<p align="center">
  <img src="assets/real_flat_3x.gif" width="320" alt="平放 3× 加速" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/real_tilted_2x.gif" width="320" alt="斜放 2× 加速" />
</p>

<p align="center"><b>平放 · 3× 加速</b>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<b>斜放 · 2× 加速</b></p>

# 基于课程强化学习与变刚度导纳控制的机械臂柔顺轴孔装配研究

| 随机姿态 ±5° · 间隙 2 mm | 随机姿态 ±10° · 间隙 2 mm | 随机姿态 ±10° · 间隙 1 mm |
| :---: | :---: | :---: |
| <img src="assets/sac_5deg_2mm.gif" width="320" alt="随机姿态 ±5° 间隙 2 mm" /> | <img src="assets/sac_10deg_2mm.gif" width="320" alt="随机姿态 ±10° 间隙 2 mm" /> | <img src="assets/sac_10deg_1mm.gif" width="320" alt="随机姿态 ±10° 间隙 1 mm" /> |

# 非线性非高斯系统中基于最大相关熵的 IMM-UKF 方法（IEEE ICIA）

二维目标跟踪问题：目标依次经历匀速直线（CV，0–350 s）→ 协调转弯（CT，350–650 s）→ 匀速直线（CV，650–1000 s），对比 IMM-UKF、IMM-IUKF、IMM-HUKF 与 IMM-MCUKF 的位置及速度 RMSE。

<p align="center">
  <img src="assets/mcukf_tracking_scene.svg" width="520" alt="二维目标跟踪问题示意图" />
</p>

### Case 1：高斯噪声（v₁(k) ~ N(0, 100)，v₂(k) ~ N(0, 1e-4)）

| 位置 RMSE | 速度 RMSE |
| :---: | :---: |
| <img src="assets/mcukf_case1_pos.svg" width="440" alt="Case 1 位置 RMSE" /> | <img src="assets/mcukf_case1_vel.svg" width="440" alt="Case 1 速度 RMSE" /> |

### Case 2：厚尾噪声（v₁(k) ~ 0.9N(0, 0.25) + 0.1N(0, 400)，v₂(k) ~ 0.9N(0, 1e-4) + 0.1N(0, 1e-2)）

| 位置 RMSE | 速度 RMSE |
| :---: | :---: |
| <img src="assets/mcukf_case2_pos.svg" width="440" alt="Case 2 位置 RMSE" /> | <img src="assets/mcukf_case2_vel.svg" width="440" alt="Case 2 速度 RMSE" /> |

### Case 3：野值干扰（Δz = [100, -0.1]ᵀ）

| 位置 RMSE | 速度 RMSE |
| :---: | :---: |
| <img src="assets/mcukf_case3_pos.svg" width="440" alt="Case 3 位置 RMSE" /> | <img src="assets/mcukf_case3_vel.svg" width="440" alt="Case 3 速度 RMSE" /> |

### 不同核宽 σ 的影响对比（厚尾噪声，σ = 6.3, 7, 8, 10, 20）

| 位置 RMSE | 速度 RMSE |
| :---: | :---: |
| <img src="assets/mcukf_sigma_pos.svg" width="440" alt="不同 σ 位置 RMSE" /> | <img src="assets/mcukf_sigma_vel.svg" width="440" alt="不同 σ 速度 RMSE" /> |
