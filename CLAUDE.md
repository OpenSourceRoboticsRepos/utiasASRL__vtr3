# VT&R3: radar teach and repeat (RT&R) replication

Upstream: C++ / ROS 2 Humble. Paper: "Radar Teach and Repeat: Architecture and Initial Field
Testing" (ICRA 2025). Upstream files are unchanged; everything added is in `docker/`.

## Run

    docker build -t vtr3-radar-demo -f docker/Dockerfile.demo docker
    docker run --rm -v vtr3_data:/data vtr3-radar-demo

No GPU. The build compiles VT&R3 (17 min with 2 jobs, `--build-arg NUM_JOBS=`). The run downloads two
FoMo sessions (1.8 GB, public bucket), teaches on one, repeats on the other (about 4 min each)
and compares the lateral offset of VT&R3 with GNSS. All four repeats of the replication (4.5 GB):

    docker run --rm -v vtr3_data:/data -e REPEATS="2025-08-20/red_2025-08-20-10-42 \
      2025-11-03/red_2025-11-03-18-30 2025-10-14/red_2025-10-14-11-41 \
      2025-06-26/red_2025-06-26-10-31" vtr3-radar-demo

`CONFIG=/opt/vtr3/repository.yaml` uses the settings of this repository instead of those of
fomo_rtr_wrapper. The exit code is 1 when the criterion is not met with the published ground truth
(expected, see below).

## Things to know

- `VTR_PIPELINE=RADAR` compiles only the radar pipeline. `gpusurf` gets a `COLCON_IGNORE` (vision only).
- `traj_qc_diag` of the ICP odometry must have 3 elements at this commit. The files
  `config/navtech_warthog_default.yaml` and that of fomo_rtr_wrapper have 6, and the node aborts at start.
  `docker/demo/make_config.py` keeps x, y and yaw.
- `docker/demo/replay.py` is a lock-step player: it waits for the odometry, so a slow computer drops nothing.
- The GNSS frames of the FoMo sessions are shifted against each other by 0.3 to 2 m.
  `docker/demo/gnss_frame_check.py` measures the shift with the lidar; results in `gnss_frames.json`.
- The repeats are recorded manual drives: localization is tested, the controller (MPC) is not.
- `-march=native` is set upstream: build the image on the kind of CPU that runs it.
