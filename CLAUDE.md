# CLAUDE.md

## What this is

SLAMSpoof (Nagata et al., ICRA 2025, arXiv 2502.13641): how sensitive LiDAR SLAM is to falsified points. Python
scripts for ROS 1 Noetic that (1) score each scan with the frame-wise Scan Matching Vulnerability Score (SMVS, from
GICP Hessians of `small_gicp`) and (2) edit a recorded bag offline (points of a sector replaced by noise, or by a
wall), so that a SLAM system can be run on the edited recording and its error measured with evo. The SLAM systems
(A-LOAM, KISS-ICP, hdl_localization) are external.

## Layout

- `scripts/SpoofingSimulation.py` - node: point cloud + odometry in, SMVS and direction CSV out (no editing, despite the name).
- `scripts/registration_separated.py` - point-wise SMVS (Algorithm 1 of the paper); `scripts/functions/calc_smvs.py` - sectors, frame-wise SMVS.
- `scripts/spoofing_editer_imu.py` - offline bag editor driven by `config.json`; `scripts/functions/spoofing_sim.py` - its point-cloud functions.
- `scripts/odom_node.py` - odometry to a TUM file; `scripts/visualize.py` - SMVS plot.
- `launch/run_slam_loam.launch` (scoring + A-LOAM), `rosbag_editer.launch`, `visualizer.launch`.

## Known traps

- The package is called `slamspoof_icra` in `package.xml`, but the launch files use `slamspoof` (and one uses both); the scripts are not executable.
- `spoofing_editer_imu.py` reads the benign trajectory from a fixed path in the author's home directory.
- The `simulator` section of `config.json` is never read: `spoofing_sim.py` takes ROS parameters nobody sets, so its defaults apply.
- `spoofing_sim.py` works in -180..180 deg but wraps at 0/360: a sector whose lower limit is negative selects no points.

## Docker (replication)

- `Dockerfile` - Noetic, A-LOAM (pinned), small-gicp 1.0.0, kiss-icp 0.4.0, rosbags 0.9.23. CPU only.
- `docker/fetch_data.sh` - the authors' example bag. `docker/run_demo.sh` - default command (settings in its header).
- `docker/prepare.py` - KISS-ICP trajectory, SMVS of every scan, placements per SMVS bin of Table I.
- `docker/simulate.py` - edits the recorded clouds with the released functions, runs KISS-ICP or A-LOAM (lockstep), writes the APE.
- `docker/report.py` - APE per bin next to Table I and the verdict. `docker/common.py` - shared functions.
