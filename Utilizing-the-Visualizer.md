# Utilizing the Visualizer

This is an example of how to use the visualizer module to see a and modify a graphical representation of the simulation.

We will of course need to initialize Motus as normal, but before doing so, if the MotusVisualizer.dll file is not located in the same directory as the MotusCore.dll, be sure to set the module path from the core dll to the visualizer dll using the Motus class.

```csharp
static void Main(string[] args) {
    // Replace "../my/module/directory" with your actual path
    Motus.SetModulePath("../my/module/directory");    
    Motus.Initialize();
}
```

<br/>
If the path is correctly setup, the visualizer should start by itself. However, with the code as above, the program ends immediately after initialization!
We can stop that by adding a loop that keeps the program running. Lets also make it so that the when the visualizer window is closed, the whole program is shut down.

```csharp
static void Main(string[] args) {
    Motus.Initialize();

    while (MotusVisualizer.IsVisualizerActive()) {
    }

    Motus.Shutdown();
}
```

<br/>
Great. Now the visualizer should stay open.
If the window is looking either too small or too big, we can change the window size. However this has to be set before Motus.Initialize() is called!

```csharp
static void Main(string[] args) {
    MotusVisualizer.WindowSize = new Vector(1200, 800);
}
```

<br/>
It is getting boring looking at a blank screen! Lets get some stuff on there.
Lets create a couple of rigid bodies.

```csharp
static void Main(string[] args) {
    RigidBody.CreateRigidBody(Collider.CreateCircleCollider(2d), position: new Vector(10, 4));
    RigidBody.CreateRigidBody(Collider.CreateRectangleCollider(new Vector(1d, 3d)), position: new Vector(18, 8), initialAngularVelocity: 0.5d);
}
```

<br/>
Finally lets start tweaking what we want to be shown. There are multiple visualizations to play around with.

```csharp
static void Main(string[] args) {
    MotusVisualizer.ShowCollisionShapes = true;
    MotusVisualizer.ShowBoundingBoxes = true;
    MotusVisualizer.ShowRigidbodyOrigins = false;
    MotusVisualizer.ShowEdgeNormals = false;
    MotusVisualizer.ShowCollisionContactPoints = false;
}
```

<br/>
The finished code for this example ends up looking like this;

```csharp
static void Main(string[] args) {
    // Replace "../my/module/directory" with your actual path
    Motus.SetModulePath("../my/module/directory");    
    MotusVisualizer.WindowSize = new Vector(1200, 800);
    Motus.Initialize();    

    MotusVisualizer.ShowCollisionShapes = true;
    MotusVisualizer.ShowBoundingBoxes = true;
    MotusVisualizer.ShowRigidbodyOrigins = false;
    MotusVisualizer.ShowEdgeNormals = false;
    MotusVisualizer.ShowCollisionContactPoints = false;

    RigidBody.CreateRigidBody(Collider.CreateCircleCollider(2d), position: new Vector(10, 4));
    RigidBody.CreateRigidBody(Collider.CreateRectangleCollider(new Vector(1d, 3d)), position: new Vector(18, 8), initialAngularVelocity: 0.5d);

    while (MotusVisualizer.IsVisualizerActive()) {
    }

    Motus.Shutdown();
}
```

* **[Back to the top!](#Contents)**