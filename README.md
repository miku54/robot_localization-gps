# robot_localization-gps

一个用于室外移动机器人定位的ROS配置示例，使用 `robot_localization` 的两个 EKF 节点（里程计坐标系与地图坐标系）结合 IMU、轮式里程计与 GPS（通过 `navsat_transform_node`）实现融合定位。

### 功能特性
- **双 EKF**：`ekf_se_odom` 发布 `odom->base_link`（或 `odom_combined`）变换；`ekf_se_map` 发布 `map->odom` 以及 `/odometry/filtered_map`
- **GPS 融合**：`navsat_transform_node` 将 `sensor_msgs/NavSatFix` + `sensor_msgs/Imu` 与 `/odometry/filtered_map` 结合，产出 `/odometry/gps` 供地图级 EKF 融合
- **静态 TF**：通过 `static_transform_publisher` 提供 `base_footprint -> navsat_link` 的安装外参
- **参数化配置**：`params/ekf_params.yaml` 与 `params/navsat_params.yaml`

### 目录结构
- `localization_run.launch`：总启动文件
- `params/ekf_params.yaml`：两个 EKF 节点的参数（`ekf_se_odom`、`ekf_se_map`）
- `params/navsat_params.yaml`：`navsat_transform_node` 参数

### 依赖
- ROS（建议 Kinetic/Melodic/Noetic，需与 `robot_localization` 版本匹配）
- 包：`robot_localization`、`tf`（或 `tf2_ros` 的静态发布器替代）

### 快速开始
1. 将本包放入你的工作空间 `src` 下并编译：
   ```bash
   cd ~/catkin_ws
   catkin_make
   source devel/setup.bash
   ```
2. 运行启动文件：
   ```bash
   roslaunch outdoor_waypoint_nav localization_run.launch
   ```
   注意：`localization_run.launch` 中通过 `$(find outdoor_waypoint_nav)/params/...` 加载参数，请确保包名与此一致，或根据你本地包名修改该路径。

### 节点与话题
- **ekf_localization_node (ekf_se_odom)**
  - 订阅：`/odom`（轮式里程计），`/imu`
  - 发布：`/odometry/filtered`（默认），`/tf`（`odom_combined` -> `base_footprint`）
  - 关键参数：`two_d_mode: true`，`world_frame: odom_combined`
- **ekf_localization_node (ekf_se_map)**
  - 订阅：`/odom`，`/odometry/gps`，`/imu`
  - 发布：`/odometry/filtered_map`（通过 remap），`/tf`（`map` -> `odom_combined`）
  - 关键参数：`world_frame: map`
- **navsat_transform_node (navsat_transform)**
  - 订阅：`/gps/fix`、`/imu`、`/odometry/filtered_map`
  - 发布：`/odometry/gps`，可选发布 `/gps/filtered`（`publish_filtered_gps: true`）
  - 关键参数：`magnetic_declination_radians`、`yaw_offset`、`broadcast_utm_transform` 等
- **static_transform_publisher (base_to_gps)**
  - 发布 TF：`base_footprint -> navsat_link`，需根据传感器安装位置修改 `args`

### 参数说明（摘取关键项）
- `params/ekf_params.yaml`
  - `ekf_se_odom.two_d_mode: true`：在平面场景下关闭 z 与滚转/俯仰估计
  - `odom0: /odom` + `odom0_config`：选择性融合线速度与角速度
  - `imu0: /imu` + `imu0_config`：融合 IMU 的角速度、加速度与偏航
  - `publish_tf: true`、`map_frame/odom_frame/base_link_frame/world_frame`
  - `process_noise_covariance` 与 `initial_estimate_covariance`：过程噪声与初始协方差（按需调参）
  - 地图 EKF 额外：`odom1: /odometry/gps` + `odom1_config` 控制 GPS 位置融合（x/y）
- `params/navsat_params.yaml`
  - `frequency: 30`、`delay: 3.0`
  - `magnetic_declination_radians`：所在地磁偏角（弧度）
  - `yaw_offset`：IMU 航向与机器人几何朝向差值（弧度）
  - `zero_altitude: true`：将海拔归零到平均海平面
  - `broadcast_utm_transform`/`broadcast_cartesian_transform`
  - `publish_filtered_gps: true`：发布滤波后的 GPS 点

### TF 树关系（示意）
- `map` -> `odom_combined`（由 `ekf_se_map` 发布）
- `odom_combined` -> `base_footprint`（由 `ekf_se_odom` 发布）
- `base_footprint` -> `navsat_link`（静态外参）

### 常见改动
- 修改 `localization_run.launch` 中的包名或参数文件路径以匹配你的包结构
- 根据传感器安装，更新 `static_transform_publisher` 的 `args`（xyz rpy）
- 如果使用 `tf2_ros`，可替换为：
  ```bash
  rosrun tf2_ros static_transform_publisher 0 0 0 0 0 0 base_footprint navsat_link
  ```

### 调试与排错
- 检查话题：
  ```bash
  rostopic list
  rostopic echo /gps/fix
  rostopic echo /imu
  rostopic echo /odometry/filtered_map
  rostopic echo /odometry/gps
  ```
- 查看 TF：
  ```bash
  rosrun tf view_frames
  evince frames.pdf
  ```
- 典型问题：
  - 没有 `/odometry/gps`：确认 `navsat_transform_node` 是否收到 `/gps/fix`、`/imu` 与 `/odometry/filtered_map`（remap 已在 launch 中配置）
  - 姿态漂移或跳变：检查 `imu0_config`、磁偏角与 `yaw_offset` 设置是否正确
  - 坐标系不一致：核对 `map_frame`、`odom_frame`、`base_link_frame`、`world_frame` 与 TF 链

### 许可
遵循原仓库许可（如未声明，默认 MIT/Apache-2.0 以外请自行核对并更新）。
