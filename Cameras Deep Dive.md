# Deep Dive: Perspective Camera and Its Properties in Three.js

The `THREE.PerspectiveCamera` simulates human vision and real-world cinematography. Objects closer to the lens appear larger, while objects further away converge toward a distant vanishing point. 

---

## 1. Syntax and the Default Frustum Box
A perspective camera is initialized using four primary arguments that construct a geometric shape called a **view frustum** (a pyramid with its top chopped off).

```javascript
const fov = 75;
const aspect = window.innerWidth / window.innerHeight;
const near = 0.1;
const far = 1000;

const camera = new THREE.PerspectiveCamera(fov, aspect, near, far);
```

If you leave these parameters out, Three.js falls back to these internal engine defaults:
* **`fov`**: `50`
* **`aspect`**: `1` (a perfect square)
* **`near`**: `0.1`
* **`far`**: `2000`

---

## 2. In-Depth Property Analysis & Structural Value Changes

### Field of View (`camera.fov`)
The **Field of View** is the vertical angle of the camera’s view, measured explicitly in degrees. It controls how much of the world is vertically visible to the lens.

```javascript
camera.fov = 30; // Telephoto / Zoom in
camera.updateProjectionMatrix(); // REQUIRED after changing fov, aspect, near, or far
```

* **What happens when you LOWER the value (e.g., `fov = 20`):** 
  * The camera's visual cone narrows tightly. 
  * **Visual Impact:** This acts exactly like a physical **telephoto zoom lens**. Objects in your scene instantly look massive and much closer to the screen. Perspective distortion drops significantly, making background and foreground elements feel flatter and closer together.
* **What happens when you RAISE the value (e.g., `fov = 110`):** 
  * The camera's visual cone expands drastically.
  * **Visual Impact:** This mimics a **wide-angle or fisheye lens**. You can see significantly more of the surrounding environment, but objects at the center of the screen will shrink away rapidly into the distance. Straight lines near the edges of your screen will appear warped and stretched.

---

### Aspect Ratio (`camera.aspect`)
The aspect ratio is the proportional relationship between the width and the height of the camera's viewing area. It is almost always mapped dynamically to your canvas or browser window size.

```javascript
camera.aspect = window.innerWidth / window.innerHeight;
camera.updateProjectionMatrix();
```

* **What happens if you set it WRONGLY (e.g., forcing `aspect = 1` on a widescreen monitor):** 
  * The camera expects a square rendering output, but the WebGL engine is stretching the canvas across a wide screen.
  * **Visual Impact:** Every object in your scene will look squished, distorted, or heavily stretched out along the horizontal axis. A perfect 3D sphere will render on screen looking like a flattened oval or egg.

---

### Near Clipping Plane (`camera.near`)
The minimum boundary distance from the camera lens where rendering begins. Anything positioned closer than this value is entirely discarded by the GPU.

```javascript
camera.near = 5.0; // Don't render anything within 5 units of the lens
camera.updateProjectionMatrix();
```

* **What happens when you RAISE the value (e.g., changing `0.1` to `5.0`):** 
  * **Visual Impact:** If a 3D character walks directly up to your camera, their face, chest, and body will violently slice open and become hollow as they pass through that `5.0` unit invisible wall. You will literally see inside the back wall of the mesh geometry. 
* **The Precision Balance:** Do not simply set `near = 0.000001` to prevent clipping. Shifting this value too close to zero destroys the depth matrix precision, causing background objects to glitch.

---

### Far Clipping Plane (`camera.far`)
The maximum boundary distance from the camera lens where rendering stops. Anything further away than this value is completely ignored.

```javascript
camera.far = 50; // Cut off the world at 50 units away
camera.updateProjectionMatrix();
```

* **What happens when you LOWER the value (e.g., changing `1000` to `50`):** 
  * **Visual Impact:** Large environment elements, distant mountains, or sky meshes will instantly pop out of existence or look cleanly sliced off if they cross the 50-unit threshold.
