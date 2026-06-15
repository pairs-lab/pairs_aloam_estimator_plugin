# pairs_aloam_estimator_plugin

A state-estimator plugin for the PAIRS UAV stack that turns ALOAM LiDAR-SLAM odometry into a state estimate the flight controller can use. It is loaded at runtime by the EstimationManager from `pairs_uav_managers`, so ALOAM can be selected as an estimator alongside the other estimators in the system.

## Contents

- `PairsUavStateEstimators_Aloam` — pluginlib plugin `aloam/AloamEstimatorPlugin` (`aloam::Aloam`), based on `pairs_uav_managers::StateEstimator`, declared in `estimator_plugins.xml`.
- `custom_configs/pairs_uav_managers.yaml` — manager config that registers and enables the ALOAM estimator.

## Install (ROS 1 Noetic)

```bash
sudo apt install ros-noetic-pairs-aloam-estimator-plugin
```

## Usage

This plugin is not launched on its own. The EstimationManager loads it when the ALOAM estimator is enabled; point the manager at the provided config, e.g.:

```bash
custom_config:=`rospack find pairs_aloam_estimator_plugin`/custom_configs/pairs_uav_managers.yaml
```

See [pairs_aloam_core](https://github.com/pairs-lab/pairs_aloam_core) for a complete simulation session that uses this plugin.
