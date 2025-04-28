# MotusVisualizer | _Static Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**
* **[Methods](#Methods)**

***
<br/>

## Relations

### Extends:
None

### Implements:
None

***
<br/>

## Description

Controls visualization of the physics simulation, including rendering rigidbodies, bounding boxes, normals, and other debug information.  
Must be configured before `Motus.Initialize` is called.

***
<br/>

## Attributes

### DoVisualization  
Whether the visualizer should be started or not. Must be set before initialization.
Default is true.
```csharp
public static bool DoVisualization;
```
***

### WindowSize  
The window size for the visualizer in pixels. Must be set before initialization.
Default is 800x600
```csharp
public static Vector WindowSize;
```
***

### PixelsPerMeter  
Defines how many pixels represent one meter in the visualization.
Default is 25.
```csharp
public static int PixelsPerMeter;
```
***

### ShowPhysicsStepCalculationTime
> [!CAUTION]
> Displaying text will sometimes cause memory issues with SFML (Library used for graphics) which can cause a fatal crash.

Whether to display physics step calculation time on the visualizer.  
```csharp
public static bool ShowPhysicsStepCalculationTime;
```
***

### ShowCollisionShapes  
Whether to render collision shapes.  
```csharp
public static bool ShowCollisionShapes;
```
***

### ShowBoundingBoxes  
Whether to render axis-aligned bounding boxes.  
```csharp
public static bool ShowBoundingBoxes;
```
***

### ShowRigidbodyOrigins  
Whether to render rigidbody origin points.  
```csharp
public static bool ShowRigidbodyOrigins;
```
***

### ShowEdgeNormals  
Whether to render edge normals.  
```csharp
public static bool ShowEdgeNormals;
```
***

### ShowCollisionContactPoints  
Whether to render collision contact points.  
```csharp
public static bool ShowCollisionContactPoints;
```
***
<br/>

## Methods

### Shutdown  
Signals the visualizer to shut down and stop rendering.  
```csharp
public static void Shutdown()
```
***

### IsVisualizerActive  
Returns whether the visualizer thread is still alive (i.e., running).  
```csharp
public static bool IsVisualizerActive()
```
***

### GetViewportSizeInMeters  
Returns the size of the viewport in meters, based on window size and pixels per meter.  
```csharp
public static Vector GetViewportSizeInMeters()
```
***
<br/>

* **[Back to the top!](#Contents)**