* **Z-Fighting Mitigation:** Keep `far` as low as possible based on your scene layout. If `near` is incredibly tiny and `far` is set to an unnecessarily massive number like `9999999`, the distance values collapse into each other. Overlapping surfaces (like a rug resting flat on a floor mesh) will violently flicker back and forth between textures because the GPU cannot calculate which face sits on top.

---

### Film Gauge (`camera.filmGauge`)
This property simulates the physical size of the film strip frame or digital sensor size used in real-world cameras, measured traditionally in millimeters. The Three.js engine default is `35` (matching standard 35mm cinematic cameras).

```javascript
camera.filmGauge = 70; // Simulate an IMAX or large format sensor
camera.updateProjectionMatrix();
```

* **What happens when you change it:**
  * Modifying `filmGauge` changes the baseline scaling calculation of your horizontal field of view. 
  * **Visual Impact:** Raising this value while keeping your `fov` value fixed expands the horizontal width of your perspective layout. It lets you simulate specific real-world movie camera setups (like shifting from a standard 35mm camera look up to a wide 70mm IMAX composition).

---

### Film Offset (`camera.filmOffset`)
This property represents a horizontal or vertical offset shift of the camera's internal sensor plane relative to the center of the lens axis. It is measured in millimeters, and defaults to `0`.

```javascript
camera.filmOffset = 10; // Shift the framing frame to the side
camera.updateProjectionMatrix();
```

* **What happens when you change it:**
  * **Visual Impact:** This shifts the entire visual scene slightly to the side on your screen **without rotating or moving the camera position**. 
  * **Why use it:** This is incredibly useful for architectural visualizer apps where you need to perform "lens shifting" to keep vertical building lines perfectly upright and straight, while panning the view up or down to capture the roof of a skyscraper without angling the camera upward.

---

## 3. Crucial Rule: The Projection Matrix Update
Whenever you manually change any of these six structural parameters in your code, Three.js **will not** automatically show the difference on screen. The camera caches its internal mathematical structure to optimize frame loops. You must explicitly tell the engine to reconstruct its mathematical projection:

```javascript
// Alter properties
camera.fov = 45;
camera.near = 1.0;

// Rebuild the math matrix
camera.updateProjectionMatrix();
```
*If you forget to run `updateProjectionMatrix()`, your visual screen layout will remain frozen on the old settings.*

---

## 4. Summary Matrix: Property Adjustments and Visually Mutated States

| Property Adjusted | Value Direction | Structural Result on Objects | Practical Use-Case Scenario |
| :--- | :--- | :--- | :--- |
| **`fov`** | Decreased (`↓`) | Zooming into the center; flattens spatial depth dramatically. | Sniper scopes, magnifying lenses, close-up product highlights. |
| **`fov`** | Increased (`↑`) | Exaggerated wide view; distorts and elongates screen edge boundaries. | First-person action gaming, small interior room rendering. |
| **`aspect`** | Unbalanced | Meshes scale unevenly; items appear stretched or squished out of shape. | Window resizing loops (must be updated to match canvas dimensions). |
| **`near`** | Increased (`↑`) | Creates a close-up void; objects near the lens drop out of view. | Slicing through outer wall geometries to peer inside complex spaces. |
| **`far`** | Decreased (`↓`) | Drops distant meshes completely; improves frame execution speeds. | Rendering performance ceilings, optimization of dense city scenes. |
| **`filmOffset`** | Non-Zero | Uniformly slides the viewport canvas framing without changing lens orientation. | Architectural photography shots, stereoscopic split reflections. |


# Deep Dive: Orthographic Camera and Its Properties in Three.js

The `THREE.OrthographicCamera` uses parallel projection rather than perspective. In this rendering mode, an object's distance from the camera has zero impact on its visual size. A cube placed 1 unit away from the lens looks exactly the same size as an identical cube placed 10,000 units away.

---

## 1. Syntax and the View Box Frustum
While a perspective camera uses a pyramid shape, an orthographic camera defines its viewing zone using a perfect **rectangular box frustum**. 

