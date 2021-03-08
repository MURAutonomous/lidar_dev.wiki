## Introduction

When the LiDAR is mounted on a car or robot. There may be close-by obstacles near the LiDAR sensor. Therefore, it is desirable to remove these nearby points before they are passed into the point cloud processing pipeline.

The chosen method is to apply `CropBox` filter which define the approximate box volume of the robot/chassis. An over-approximation would be preferred as this would cover for the measurement noise of the LiDAR sensor readings.

## Parameters Setup

![lidar_crop](https://i.imgur.com/0IR1Cyj.png)

The crop box volume is defined in terms of the `os1_sensor` frame. The diagram illustrates how the box volume is defined for `x` and `y` parameters. The `z` parameters correspond to the height of the agent.

A possible set of values are shown below.

```
minX: -3.0
maxX: -0.5
minY: -1.0
maxY:  1.0
minZ: -2.0
maxZ:  2.0
```

These values are set in the `carcrop_params.yaml` file.