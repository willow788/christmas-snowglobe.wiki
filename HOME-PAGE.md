
Christmas Snow Globe Simulator

Welcome to the Christmas Snow Globe Simulator Wiki.

This project is an interactive, animated Christmas-themed snow globe built using Python and Matplotlib. It combines procedural graphics, animation, and user interaction to create a cozy desktop visual experience.

The goal of this project is not just visual appeal, but also to demonstrate how animation loops, event handling, and state management can be implemented using standard Python libraries without relying on external game engines or graphics frameworks.

Overview

The application opens a window displaying a winter scene with continuous snowfall, a decorated Christmas tree, and dynamic visual effects. Users can interact with the scene in real time by adjusting snowfall speed, shaking the snow globe, and toggling between day and night modes.

All visuals are generated procedurally. No images, sprites, or pre-rendered assets are used.

Key Features

Animated snowfall with individual snowflake speeds

Snow accumulation at the ground

Gently swaying, multi-layer Christmas tree

Twinkling and pulsing tree lights

Festive greeting text with glow effect

Day and night background modes

Mouse interaction to shake the snow globe

Slider control for snowfall speed

How It Works (High Level)

The project uses Matplotlib’s animation framework to repeatedly update and redraw the scene.

Snowflakes are represented as points whose positions update every frame

When snowflakes reach the ground, they contribute to a growing snow pile

Tree sway and light pulsing are driven by sinusoidal functions

Mouse and keyboard events modify global state variables in real time

A slider widget controls snowfall speed dynamically

All updates are handled inside a single animation loop, making the application responsive and efficient.

Who This Project Is For

Students learning animation or visualization in Python

Developers exploring interactive graphics without game engines

Anyone interested in creative coding or procedural visuals

Portfolio projects demonstrating more than static scripts

Getting Started

To run the project locally:

Install dependencies
pip install numpy matplotlib

Run the application
python christmas_snowglobe.py

The application window will open immediately.

Navigation

Use the other Wiki pages to learn more:

Architecture: Detailed breakdown of the code structure

Controls: Explanation of all user interactions

Code Walkthrough: High-level explanation of major components

Extensions: Ideas and guidance for expanding the project

This Wiki is intended to evolve alongside the project as new features or improvements are added.