```javascript
const left = -5;
const right = 5;
const top = 5;
const bottom = -5;
const near = 0.1;
const far = 1000;

const camera = new THREE.OrthographicCamera(left, right, top, bottom, near, far);
```

If you leave these parameters out, Three.js applies these default values:
* **`left`**: `-1`
* **`right`**: `1`
* **`top`**: `1`
* **`bottom`**: `-1`
* **`near`**: `0.1`
* **`far`**: `2000`

---

## 2. In-Depth Property Analysis & Value Modifications

Unlike perspective cameras that automatically balance layout width using an aspect ratio scalar, you must manually adjust all four boundary edges of an orthographic camera box to prevent your scene from stretching out of shape.

### Left and Right Boundaries (`camera.left` & `camera.right`)
These properties define the horizontal planes of the camera’s bounding box, measured in 3D world units.

```javascript
camera.left = -10;  // Pushes the left boundary further left
camera.right = 10;  // Pushes the right boundary further right
camera.updateProjectionMatrix(); // REQUIRED after editing frustum properties
```

* **What happens when you INCREASE the width (e.g., `left = -20`, `right = 20`):** 
  * The camera captures a much wider horizontal segment of your 3D world.
  * **Visual Impact:** This acts as a **zoom-out effect**. Because you are mapping a wider 3D space into the exact same canvas screen width, every object inside your scene will instantly shrink uniformly.
* **What happens when you DECREASE the width (e.g., `left = -2`, `right = 2`):**
  * The camera focuses tightly on a tiny section of world space.
  * **Visual Impact:** This acts as a **zoom-in effect**. Your objects will instantly expand to look massive on screen because a tiny slice of world coordinates is being stretched to fill the full width of your monitor.

---

### Top and Bottom Boundaries (`camera.top` & `camera.bottom`)
These properties define the vertical planes of the camera’s bounding box, measured in 3D world units.

```javascript
camera.top = 10;
camera.bottom = -10;
camera.updateProjectionMatrix();
```

* **The Aspect Ratio Matching Trap:** If your canvas window is a widescreen rectangle (e.g., 16:9 aspect ratio) but you set your box coordinates to a perfect square (`left = -5`, `right = 5`, `top = 5`, `bottom = -5`), your layout breaks.
  * **Visual Impact:** The WebGL engine forces that square viewing box to stretch out horizontally to fill your widescreen browser window. Every mesh in your scene will look heavily warped and squished horizontally.
* **The Dynamic Calculation Formula:** To keep objects perfectly proportioned, you must always factor in your viewport's aspect ratio dynamically:

```javascript
const aspect = window.innerWidth / window.innerHeight;
const frustumSize = 10;

camera.left = (frustumSize * aspect) / -2;
camera.right = (frustumSize * aspect) / 2;
camera.top = frustumSize / 2;
camera.bottom = frustumSize / -2;
camera.updateProjectionMatrix();
```

---

### Near and Far Clipping Planes (`camera.near` & `camera.far`)
These establish the depth limits of your bounding box along the camera's pointing axis.

```javascript
camera.near = -100; // Unique behavior option for Orthographic
camera.far = 500;
camera.updateProjectionMatrix();
```

* **The Negative Near Plane Feature:** In a perspective camera, `near` must always be a positive number greater than zero. In an orthographic camera, **`near` can be a negative number**. Setting `near = -100` means the camera will successfully render objects that are sitting *behind* the physical position coordinates of the camera.
* **What happens when objects cross boundaries:** If an object shifts outside either the `near` or `far` coordinates, it doesn't gracefully fade out; it gets sliced completely flat at that geometric intersection threshold and vanishes instantly from view.

---

## 3. Zoom Property (`camera.zoom`)
Orthographic cameras feature a built-in `zoom` factor property (default value is `1`). This lets you change your composition's scaling easily without recalculating the bounding coordinate math manually.

