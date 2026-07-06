# dual-axis-solar-tracker
Dual-Axis Solar Tracking System
A dual-axis solar tracking system that automatically adjusts a solar panel's orientation using two stepper motors, based on real-time sensor feedback, to maximize sunlight exposure throughout the day.
How it works:
Four analog sensors (forward/reverse pairs for each axis) detect the direction of the sun. Based on sensor thresholds, two stepper motors rotate the panel in 30° increments per axis (horizontal and vertical), tracking the sun's position from a home angle of 180°, ranging between -60° and 360°.
Tech stack:
Microcontroller: ESP32
Actuators: 2x Stepper motors (STEP/DIR driven)
Sensors: 4x analog sensors for dual-axis position feedback
Communication: Serial monitor for real-time angle logging
