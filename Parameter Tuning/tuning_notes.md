# Lucas-Kanade Parameter Tuning and Speed Report

# Objective:

The goal was to find which Lucas-Kanade settings worked best for tracking while maintaining good FPS.

Testing method:

I used Tashvi's tracking code and added a timer and frame counter to measure the duration and average FPS. I used my laptop webcam and a bottle to test slow and fast camera movements.

# Parameters tested:

Test A: winSize (15,15), maxLevel 1, iterations 15, epsilon 0.08

Test B: winSize (31,31), maxLevel 2, iterations 15, epsilon 0.08

Test C: winSize (31,31), maxLevel 3, iterations 15, epsilon 0.08

Test D: winSize (15,15), maxLevel 4, iterations 10, epsilon 0.03

Test E: winSize (15,15), maxLevel 4, iterations 15, epsilon 0.08

# Initial results:

A: Slow worked for 22 seconds. Fast lost tracking after 5-14 seconds.

B: Slow worked for 22 seconds. Fast lasted 22 seconds but drifted from the bottle to my nose.

C: Slow lost tracking after 20-22 seconds. Fast lost tracking after 12 seconds.

D: Slow worked for 22 seconds. Fast lost tracking after 16 seconds.

E: Slow worked for 22 seconds. Fast lost tracking after 13 seconds.

# FPS retest results:

Test B:

Slow: 19.78 seconds, 29.78 FPS

Fast: 37.75 seconds, 29.98 FPS

Test D:

Slow: 54.93 seconds, 29.96 FPS

Fast: 7 seconds, 29.78 FPS

Test E:

Slow: 33.32 seconds, 29.95 FPS

Fast: 27.78 seconds, 29.91 FPS

# Final recommendation:

I chose Test E because it worked well for both slow and fast movements while maintaining around 30 FPS. Test B lasted longer during fast movement but had noticeable drift in the initial test. Test D worked really well for slow movement but struggled with fast movement.

# Recommended settings:

winSize = (15,15)

maxLevel = 4

Iterations = 15

Epsilon = 0.08

These tests were done on my laptop. The movement speed was not exactly the same every time. FPS was only measured for B, D and E. The code only tracked one point, so I observed tracking loss and drift instead of measuring multiple-point retention.