```javascript
camera.zoom = 2; // Doubles the rendering size of everything
camera.updateProjectionMatrix();
```

* **Visual Impact:** Raising the value scales up your canvas projection, creating a clean graphical zoom-in without moving the camera's spatial `position`. Lowering the value below `1` scales down your geometry layout seamlessly.

---

## 4. Summary Matrix: Orthographic Property Impact Variations

| Property Shifted | Modified Value Direction | Resulting Object Transformation | Practical Scene Application |
| :--- | :--- | :--- | :--- |
| **`left / right`** | Expanded Outward (`↔`) | Objects shrink uniformly along the horizontal plane. | Map panoramic expansions, side-scroller layouts. |
| **`top / bottom`** | Tightened Inward (`↕`) | Objects expand uniformly along the vertical axis. | Fine-tuning tight focus layouts, framing UI cards. |
| **`zoom`** | Increased (`> 1`) | Scales up view boundaries instantly; details grow larger. | Adding zoom-wheel functionality to isometric maps. |
| **`zoom`** | Decreased (`< 1`) | Scales down view boundaries; reveals more of the map layout. | Minimap configurations, layout overview tools. |
| **`near / far`** | Set too tight | Meshes get cut flat along the slicing z-planes. | Creating sectional cross-cut views of architecture. |

# Deep Dive: Stereo Camera and Its Properties in Three.js

The `THREE.StereoCamera` is a specialized control wrapper rather than a standalone rendering camera. It does not render pixels directly; instead, it automatically manages **two internal sub-cameras** (a Left Eye and a Right Eye). By offsetting these sub-cameras slightly, it generates two distinct perspectives of the exact same scene, simulating human depth perception.

---

## 1. Syntax and Initialization
Unlike standard cameras, you do not pass dimensions directly into a `StereoCamera` upon instantiation. It acts as an orchestrator that clones properties from a master perspective camera.

```javascript
const stereoCamera = new THREE.StereoCamera();
```

If you look inside the instantiated object, you will find these internal defaults:
* **`stereoCamera.aspect`**: `1`
* **`stereoCamera.eyeSep`**: `0.064` (64 millimeters—the average distance between human eyes)
* **`stereoCamera.cameraL`**: An internal `THREE.PerspectiveCamera` representing the left eye.
* **`stereoCamera.cameraR`**: An internal `THREE.PerspectiveCamera` representing the right eye.

---

## 2. In-Depth Property Analysis & Structural Value Changes

### Eye Separation (`stereoCamera.eyeSep`)
This is the most critical property of the stereo camera. It defines the physical distance (in 3D world units) between the left lens and the right lens. 

```javascript
stereoCamera.eyeSep = 0.15; // Widens the distance between the two eyes
```

* **What happens when you LOWER the value (e.g., `eyeSep = 0.01`):** 
  * The left and right cameras shift incredibly close together, capturing nearly identical perspectives.
  * **Visual Impact:** The 3D depth effect collapses. When viewed through 3D glasses or a VR headset, the scene will look flat, resembling a standard 2D image.
* **What happens when you RAISE the value (e.g., `eyeSep = 0.5`):** 
  * The cameras are pushed far apart, capturing wildly different angles of the same asset.
  * **Visual Impact:** This creates **hyperstereoscopy** (an exaggerated 3D effect). While it can make vast, distant landscapes look deeply layered, applying this to close-up objects will cause severe visual ghosting, making it impossible for the human brain to merge the two images smoothly, resulting in immediate eye strain.

---

### Camera Aspect Ratio (`stereoCamera.aspect`)
This property defines the horizontal-to-vertical scalar applied specifically to the two internal sub-cameras. 

* **The Double-Width Render Loop Rule:** When rendering a stereoscopic view, you split your canvas right down the middle—the left half draws the left eye, and the right half draws the right eye. Therefore, each eye only gets **half the total width** of your screen.
* **The Dynamic Update Formula:** To ensure the aspect ratio does not stretch or warp your meshes, you must compute the update using half-width dimensions inside your resize or render loops:

