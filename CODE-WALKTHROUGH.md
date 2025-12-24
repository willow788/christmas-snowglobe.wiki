### Code Walkthrough

This page provides a structured, high-level walkthrough of the Christmas Snow Globe Simulator codebase.
Instead of explaining every line individually, it explains the purpose of each major section and how they work together.

The goal is to help readers understand the flow of the application and modify or extend it confidently.

---

Imports and Dependencies

The project relies on standard scientific Python libraries:

* NumPy for numerical operations and array management
* Matplotlib for rendering, animation, and UI widgets
* Matplotlib’s animation and widgets modules for interactivity

No external assets or graphics engines are used.

---

Configuration Section

At the top of the file, configuration constants define:

* Scene width and height
* Number of snowflakes
* Color themes for day and night modes

These constants control the scale and appearance of the simulation and can be adjusted easily to change behavior without modifying core logic.

---

Global State

Several global variables track the current state of the simulation, including:

* Whether the scene is in day or night mode
* The current shake intensity
* Snow accumulation along the ground

These variables are shared between the animation loop and user input handlers, allowing real-time interaction.

---

Figure and Axes Setup

The Matplotlib figure represents the application window, while the axes act as the drawing canvas.

* Axis limits define a fixed coordinate system
* Axis visuals are disabled for a clean presentation
* Space is reserved at the bottom for UI controls

All visual elements are drawn relative to this coordinate system.

---

Background Rendering

The background is implemented using an image object that fills the entire scene.

* A vertical gradient is generated using NumPy
* A colormap is applied to simulate sky color
* Switching between day and night updates the colormap dynamically

This approach avoids redrawing the background from scratch each frame.

---

Snow System

Snowflakes are implemented as points in a scatter plot.

Each snowflake has:

* An x position
* A y position
* A unique falling speed

During each animation frame:

* Snowflakes move downward
* Snowflakes reaching the ground reset to the top
* Horizontal motion is added during shake events

Snow accumulation is tracked separately and rendered as a filled shape at the bottom of the scene.

---

Tree and Decorations

The Christmas tree is constructed from multiple triangular layers rendered as filled polygons.

* Each layer represents a section of the tree
* A sine wave is applied to simulate gentle swaying
* The trunk and star are static elements

Tree lights are scatter points that:

* Randomly change color
* Pulse in size using a sine-based beat

This creates a lively but lightweight animation effect.

---

User Interaction Handling

User input is handled through Matplotlib’s event system.

Mouse Input:

* Mouse clicks increase shake intensity
* Shake force affects snowflake horizontal movement

Keyboard Input:

* Pressing the D key toggles day and night modes
* Background visuals update immediately

Slider Input:

* A slider widget controls snowfall speed
* Slider values directly scale snow movement

All interactions update shared state variables.

---

Animation Loop

The animation loop is implemented using `FuncAnimation`.

On every frame, the update function:

* Updates snow positions
* Handles snow accumulation
* Applies tree sway
* Updates lights and text glow
* Reduces shake intensity gradually

Only dynamic elements are redrawn each frame, keeping the application responsive.

---

Overall Flow

1. Initialize configuration and state
2. Create static visual elements
3. Register user input handlers
4. Start animation loop
5. Continuously update and redraw dynamic elements

This structure allows the application to behave like a lightweight interactive desktop app.

---

