# Comprehensive Guide to Cameras in Three.js

A Three.js camera is not a visible object in your 3D world, but rather the mathematical viewpoint used to calculate and project the scene onto your 2D screen. It behaves like an `Object3D`, meaning you can move and rotate it just like meshes.

---

## The Base Camera
All cameras inherit from the abstract base class `THREE.Camera`. You rarely use this class directly, but it provides foundational properties:
* **`position`**: Coordinates (in 3D world units) defining where the camera is located.
* **`rotation`** / **`quaternion`**: Defines the direction the camera is facing.
* **`lookAt()`**: A method used to automatically orient the camera to face a specific vector or object. 
* **`matrixWorldInverse`**: The view matrix that transforms world coordinates into camera-relative coordinates.

---

## 1. Perspective Camera (`THREE.PerspectiveCamera`)
This is the most widely used camera in Three.js. It mimics the human eye, meaning objects further away appear smaller, creating a realistic sense of depth. 

```javascript
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
```

### Core Properties
* **`fov` (Field of View):** The vertical angle of the view, measured in degrees. Default is `75`. A smaller number (e.g., `30`) acts as a telephoto zoom, while a larger number (e.g., `100`) creates a wide-angle or fisheye effect.
* **`aspect`:** The width-to-height ratio of your render area. It is almost always calculated as `window.innerWidth / window.innerHeight` so the 3D scene doesn't look stretched or warped.
* **`near`:** The distance to the **near clipping plane**. Any object closer than this distance to the camera lens will not be rendered. Default is `0.1`.
* **`far`:** The distance to the **far clipping plane**. Any object further away than this will be cut off and not rendered. Default is `2000`. 
* **`filmGauge`** and **`filmOffset`:** Used to simulate real-world camera film settings, modifying the view slightly to achieve specialized cinematic projections.

### When to Use It
Use this for the primary user viewpoint in 3D web experiences, standard games, virtual tours, or any scene aiming for 3D realism.

---

## 2. Orthographic Camera (`THREE.OrthographicCamera`)
This camera uses parallel projection rather than perspective. Objects will remain exactly the same size regardless of how far away they are from the camera. 

```javascript
const aspect = window.innerWidth / window.innerHeight;
const frustumSize = 10;
const camera = new THREE.OrthographicCamera(
    frustumSize * aspect / -2, // left
    frustumSize * aspect / 2,  // right
    frustumSize / 2,           // top
    frustumSize / -2,          // bottom
    0.1,                       // near
    1000                       // far
);
```

### Core Properties
* **`left`, `right`, `top`, `bottom`:** These four properties define the dimensions of the camera's viewing box (frustum). Everything outside these bounds gets clipped.
* **`near` & `far`:** Just like the perspective camera, these govern the minimum and maximum render distances along the Z-axis.

### When to Use It
Use this for 2D games, isometric views (like strategy games), CAD applications, or user interfaces where scaling and distance changes would disrupt the required layout.

---

## 3. Specialized Cameras
Beyond standard rendering, Three.js provides a few highly specialized camera structures for advanced needs:

### Array Camera (`THREE.ArrayCamera`)
Used to efficiently render the scene from a predefined array of multiple cameras.
* **`cameras`:** An array of sub-cameras.
* **Use case:** Rendering virtual reality (VR) headsets, split-screen gaming, or multi-view experiences where multiple distinct viewports exist on the same canvas.

### Cube Camera (`THREE.CubeCamera`)
Creates six distinct renders of the scene from a single point, capturing views in all six directions (top, bottom, left, right, front, back).
* **`renderTarget`:** Usually a `WebGLCubeRenderTarget`. 
* **Use case:** Generating real-time reflections, refractions, or dynamic environment maps onto objects in your scene.

### Stereo Camera (`THREE.StereoCamera`)
Specifically designed to create a 3D stereoscopic effect by maintaining two distinct sub-cameras (left and right eyes).
* **`eyeSep`:** The distance between the two eyes.
* **Use case:** Stereoscopic rendering, red/cyan 3D glasses setups, or specific VR viewing mechanisms.

---

## Important Concepts Shared Across All Cameras

### The View Frustum
The camera's mathematical area of visibility defines a 3D pyramid with the tip at the camera, expanding outward to the far clipping plane. This is called the **view frustum**. Any object completely outside this shape is culled (ignored during rendering) to maximize performance.