```javascript
// Automatically update sub-camera properties based on a master camera setup
masterCamera.aspect = window.innerWidth / window.innerHeight;

// Update the stereo camera math wrapper
stereoCamera.aspect = 0.5; // Each eye occupies 50% of the canvas width
stereoCamera.update(masterCamera); 
```

---

## 3. The Synchronization Loop: `.update()`
The stereo camera does not inherit position or rotation changes automatically. If you move your player or orbit your view, you update your primary `masterCamera`. You must then explicitly run the `.update()` method to synchronize the dual-eye matrix framework.

```javascript
// Step 1: Animate your main viewpoint camera
masterCamera.position.x += 0.01;

// Step 2: Force the stereo layout to sync and recalculate eye offsets
stereoCamera.update(masterCamera);
```

### What `.update()` executes behind the scenes:
1. It reads the position, rotation, and `fov` parameters of your `masterCamera`.
2. It slides `cameraL` sideways along the local X-axis by exactly `-(eyeSep / 2)`.
3. It slides `cameraR` sideways along the local X-axis by exactly `+(eyeSep / 2)`.
4. It recalculates the view matrices so both lenses cross-converge accurately on your focal assets.

---

## 4. WebGL Renderer Execution Workflow
To see a stereo camera setup work, you cannot pass the `stereoCamera` wrapper directly into your standard render call. You must configure two distinct split-screen drawing passes using your WebGL engine:

```javascript
// Disable automatic screen wiping between the two passes
renderer.autoClear = false;
renderer.clear();

// Pass 1: Configure viewport to the left half screen and render Left Eye
renderer.setViewport(0, 0, window.innerWidth / 2, window.innerHeight);
renderer.render(scene, stereoCamera.cameraL);

// Pass 2: Configure viewport to the right half screen and render Right Eye
renderer.setViewport(window.innerWidth / 2, 0, window.innerWidth / 2, window.innerHeight);
renderer.render(scene, stereoCamera.cameraR);
```

---

## 5. Summary Matrix: Stereo Property Alterations and Scene Effects

| Property Adjusted | Value Shift Direction | Visual Impact on Scene Objects | Practical Implementation Scenario |
| :--- | :--- | :--- | :--- |
| **`eyeSep`** | Decreased (`↓`) | Left and right perspectives merge; depth perception vanishes. | Simulating micro-scale vision or flattening distant skyboxes. |
| **`eyeSep`** | Increased (`↑`) | Exaggerated 3D parallax layers; extreme depth perception. | Cinematic scale enhancement for vast architectural landscapes. |
| **`aspect`** | Miscalculated | Objects appear horizontally squished or vertically elongated. | Occurs if you forget to divide viewport screen width by 2. |
| **Skipping `.update()`** | No Execution | The two sub-cameras lock in space, losing track of your scene movement. | Breakage of headset orientation loops. |

# Deep Dive: ArrayCamera and CubeCamera in Three.js

While traditional cameras (`PerspectiveCamera` and `OrthographicCamera`) are designed to render a single, continuous viewport directly onto your screen, `THREE.ArrayCamera` and `THREE.CubeCamera` are architectural utility cameras. They coordinate multiple internal sub-cameras simultaneously to solve complex rendering challenges like multi-view screens and dynamic real-time reflections.

---

## 1. Array Camera (`THREE.ArrayCamera`)

The `THREE.ArrayCamera` is a highly efficient structural camera wrapper. Instead of managing a single view, it houses an array of standard sub-cameras. When passed to the WebGL renderer, Three.js loops through each sub-camera and renders its specific viewpoint onto a designated portion of a single HTML5 canvas in a **single execution pass**.

```javascript
const subCam1 = new THREE.PerspectiveCamera(45, 1, 0.1, 10);
subCam1.viewport = new THREE.Vector4(0, 0, width / 2, height); // Left half

const subCam2 = new THREE.PerspectiveCamera(45, 1, 0.1, 10);
subCam2.viewport = new THREE.Vector4(width / 2, 0, width / 2, height); // Right half

const arrayCamera = new THREE.ArrayCamera([subCam1, subCam2]);
```

