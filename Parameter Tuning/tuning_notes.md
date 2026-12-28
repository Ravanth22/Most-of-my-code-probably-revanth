# Lucas-Kanade Parameter Tuning and Speed Report

## Objective

The goal of this task was to test different Lucas-Kanade parameters and find which settings provide the best balance between tracking accuracy, stability, and FPS for the drone camera.

## Testing Method

I used Tashvi's optical flow tracking code (parameter_tuning.py) but also I added a timer and frame counter to measure average FPS and tracking duration. I used my laptop webcam and a bottle as the tracking target. I tested different window sizes, max levels/pyramid levels, and termination criteria with both slow and fast camera movements.

## Parameter Configurations

| Test | winSize | maxLevel | Iterations | Epsilon |
|---|---|---|---|---|
| A | (15,15) | 1 | 15 | 0.08 |
| B | (31,31) | 2 | 15 | 0.08 |
| C | (31,31) | 3 | 15 | 0.08 |
| D | (15,15) | 4 | 10 | 0.03 |
| E | (15,15) | 4 | 15 | 0.08 |

## Initial Tracking Results

| Test | Slow Movement | Fast Movement |
|---|---|---|
| A | Stable for 22 seconds | Lost tracking after 5–14 seconds |
| B | Stable for 22 seconds | Lasted