### Z-Fighting
The `near` and `far` properties determine the precision of your depth buffer. If you make `near` incredibly small (e.g., `0.00001`) and `far` incredibly large (e.g., `9999999`), the computer will lack the precision to figure out which object is in front of the other, causing objects to rapidly flicker as they overlap. This visual bug is known as **z-fighting**. Always make your `near` clipping plane as large as tolerable and your `far` clipping plane as small as tolerable.


# Deep Dive: Camera Position and Scene Impacts in Three.js

## 1. Default Position and System Initialization
When you create any camera instance in Three.js, it initializes with a default position vector of `(0, 0, 0)` in 3D world space. 

```javascript
const camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
console.log(camera.position); // Output: x: 0, y: 0, z: 0
```

### The "Invisible Object" Behavior
By default, all new geometric meshes (`THREE.Mesh`), lights, and groups also spawn at the world origin `(0, 0, 0)`. 
* **The Trap:** If you leave the camera at its default position and add a cube at `(0, 0, 0)`, the camera will be sitting *inside* the center of the cube. 
* **The Visual Result:** The screen will render completely blank or show corrupted inside-out polygons because the camera is looking past the outer walls of the object. This is why you must **always** offset your camera's position right after initializing it.

---

## 2. Axis-by-Axis Breakdown: Changing Values and Their Impacts

How modifying specific coordinates alters your perspective and transforms the objects inside your scene graph:

### The Z-Axis (Depth / Forward & Backward)
The Z-axis points straight out of the screen toward you. 

```javascript
camera.position.z = 5; // Pulls the camera backward away from the origin
```

* **Positive Values (`z > 0`):** Pulls the camera backward away from the center of the world. Objects positioned at `(0,0,0)` move further down the view frustum pyramid. They appear progressively **smaller** due to perspective scaling.
* **Negative Values (`z < 0`):** Moves the camera *behind* the world center, effectively turning the scene around. If your camera is at `z = -5` but still looking forward along the negative Z-axis, you will no longer see objects resting at the origin unless you rotate the camera 180 degrees.
* **Clipping Violations:** If an object's position matches the camera's Z position exactly, or falls within the `near` threshold (e.g., `camera.position.z - object.position.z < near`), the object instantly vanishes from the screen.

### The X-Axis (Horizontal / Left & Right)
The X-axis controls horizontal panning across your 3D canvas.

```javascript
camera.position.x = 10; // Moves the camera to the right
```

* **Positive Values (`x > 0`):** Shifts the camera to the right. Visually, this makes every object in your scene appear to shift to the **left** side of your screen.
* **Negative Values (`x < 0`):** Shifts the camera to the left. Visually, objects slide toward the **right** side of your screen.
* **The Parallax Effect:** If you have two objects—one close to the camera (`z = 2`) and one far away (`z = -50`)—changing the camera's X position makes the close object slide across the screen rapidly, while the far object barely moves. This establishes the optical illusion of deep spatial layouts.

### The Y-Axis (Vertical / Up & Down)
The Y-axis controls the vertical elevation or height of your lens.

```javascript
camera.position.y = -5; // Lowers the camera viewpoint downward
```

* **Positive Values (`y > 0`):** Raises the camera upward. Objects in the scene slide **downward** on the screen. Looking down from a high positive Y position creates a "birds-eye" or crane-shot perspective.
* **Negative Values (`y < 0`):** Lowers the camera below the world floor plane. Objects shift **upward** on the screen. Looking up from a negative Y value produces a low-angle perspective, making meshes appear massive and towering.

---

## 3. Advanced Impacts on Surrounding Object Properties

Changing the camera position changes more than just object coordinates; it dynamically alters calculations across the WebGL pipeline:

### Raycasting and Mouse Interaction Accuracy
Three.js uses `THREE.Raycaster` to detect user clicks on 3D meshes. It shoots a mathematical ray from the camera's origin point through the 2D mouse screen coordinate out into 3D space.
* **Impact:** If you update the camera's position vector but fail to pass the updated camera object to `raycaster.setFromCamera(mouse, camera)`, the engine calculates click vectors from the *old* coordinates. Your clicks will miss objects entirely, or select items that aren't even near your cursor.