### Core Properties
* **`cameras`**: An array that stores all individual sub-camera instances. Modifying this array directly adds or removes viewing cells from your active canvas grid.
* **`subCamera.viewport`**: This is a unique, mandatory property assigned directly to each sub-camera within the array. It takes a `THREE.Vector4(x, y, subWidth, subHeight)` defining the exact pixel coordinates on the main canvas where that specific camera's output must be drawn.

### When to Use It
* **Split-Screen Gaming**: Local multiplayer setups where two to four players share a single screen.
* **CAD / Engineering Tools**: Applications requiring a multi-view layout displaying Top, Front, Side, and Perspective angles of a 3D model simultaneously.
* **Security Camera Simulations**: Dashboard interfaces mimicking a wall of closed-circuit monitors tracking a virtual scene.

---

## 2. Cube Camera (`THREE.CubeCamera`)

The `THREE.CubeCamera` is a texture-generation machine. It automatically manages **six internal sub-cameras** pointing in six orthogonal directions (Forward, Backward, Up, Down, Left, Right). Instead of drawing pixels directly to your monitor, it takes a 360-degree photo of your 3D environment and bakes it into a special 6-sided texture target called a Cube Render Target.

```javascript
const near = 0.1;
const far = 100;
const cubeRenderTarget = new THREE.WebGLCubeRenderTarget(256, { 
    generateMipmaps: true, 
    minFilter: THREE.LinearMipmapLinearFilter 
});

const cubeCamera = new THREE.CubeCamera(near, far, cubeRenderTarget);
scene.add(cubeCamera);

// Map the generated texture to a shiny material
myMaterial.envMap = cubeRenderTarget.texture;
```

### Core Properties
* **`near` & `far`**: Define the clipping boundaries for all six internal cameras. Because a `CubeCamera` is placed *inside* an object to record reflections, keeping `near` too large will make the reflective mesh completely hollow.
* **`renderTarget`**: The destination `WebGLCubeRenderTarget` object. This acts as the storage container for the generated 6-sided texture map, which can be applied directly to mesh materials via `.envMap`.

### The Synchronization Loop: `.update()`
Unlike standard cameras that pull frame updates automatically, a `CubeCamera` remains entirely blind until you manually trigger a scene snapshot inside your render loop:

```javascript
// Hide the reflective object so it doesn't render its own inner geometry
myReflectiveMesh.visible = false;

// Snap the 360-degree surroundings from the camera's current coordinate
cubeCamera.update(renderer, scene);

// Reveal the object and render the final screen view
myReflectiveMesh.visible = true;
renderer.render(scene, masterCamera);
```

### When to Use It
* **Dynamic Reflections**: Creating realistic mirrors, glossy metal spheres, or glass objects that actively reflect other moving meshes in the scene.
* **Real-Time Environment Mapping**: Generating customized lighting environments on the fly when your scene background shifts dramatically.

---

## 3. How They Differ from Traditional Cameras

The fundamental differences lie in their rendering targets, hardware overhead, and internal sub-structures:

### Viewport Allocation
* **Traditional Cameras**: Automatically occupy the full width and height of the renderer's defined HTML5 canvas element.
* **Array Camera**: Explicitly segments a single canvas into sub-grids using custom coordinates, overriding global window boundaries.
* **Cube Camera**: Completely bypasses the monitor screen viewport, rendering directly to an off-screen GPU memory texture slot instead.

### Rendering Overhead & Performance Impact
* **Traditional Cameras**: Process the active scene exactly **once per frame** cycle.
* **Array Camera**: Highly optimized. It processes multiple viewpoints in a **single render call cycle**, bypassing the expensive CPU state resets that would occur if you called `renderer.render()` repeatedly for separate viewports.
* **Cube Camera**: Highly expensive. Running `.update()` forces Three.js to completely re-render your entire 3D world **six separate times in a single frame** (once for each cube face). If your scene contains high-poly models, leaving a cube camera running constantly will cause a noticeable drop in frame rates.

