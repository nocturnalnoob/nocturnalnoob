<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F2E,100:1B4965&height=170&section=header&text=Aryan%20Rajesh&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Robot%20Perception%20%C2%B7%203D%20Vision%20%C2%B7%20Autonomous%20Navigation&descSize=16&descAlignY=58" width="100%" alt="Aryan Rajesh"/>

<a href="https://github.com/nocturnalnoob"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1400&color=4A8BB5&center=true&vCenter=true&width=640&lines=AI+Engineer+(Computer+Vision)+%40+Infilect;Ex-Research+Intern+%40+National+Taiwan+University;Building+a+tracked+robot+with+ROS+2+%2B+Isaac+Sim;IEEE+ICCAMS+2025+Best+Paper+(AI+%26+Robotics)" alt="typing summary"/></a>

<a href="https://www.linkedin.com/in/aryan-r-b8a807258/"><img src="https://img.shields.io/badge/LinkedIn-Aryan%20Rajesh-1B4965?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://doi.org/10.1109/ICCAMS65118.2025.11234462"><img src="https://img.shields.io/badge/IEEE-Best%20Paper%202025-1B4965?style=flat-square&logo=ieee&logoColor=white" alt="IEEE paper"/></a>
<img src="https://img.shields.io/badge/Based%20in-Bengaluru%2C%20India-1B4965?style=flat-square" alt="Bengaluru"/>

</div>

### 👋 About me

I build perception systems that let machines understand 3D space: on **phones** at work, and on **robots** in my own projects.

- 🔭 **Now:** on-device computer vision at **Infilect**: image matching, fine-grained recognition and AR-based de-duplication running on Android in under 100 ms.
- 🍅 **Before:** research intern at **National Taiwan University** (Biomechatronics, Prof. Ping-Lang Yen, TEEP scholarship). Multi-view RGB-D reconstruction and 6D pose estimation for a tomato-harvesting robot. This became my first-author **IEEE ICCAMS 2025 Best Paper**.
- 🤖 **Building:** a skid-steer tracked robot (Jetson Orin Nano + STM32), developed sim-first in an Isaac Sim digital twin.
- 🎯 **Interested in:** SLAM and sensor fusion, uncertainty-aware depth, and robots that know when *not* to trust what they see.

### 📊 Selected results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg">
  <img src="assets/results-light.svg" width="100%" alt="219 to 16 cm pose error after UKF fusion (simulation); 1.96 to 1.09 m median 3D centre error on KITTI; under 100 ms on-device image matching; IEEE ICCAMS 2025 Best Paper">
</picture>

### 🎬 See it working

<p align="center">
  <img src="assets/sim-warehouse.gif" width="100%" alt="Tracked robot following a language navigation task in a simulated warehouse: third-person view and robot camera"/>
  <br><sub><b>Tracked robot (simulation):</b> language-commanded navigation · third-person view + robot camera</sub>
</p>

<p align="center">
  <img src="assets/frustum-tracking.gif" height="250" alt="FrustumFusion3D tracking objects on KITTI with 3D boxes in camera and bird's-eye view"/>
  &nbsp;
  <img src="assets/frustum-pipeline.gif" height="250" alt="FrustumFusion3D pipeline stages: camera, LiDAR projection, 2D detection, fused 3D boxes, bird's-eye view"/>
  <br><sub><b>FrustumFusion3D on KITTI:</b> 3D tracking in camera + BEV · camera → LiDAR → 2D det → 3D boxes</sub>
</p>

<p align="center">
  <img src="assets/rviz-lidar.gif" height="180" alt="Tracked robot in RViz with its 2D LiDAR scan, TF frames and odometry, in simulation"/>
  &nbsp;
  <img src="assets/ros2_3dcv-demo.gif" height="180" alt="ros2_3dcv course app: module list, rclpy exercise, auto-graded run with a 3D point-cloud visualization"/>
  <br><sub><b>Left:</b> tracked robot in RViz, LiDAR scan + TF (simulation) · <b>Right:</b> ros2_3dcv, an auto-graded ROS 2 exercise</sub>
</p>

### 🛠️ Featured work

<table>
<tr>
<td width="50%" valign="top">

**🛰️ [FrustumFusion3D](https://github.com/nocturnalnoob/lidar-rgb-frustum-fusion)**<br>
Camera–LiDAR 3D detection and tracking on KITTI: frustum association, RANSAC ground removal, DBSCAN, a Frustum PointNet head and SORT tracking, packaged in Docker.<br>
`PointNet` `KITTI` `Kalman/SORT` `Docker`

</td>
<td width="50%" valign="top">

**🎓 [ros2_3dcv](https://github.com/nocturnalnoob/ros2_3dcv)**<br>
An interactive course for learning 3D computer vision through ROS 2: 14 modules, an in-browser rclpy editor and auto-grading in a sandboxed ROS 2 container.<br>
`ROS 2` `FastAPI` `React` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**⚡ [xfeat_lightglue_onnx](https://github.com/nocturnalnoob/xfeat_lightglue_onnx)**<br>
Running XFeat + LightGlue image matching at the edge with ONNX Runtime.<br>
`XFeat` `LightGlue` `ONNX Runtime`

</td>
<td width="50%" valign="top">

**🤖 Tracked robot** <sub>(in progress)</sub><br>
UKF fusion of wheel odometry and IMU, SLAM Toolbox, Nav2 with MPPI, and a small VLM that may only pick goals Nav2 has already checked are reachable.<br>
`ROS 2 Humble` `Isaac Sim` `Nav2` `Jetson`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📱 Robot teleoperation & live-vision app** <sub>(Kotlin)</sub><br>
A native Android app for driving the tracked robot over ROS 2 (rosbridge). It shows live video with on-phone detection boxes and track IDs, SLAM maps, live LiDAR with Nav2 goals, and voice commands that are only sent after safety checks.<br>
`Kotlin` `Jetpack Compose` `Coroutines` `ROS 2`

</td>
<td width="50%" valign="top">

**🛣️ [Road damage detection](https://github.com/nocturnalnoob/android_app)**<br>
An Android camera app that sends photos to a [Flask server](https://github.com/nocturnalnoob/adb_app_flask_Server) running a YOLO12 model and shows the damage it detects, with boxes, labels and a results history.<br>
`YOLO12` `Android` `Flask`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**🧍 Pose-based crowd anomaly detection**<br>
Unsupervised anomaly detection on skeletal pose instead of pixels: YOLO-Pose keypoint tracks feed a temporal autoencoder trained only on normal crowd motion. This makes it more robust to occlusion and appearance changes than pixel-based baselines.<br>
`YOLO-Pose` `Temporal autoencoder` `Human motion`

</td>
</tr>
</table>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="100%" alt="Autonomy stack: sensors, state estimation, planning, safety layer, motors">
</picture>

### 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,opencv,ros,cpp,docker,linux,bash,git&perline=9" alt="Python, PyTorch, OpenCV, ROS, C++, Docker, Linux, Bash, Git"/><br>
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,java,fastapi,gcp,mysql,mongodb,arduino,raspberrypi&perline=9" alt="Kotlin, Android Studio, Java, FastAPI, GCP, MySQL, MongoDB, Arduino, Raspberry Pi"/>
</p>

<p align="center"><b>Also:</b> Nav2 · SLAM Toolbox · Isaac Sim · Gazebo · Open3D · PCL · ONNX Runtime · TensorRT · Jetson · llama.cpp · Ultralytics YOLO</p>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1B4965,100:0B1F2E&height=90&section=footer" width="100%" alt=""/>
</div>