### Render Cost and Overdraw
GPU shaders calculate pixels based on surface fragments. 
* **Impact:** Moving the camera significantly closer to an object causes that object to cover more surface area pixels on the viewport canvas. This increases **fragment shader processing costs**. If the camera moves far away, the object covers fewer pixels, decreasing shading calculations but increasing the reliance on downscaling filters to prevent jagged texture artifacts.

### Dynamic Shadow Map Resolution
If you use shadows (`renderer.shadowMap.enabled = true`) bound to directional lights that track the camera position:
* **Impact:** Moving the camera too far away from the light's target zone causes shadow projection maps to stretch thin. Shadows cast on surrounding objects will instantly lose resolution, appearing pixelated, blurry, or blocky.

### Environment Map Reflection Map Coordinates
Materials using environment maps (`scene.environment` or `material.envMap`) to mimic glossy surfaces rely on reflection vectors calculated from the camera's position relative to the mesh vertices.
* **Impact:** As the camera moves, the reflection texture maps across the face of your meshes dynamically pan and warp. If the camera stays stationary, the reflection remains static, making the material look like an unconvincing flat sticker rather than real shiny metal or glass.

---

## 4. Summary Matrix: Value Changes at a Glance


| Property Altered | Action | Impact on Object at `(0,0,0)` |
| :--- | :--- | :--- |
| `camera.position.z` | Increased (`+`) | Objects shrink, scale down, move toward center screen. |
| `camera.position.z` | Decreased (`-`) | Objects grow larger, eventually clip out and disappear behind camera. |
| `camera.position.x` | Increased (`+`) | Objects shift uniformly to the visual left side of the canvas. |
| `camera.position.x` | Decreased (`-`) | Objects shift uniformly to the visual right side of the canvas. |
| `camera.position.y` | Increased (`+`) | Objects slide down, revealing their top surfaces (Bird's eye view). |
| `camera.position.y` | Decreased (`-`) | Objects slide up, revealing their bottom surfaces (Worm's eye view). |

# Deep Dive: Camera Rotation, Quaternions, and Scene Impacts in Three.js

## 1. Core Mechanics: Euler Angles vs. Quaternions
Three.js gives you two completely different mathematical systems to control the direction your camera is pointing. Both operate on the camera simultaneously; modifying one automatically updates the other.

### Rotation (`THREE.Euler`)
Euler angles represent rotation using simple angles (measured in radians) around the X, Y, and Z axes. 
* **The Trap (Gimbal Lock):** Euler rotations are calculated sequentially (by default, X-axis, then Y-axis, then Z-axis). If you rotate your camera 90 degrees around the X-axis, the Y and Z axes align perfectly, locking them into the same geometric plane. The camera loses one degree of freedom, resulting in erratic, broken, or jerky navigation.

### Quaternion (`THREE.Quaternion`)
Quaternions represent rotations as a 4D mathematical vector `(x, y, z, w)` based on complex numbers.
* **Why it matters:** Quaternions completely avoid gimbal lock. They allow smooth, continuous rotation along any arbitrary diagonal axis in 3D space, which is critical for smooth flight simulators or free-form orbital navigation.

---

## 2. Default System Values
By default, all cameras initialize with no rotation, meaning they point flatly down one specific spatial vector.

```javascript
const camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);

console.log(camera.rotation);   // Output: x: 0, y: 0, z: 0, order: 'XYZ'
console.log(camera.quaternion); // Output: x: 0, y: 0, z: 0, w: 1
```

### Default Sight Line Direction
* In Three.js, a camera with a default rotation of `(0, 0, 0)` points **straight down the negative Z-axis**.
* This means it looks directly from `(0, 0, 0)` toward `(0, 0, -1)`. 
* **The Visual Result:** If you place an object at `(0, 0, -5)`, it appears dead-center on your screen. If you place an object at `(0, 0, 5)`, it is sitting directly behind your camera lens and is completely invisible.

---

## 3. Axis-by-Axis Breakdown: Changing Rotations and Their Visual Impact
*Note: Three.js uses **Radians** for rotation, not Degrees. To turn 90 degrees, you use `Math.PI / 2` (approx. 1.57).*

### Rotating Around the X-Axis (Pitch / Tilt Up & Down)
```javascript
camera.rotation.x = Math.PI / 4; // Rotates 45 degrees upward
```
* **Positive Rotation (`x > 0`):** Tilts the camera lens **upward** toward the sky. Visually, every object in the scene slides uniformly **downward** toward the bottom edge of your screen.
* **Negative Rotation (`x < 0`):** Tilts the camera lens **downward** toward the floor. Objects in your scene slide **upward** toward the top edge of your canvas.

### Rotating Around the Y-Axis (Yaw / Pan Left & Right)
```javascript
camera.rotation.y = Math.PI / 4; // Turns 45 degrees to the left
```
* **Positive Rotation (`y > 0`):** Pans the camera lens to the **left**. Visually, every object in your scene shifts rapidly over to the **right** side of your screen.
* **Negative Rotation (`y < 0`):** Pans the camera lens to the **right**. Visually, objects slide away over to the **left** side of your screen.

### Rotating Around the Z-Axis (Roll / Tilt Screen Edge)
```javascript
camera.rotation.z = Math.PI / 4; // Tilts the camera 45 degrees counter-clockwise
```
* **Positive Rotation (`z > 0`):** Spins the camera frame counter-clockwise. Visually, the entire 3D world appears to twist **clockwise** on your monitor.
* **Negative Rotation (`z < 0`):** Spins the camera frame clockwise. Visually, the entire world twists **counter-clockwise**.

---

## 4. Advanced Impacts on Surrounding Object Properties

Altering your camera's pointing angle fundamentally alters matrix calculations across your hardware graphics layers:

### Instantly Overriding Coordinates with `lookAt()`
If you use `camera.lookAt(object.position)`, Three.js reads the target position, bypasses your manual Euler angles entirely, calculates a new internal Quaternion matrix, and points the camera directly at the item.
* **The Override Trap:** If you try to manually write `camera.rotation.y = 1` right after running a `lookAt()` function in your animation loop, the `lookAt()` function will completely overwrite your manual change on the very next render frame.

### View Matrix Overhaul
Every object has a transformation matrix, but the camera generates a unique **View Matrix** (`matrixWorldInverse`). 
* When the camera rotates, this inverse matrix changes. 
* During rendering, the vertex shader multiplies every single polygon vertex of every single object in your scene by this View Matrix. 
* **Impact:** Rotating your camera causes the graphics card to recalculate the on-screen display coordinates for every object in view, altering their vertex positions on your monitor without changing their actual world coordinates.

### Skyboxes and Environment Backgrounds
If your scene uses a background skybox (`scene.background = cubeTexture`):
* **Impact:** The skybox or background image is locked to infinity. Moving the camera's *position* does not make the skybox change, but changing the camera's *rotation* updates the reflection maps, letting you pan around to look at different areas of the background texture landscape.

---

## 5. Summary Matrix: Rotation Changes at a Glance


| Input Shift | Mechanical Camera Action | Visual Scene Impact (Objects at `0,0,0`) |
| :--- | :--- | :--- |
| `camera.rotation.x = 1.57` | Tilts completely up (90°) | Objects disappear off the bottom edge of the canvas. |
| `camera.rotation.x = -1.57` | Tilts completely down (90°) | Objects disappear off the top edge of the canvas. |
| `camera.rotation.y = 1.57` | Pans completely left (90°) | Objects disappear off the right edge of the canvas. |
| `camera.rotation.y = -1.57` | Pans completely right (90°) | Objects disappear off the left edge of the canvas. |
| `camera.rotation.z = 1.57` | Rolls left (90°) | The entire world orientation turns sideways 90° clockwise. |


# Deep Dive: The `.lookAt()` Method and Scene Impacts in Three.js

## 1. Core Mechanics: What `lookAt()` Actually Does
The `.lookAt()` method is a utility function belonging to `THREE.Object3D`. When called on a camera, it instantly calculates the required rotation angle to point the camera lens directly at a target vector or object position.

```javascript
camera.lookAt(x, y, z);
// OR
camera.lookAt(targetMesh.position);
```

### The Mathematical Reality
Under the hood, `.lookAt()` does not touch your camera's position coordinates. Instead, it extracts the target's position vector, computes a directional vector from the camera to that target, and constructs a internal **rotation matrix**. This matrix is then directly converted into a `THREE.Quaternion` to update the camera's orientation instantly without risking Gimbal Lock.

---

## 2. Default Target and Initialization Behavior
If you never call `.lookAt()`, the camera defaults to its standard system orientation.

* **The System Default:** A freshly initialized camera points straight down the **negative Z-axis** `(0, 0, -1)`. 
* **The LookAt Reset:** Mechanically, leaving the camera at its default rotation is mathematically identical to setting `camera.lookAt(0, 0, -1)`.
* **The Origin Trap:** If your camera is placed at `(0, 0, 10)` and you add a mesh at the world origin `(0, 0, 0)`, the camera naturally sees it because `(0, 0, 0)` lies directly along that negative Z-axis line of sight. However, if you shift your mesh to `(5, 2, 0)`, the mesh falls out of the center frame until you explicitly instruct the camera with `camera.lookAt(mesh.position)`.

---

## 3. Order of Operations: The Critical Execution Rule
One of the most common bugs in Three.js involves running `.lookAt()` in the wrong code sequence.

### The Wrong Way ❌
```javascript
camera.lookAt(mesh.position); // Calculates rotation based on camera being at (0,0,0)
camera.position.set(0, 10, 20); // Moves the camera, breaking the previously calculated angle
```

### The Right Way  
```javascript
camera.position.set(0, 10, 20); // Step 1: Lock in the physical position of the lens
camera.lookAt(mesh.position);   // Step 2: Rotate the lens toward the target from that new position
```
* **Why this matters:** `.lookAt()` depends entirely on the camera's *current* coordinates to solve its angle equations. If you change the position *after* calling `.lookAt()`, the camera will point off-target into empty space.

---

## 4. Advanced Impacts on Surrounding Object Properties

Using `.lookAt()` shapes how your view matrix functions and dictates how objects track across the screen:

### Overriding Manual Euler Rotations
`.lookAt()` operates by directly modifying the camera’s internal rotation and quaternion parameters.
* **Impact:** If you write `camera.rotation.y = 0.5` inside an animation loop, but also run `camera.lookAt(target)` on every frame, the manual Euler assignment is completely discarded. The `.lookAt()` calculation overrides manual inputs on every single render cycle.

### Interaction with the `up` Vector (`camera.up`)
When you tell a camera to look at something, it needs to know which way is "skyward" so the view doesn't flip upside down. This is dictated by the `camera.up` property (default is `0, 1, 0`, which means the positive Y-axis is up).
* **The Flip Bug:** If your camera flies directly over the top of its target along the Y-axis, the direction vector aligns perfectly with the `camera.up` vector. This confuses the mathematical equations, causing the screen to violently flip 180 degrees or spin uncontrollably. 
* **The Fix:** If you are building a top-down view looking straight down, you must redefine your camera's up axis ahead of time: `camera.up.set(0, 0, -1);`.

### Parental Hierarchy Constraints
If your camera is added as a child of another moving object or a `THREE.Group`, it inherits the world transformations of its parent.
* **Impact:** Calling `camera.lookAt(mesh.position)` calculates vectors in **World Space**. If the camera belongs to a rotated parent group, the local rotation matrices clash, causing the camera to point in a completely wrong direction. 
* **The Fix:** If your camera sits inside a parent group, convert your target's position to local coordinates using `parent.worldToLocal(vector)` before passing it into `.lookAt()`.

---

## 5. Summary Matrix: `lookAt()` Actions and Visual Consequences



| Scenario Setup | Code Execution | Visual Consequence on Screen |
| :--- | :--- | :--- |
| Mesh moves left on X-axis | `camera.lookAt(mesh.position)` | The mesh remains perfectly centered on your screen; the background landscape appears to pan right. |
| Mesh moves up on Y-axis | `camera.lookAt(mesh.position)` | The mesh remains perfectly centered; the floor grid slides downward out of sight. |
| Camera moves around target | `camera.lookAt(target.position)` | Creates a perfect **orbital tracking shot**, keeping the asset locked dead-center while the viewing angle changes smoothly. |
| Target passes directly overhead | `camera.lookAt(target.position)` | The camera matrix destabilizes against the `up` vector, causing a sudden 180° visual camera flip. |

# Deep Dive: `matrixWorldInverse` and Scene Impacts in Three.js

## 1. Core Mechanics: What `matrixWorldInverse` Actually Is
In Three.js, every object has a `matrixWorld` that maps its position, rotation, and scale from local space into the shared 3D world space. The camera has this too. However, the camera also possesses a highly unique property: **`camera.matrixWorldInverse`**.

### The Inverse Concept
Mathematically, this matrix is the exact inverse of the camera's `matrixWorld`. 
* While `matrixWorld` defines where the camera sits *inside the world*, `matrixWorldInverse` is used to transform everything *inside the world into camera-relative coordinates*.
* In computer graphics, this is universally known as the **View Matrix**.

---

## 2. Default Values and System Initialization
When a scene initializes, all matrix properties start in an identity state (untransformed).

```javascript
const camera = new THREE.PerspectiveCamera(75, aspect, 0.1, 1000);
console.log(camera.matrixWorldInverse); 
// Output: An identity 4x4 matrix [1,0,0,0, 0,1,0,0, 0,0,1,0, 0,0,0,1]
```

### The Static Alignment
If the camera stays at `(0, 0, 0)` with no rotation, its `matrixWorld` is an identity matrix. The inverse of an identity matrix is still an identity matrix. 
* **The Visual Result:** In this default state, World Space and Camera Space are exactly identical. Objects resting at `(0, 0, -5)` in world space are calculated as being exactly `-5` units away from the camera lens.

---

## 3. The Illusion of Movement: How It Affects Other Objects
GPUs do not actually know how to move a "camera" because a camera is just an imaginary viewpoint. Instead, to simulate camera movement, **the entire 3D world is pushed and pulled in the exact opposite direction**. This mathematical illusion is entirely computed by `matrixWorldInverse`.

### Moving the Camera vs. Shifting the World

* **Camera moves right (`camera.position.x = 5`):** The `matrixWorldInverse` acts as a multiplier that shifts the X-coordinates of *every single mesh vertex in the scene* by `-5`. To the GPU, the camera stays still, and the world slides to the left.
* **Camera rotates up (`camera.rotation.x = 0.5`):** The `matrixWorldInverse` applies a negative rotation of `-0.5` to every mesh vertex around the camera's origin. The world tilts down.

Every time you alter the camera's position, rotation, quaternion, or call `.lookAt()`, Three.js recalculates this inverse matrix during the render pass to rewrite the spatial parameters of your scene objects.

---

## 4. Advanced Pipeline Impacts and Dependencies

Understanding `matrixWorldInverse` is critical when interacting with shaders, raycasting, or custom math workflows:

### The WebGL Shader Pipeline (MVP Matrix)
To draw a 3D object onto your flat screen, its raw vertex data must pass through the standard **Model-View-Projection (MVP)** multiplication loop inside the GPU vertex shader:

$$\text{Final Screen Position} = \text{ProjectionMatrix} \times \mathbf{\text{matrixWorldInverse}} \times \text{mesh.matrixWorld} \times \text{VertexPosition}$$

* **Impact:** Without `matrixWorldInverse`, your objects would render relative to the center of the world scene, completely ignoring where the camera is looking or standing. 

### The Vector Projection Trap (`vector.project`)
If you want to find out where a 3D object sits in 2D pixel space (e.g., to position an HTML text bubble over a 3D character's head), you use `vector.project(camera)`.
* **Impact:** Under the hood, this method instantly multiplies your 3D position vector by `camera.matrixWorldInverse`. If you move your camera and immediately run `vector.project()` *before* the renderer runs its next frame, the calculation will use an outdated view matrix.

### Manual Update Overrides
Three.js automatically recalculates `matrixWorldInverse` right before it draws pixels to the canvas. However, if you are doing physics, calculations, or projections inside your script *before* the render call, you must force an update manually:

```javascript
// Step 1: Move the camera
camera.position.set(0, 20, 50);

// Step 2: Force the world matrix and its inverse to recalculate immediately
camera.updateMatrixWorld(); 

// Step 3: Safely perform your calculations with fresh data
myVector.project(camera);
```

---

## 5. Summary Matrix: Camera Actions and Matrix States

| Physical Action | `camera.matrixWorld` State | `camera.matrixWorldInverse` Action | GPU Vertex Shader Impact |
| :--- | :--- | :--- | :--- |
| **No movement** | Coordinates at `(0,0,0)` | Remains an Identity Matrix | Object vertices remain unchanged in spatial calculations. |
| **Camera moves up (`+Y`)** | Translates upward along `+Y` | Translates downward along `-Y` | All object vertices are mathematically pushed down toward the floor. |
| **Camera pans right (`+X`)** | Translates rightward along `+X` | Translates leftward along `-X` | All object vertices are mathematically shifted to the screen's left side. |
| **Camera rotates left (`+Y`)** | Rotates counter-clockwise | Rotates clockwise | All object vertices are swung clockwise around the camera center point. |