---

## 4. Summary Matrix: Advanced Camera Capabilities At a Glance

| Camera Classification | Core Target Destination | Internal Lens Sub-Count | Primary Geometric Behavior |
| :--- | :--- | :--- | :--- |
| **`THREE.PerspectiveCamera`** | Screen Viewport | 1 Master Lens | Pyramidal Frustum; mimics human depth scale. |
| **`THREE.OrthographicCamera`** | Screen Viewport | 1 Master Lens | Rectangular Box Frustum; scales sizes completely flat. |
| **`THREE.ArrayCamera`** | Screen Viewport Split | $N$ Variable Sub-Lenses | Custom viewport sub-grids drawn in a single hardware loop. |
| **`THREE.CubeCamera`** | GPU Texture Target | 6 Fixed Orthogonal Lenses | Creates real-time environmental reflections on glossy assets. |

# Perspective Camera vs Orthographic Camera

## Overview

Three.js provides two commonly used camera types:

1. **PerspectiveCamera**
2. **OrthographicCamera**

Both cameras observe the same 3D scene and can move, rotate, and zoom. The primary difference is **how 3D objects are projected onto the 2D screen**.

---

# Perspective Camera

A Perspective Camera mimics how humans see the world.

Objects that are farther away appear smaller, creating a realistic sense of depth.

## Example

Imagine looking down a straight road:

```text
|        |
 \      /
  \    /
   \  /
    \/
```

The road appears to narrow as it gets farther away, even though the sides are parallel in reality.

This effect is called **perspective projection**.

## Characteristics

* Objects farther away appear smaller.
* Creates a realistic 3D appearance.
* Produces depth perception.
* Commonly used in games, simulations, and visualizations.

## Camera Movement Example

Consider a cube positioned at the center of the scene:

```js
cube.position.set(0, 0, 0);
```

The camera can move around it:

```js
camera.position.set(10, 0, 0);
camera.lookAt(cube.position);
```

You see one side of the cube.

Moving the camera to the opposite side:

```js
camera.position.set(-10, 0, 0);
camera.lookAt(cube.position);
```

Now you see the opposite side.

The cube remains stationary while the camera viewpoint changes.

---

# Orthographic Camera

An Orthographic Camera removes perspective distortion.

Objects maintain the same size regardless of their distance from the camera.

## Example

Using the same road example:

```text
|      |
|      |
|      |
|      |
```

The parallel lines remain parallel and never converge.

This effect is called **orthographic projection**.

## Characteristics

* Objects do not get smaller with distance.
* No perspective distortion.
* Measurements remain visually consistent.
* Useful for technical drawings and precise editing.

## Camera Movement Example

Using the same cube:

```js
cube.position.set(0, 0, 0);
```

Move the camera:

```js
camera.position.set(10, 0, 0);
camera.lookAt(cube.position);
```

You see one side.

Move the camera:

```js
camera.position.set(-10, 0, 0);
camera.lookAt(cube.position);
```

You see the opposite side.

Just like with a Perspective Camera, the camera viewpoint changes while the object remains stationary.

---

# Common Misconception

A common misconception is:

> Perspective Camera = Camera stays still and objects move.
>
> Orthographic Camera = Objects stay still and camera moves.

This is incorrect.

For both camera types:

* The camera can move.
* The objects can move.
* The camera can rotate.
* The objects can rotate.

The difference is not in movement behavior but in projection mathematics.

---

# Multiple Views in Modeling Software

Applications such as Blender or CAD tools often display multiple views simultaneously:

```text
+---------+---------+
| Top     | Front   |
+---------+---------+
| Side    | Persp   |
+---------+---------+
```

This is achieved using multiple cameras:

* Top Orthographic Camera
* Front Orthographic Camera
* Side Orthographic Camera
* Perspective Camera

