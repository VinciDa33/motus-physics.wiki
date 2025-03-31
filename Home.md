# PhysiXSharp Wiki

Welcome to the **PhysiXSharp** Wiki! This library is a **modular 2D physics system** built with **Separating Axis Theorem (SAT) collision detection** and **impulse-based physics solving**.

## Features

- **Modular Design** – Easily extend and customize the physics system.
- **SAT Collision Detection** – Robust and efficient collision detection for convex shapes.
- **Impulse-Based Physics** – Realistic motion handling for dynamic bodies.
- **Broad-Phase Optimization** – Improves performance by reducing unnecessary collision checks.
- **Rigid Body Simulation** – Supports both linear and angular velocities and rotations.
- **Build in Event System** - Subscribe to events to run custom logic when collisions are detected.

## Quick Start

To start using PhysiXSharp, follow these steps:

1. **Install the Library**

   Download the PhysiXSharp.Core dll and place it anywhere within your project. Make sure to reference it in your IDE of choice.

2. **Initialize the Physics System**
   ```csharp
   PhysiX.Initialize();
   ```
3. **Create and Add Bodies**
   ```csharp
   //Create 2 new rigid bodies with colliders, initial positions and initial velocity
   Rigidbody bodyA = Rigidbody.CreateRigidbody(Collider.CreateCircleCollider(1d), position: new Vector(5, 5), initialVelocity: new Vector(1, 0));
   Rigidbody bodyN = Rigidbody.CreateRigidbody(Collider.CreateRectangleCollider(new Vector(1.5, 1)), position: new Vector(10, 5), initialVelocity: new Vector(-1, 0));
   ```
4. **Subscribe to a Collision Event**
   ```
   bodyA.OnCollisionEnterSubscribe(manifold => {Console.WriteLine($"Collision between {manifold.RigidbodyA.Id} and {manifold.RigidbodyB.Id});});
   ```


## Documentation

- [Installation Guide](./Installation)
- [Documentation](./Documentation)
- [Examples & Tutorials](./Examples)

<!-- 
## License

PhysiXSharp is licensed under the [MIT License](./LICENSE). -->