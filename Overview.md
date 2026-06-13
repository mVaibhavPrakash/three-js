# Three.js

## Definition

A hight-level JavaScript library for creating and displaying 3D graphics in web browsers.

## Purpose

Simplifies 3D graphics creation and animation(models, paticle systems, lights, cameras) without low-level WebGL code knowledge.

# Graphics Processing

## What is graphics processing?

- The process of rendering 3D graphics on a computer screen in real-time
- Requires millions of calculations per second

## Why is it complex?

- The computer needs to know information like the position, color, and location of every vertex of an object
- There is a piece of instruction needed for each pixel on the screen

## What is a GPU?

- Stands for Graphics Processing Unit
- A special type of hardware that can run simple caluclatuons in paralle
- Designed to handle the demands of rendering 3D graphics

# WebGL

- WebGL is a JavaScript API for rendering 3D graphics in a web browser using the GPU
- WebGL provides a langauage to talk to the GPU and isntruct it on what to render

## Three.js amd WebGL

- Three.js is built on top of WebGL and implements it under the hood
- Three.js abstracts the complicated WebGL language into an easy-to-use JavaScript API allowing for creative focus on projects

# Three.js App structure - image

# Group vs Mesh

In Three.js, a `Mesh` represents a visible 3D object composed of a specific structure (geometry) and appearance (material), while a `Group` is an invisible container used exclusively to organize, move, and manipulate multiple objects together as a single unit.
  
Both classes inherit from `THREE.Object3D` , which means they share fundamental properties like `.position`, `.rotation` , and `.scale`. However, they serve completely different structural purposes in your scene graph. 

Core Comparison 

| Feature | `THREE.Mesh` | `THREE.Group`  |
| --- | --- | --- |
| Primary Purpose | Renders a visible 3D shape. | Groups objects for structural organization.  |
| Requires Geometry? | Yes (e.g., `BoxGeometry` ). | No (it has no physical shape).  |
| Requires Material? | Yes (e.g., `MeshBasicMaterial` ). | No (it cannot be shaded directly).  |
| Can Have Children? | Yes (but usually bad practice for layout). | Yes (its primary feature).  |
| Renderer Impact | Sent directly to the GPU to be drawn. | Ignored by the renderer; only its children are drawn.  |

1. `THREE.Mesh`: The Visible Object 
A `Mesh` is the bread and butter of Three.js visual assets. It ties mathematical vertices (geometry) to visual properties (material) so the WebGL context can draw it onto the screen. 

• Use Case: Creating a single distinct component like a car tire, a sword, or a window pane. 
• Code Example:

```js
const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshBasicMaterial({ color: 0x00ff00 });

// A Mesh MUST have geometry and material to be useful
const cubeMesh = new THREE.Mesh(geometry, material);
scene.add(cubeMesh);
```

2. `THREE.Group`: The Structural Parent 
A `Group` has no visual presence of its own. It functions like a virtual folder. If you move, rotate, or rescale a `Group`, every single element tucked inside that group scales and moves alongside it while retaining its own local offsets. 

• Use Case: Assembling a complex object out of smaller parts (e.g., grouping 4 tire meshes and 1 chassis mesh into a single "car" group) so you can animate the whole car together. 
• Code Example:

```js
const carGroup = new THREE.Group();

const body = new THREE.Mesh(bodyGeom, bodyMat);
const wheel = new THREE.Mesh(wheelGeom, wheelMat);
wheel.position.set(2, 0, 0); // Offset locally from the group center

// Nest the pieces inside the group container
carGroup.add(body);
carGroup.add(wheel);

// Moving the group automatically shifts both the body and the wheel
carGroup.position.set(10, 0, 0); 
scene.add(carGroup);
```

Best Practices & Pitfalls 

• **Avoid nesting inside Meshes**: Technically, a `Mesh` can have child elements because it inherits from `Object3D`. However, using a `Mesh` as a structural folder makes your code harder to read and signals to the renderer that it needs to evaluate that object for materials and geometries. Always use a  for structuring hierarchies. 
• **Group vs. Object3D**: Syntactically, `THREE.Group` and `THREE.Object3D` are virtually identical. However, `Group` using  acts as a clearer architectural hint for developers and optimization tools, flagging that the node contains nested items and has no intent to render a shape itself. 
• **Memory Management**: Removing a `Group` from your scene hides all of its nested children instantly, but it does not wipe them from your GPU memory. To completely delete objects, you must loop through the group's children and manually trigger `.dispose()` on their respective geometries and materials.  