Orthographic Cameras do not automatically provide multiple views. Multiple views are created by rendering the scene using multiple cameras.

---

## Understanding the Practical Difference

At first glance, Perspective and Orthographic cameras may appear to behave similarly. Both camera types can:

* Move around the scene.
* Rotate to view objects from different angles.
* Zoom in and out.
* Display different sides of an object as the camera position changes.

For example, when orbiting around a cube, both cameras allow viewing the front, side, and back faces of the object. Therefore, camera movement alone does not illustrate the primary distinction between the two camera types.

The key difference lies in how each camera projects the 3D scene onto the 2D screen.

### Distance and Object Size

Consider two cubes of identical dimensions placed at different distances from the camera:

```text
Camera

  [Cube A]          [Cube B]

Distance: 2m        Distance: 10m
```

#### Perspective Projection

In a Perspective Camera, objects farther from the camera appear smaller.

```text
+----------+
|  [■■■■]  | Cube A (near)
|
|    [■]   | Cube B (far)
+----------+
```

This behavior mimics human vision and creates a natural sense of depth.

#### Orthographic Projection

In an Orthographic Camera, object size is independent of distance from the camera.

```text
+----------+
|  [■■■■]  | Cube A (near)
|
|  [■■■■]  | Cube B (far)
+----------+
```

Objects maintain consistent visual dimensions regardless of their distance from the camera.

### Perspective Distortion

When viewing a cube from an angle, a Perspective Camera introduces perspective distortion.

```text
 ______
/     /|
-----/ |
|    | /
|____|/
```

Surfaces closer to the camera appear larger, while surfaces farther away appear smaller. This effect enhances the perception of depth and realism.

An Orthographic Camera removes this distortion.

```text
 ______
|      |
|      |
|      |
|______|
```

Parallel edges remain parallel, and object proportions remain visually consistent regardless of viewing distance.

### Why Orthographic Cameras Are Used in Editors and CAD Applications

Orthographic projection preserves object dimensions and proportions, making it suitable for applications that require accurate alignment, measurement, and editing.

Common use cases include:

* CAD software
* Technical drawings
* Floor plan editors
* Diagramming tools
* Top, Front, and Side views in 3D modeling applications

### Why Perspective Cameras Are Used in 3D Experiences

Perspective projection closely matches how humans perceive the world and provides realistic depth cues.

Common use cases include:

* Games
* Virtual tours
* Architectural walkthroughs
* Simulations
* General-purpose 3D visualization

### Summary

The distinction between Perspective and Orthographic cameras is not related to camera movement. Both cameras can move and observe objects from different viewpoints.

The difference is entirely in the projection model:

* **Perspective Camera:** Distant objects appear smaller, producing realistic depth perception.
* **Orthographic Camera:** Object size remains constant regardless of distance, preserving measurements and proportions.

--------

# Side-by-Side Comparison

| Feature                                   | Perspective Camera | Orthographic Camera |
| ----------------------------------------- | ------------------ | ------------------- |
| Objects farther away appear smaller       | Yes                | No                  |
| Creates realistic depth perception        | Yes                | No                  |
| Parallel lines appear to converge         | Yes                | No                  |
| Camera can move                           | Yes                | Yes                 |
| Objects can move                          | Yes                | Yes                 |
| Can view different sides by moving camera | Yes                | Yes                 |
| Ideal for games and simulations           | Yes                | Sometimes           |
| Ideal for CAD and technical editors       | No                 | Yes                 |
| Maintains accurate visual measurements    | No                 | Yes                 |
| Automatically provides multiple views     | No                 | No                  |

---

# Key Takeaway

The most important difference is:

**Perspective Camera**

* Simulates human vision.
* Distance affects perceived size.

**Orthographic Camera**

* Removes perspective distortion.
* Object size remains constant regardless of distance.

Both cameras can move around a scene and view objects from different angles. The distinction lies entirely in how the scene is projected onto the screen.
