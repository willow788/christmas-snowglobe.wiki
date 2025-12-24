 ### Architecture

This page describes the internal structure and design decisions of the Christmas Snow Globe Simulator.

The project is intentionally written as a single-file interactive application to keep it easy to understand, modify, and extend. Despite being compact, it follows clear separation of concerns between rendering, state, interaction, and animation logic.

---

High-Level Structure

The application is organized into the following logical sections:

1. Configuration and global state
2. Scene setup and static elements
3. Interactive elements and event handling
4. Animation loop and rendering updates

Each section is explained below.

---

Configuration and Global State

The configuration section defines constants such as scene dimensions, number of snowflakes, and color themes. These values control the overall scale and behavior of the simulation.

Global state variables are used to track:

* Whether the scene is in day or night mode
* The current shake intensity applied to snow
* Snow accumulation along the ground

These variables are intentionally global so they can be modified by both user interactions and the animation loop.

---

Scene Setup

The scene is rendered using Matplotlib’s figure and axes system.

* The figure represents the application window
* The axes act as the drawing canvas
* Axes limits define a fixed coordinate system for all objects

Static visual elements such as the background gradient, tree trunk, star, and text are created once during setup and updated dynamically during animation.

The background is implemented using an image object (`imshow`) with a gradient colormap, allowing smooth switching between day and night modes without redrawing the entire scene.

---

Snow System

Snowflakes are represented as points in a scatter plot.

Each snowflake has:

* An independent x position
* An independent y position
* A unique falling speed

During each animation frame:

* Snowflakes move downward based on their speed and slider value
* Snowflakes that reach the ground are reset to the top
* Landing snowflakes contribute to ground accumulation

Snow accumulation is stored as a height array across the x-axis and rendered using a filled area plot.

---

Tree and Decorations

The Christmas tree is built from multiple triangular layers, each rendered as a filled polygon.

To simulate gentle swaying:

* A sine function is applied to the x-coordinates of each tree layer
* All layers move together to preserve the tree shape

Tree lights are rendered as scatter points whose:

* Colors change randomly
* Sizes pulse using a sine-based beat function

This creates a soft twinkling effect without complex lighting calculations.

---

User Interaction

The application responds to both mouse and keyboard input.

Mouse Interaction:

* Clicking anywhere in the window increases shake intensity
* Shake force adds horizontal randomness to snowflake motion
* Shake intensity decays gradually over time

Keyboard Interaction:

* Pressing the “D” key toggles between day and night modes
* The background gradient and colormap update immediately

UI Controls:

* A slider widget allows real-time control of snowfall speed
* Slider values directly scale snowflake movement per frame

---

Animation Loop

The animation loop is implemented using Matplotlib’s `FuncAnimation`.

On each frame:

* Snow positions are updated
* Snow accumulation is recalculated and redrawn
* Tree sway is applied
* Light pulsing and color updates occur
* Text glow is adjusted
* Shake force is reduced

Only dynamic elements are updated each frame, keeping rendering efficient.

---

Design Decisions

Key design choices include:

* Using Matplotlib instead of a game engine for simplicity and accessibility
* Keeping everything procedural with no external assets
* Prioritizing clarity and extensibility over micro-optimizations
* Using sine functions for smooth, natural motion

This makes the project well-suited for learning, experimentation, and further extension.

---

