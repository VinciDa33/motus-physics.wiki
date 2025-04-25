# Time | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**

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

This class handles time-related functionalities in the simulation, including simulation time scaling, time steps, and elapsed time. It allows manipulation of the simulation speed and tracks the progression of time during the simulation.

***
<br/>

## Attributes

### TimeScale  
The simulation timescale. Change this value to speed up, or slow down the simulation.
The timescale is 1 by default.  
```csharp
public double TimeScale
```
> [!CAUTION]
> Changes in timescale might have an impact on the simulation quality and precision.
***
  
### SimStep  
The number of simulation steps that have been run so far.  
```csharp
public int SimStep { get; internal set; }
```
***

### ElapsedTime  
Time in seconds since the simulation was initialized.  
```csharp
public double ElapsedTime { get; internal set; }
```
***

### DeltaTime  
The most recent time between Motus update calls.  
```csharp
public double DeltaTime { get; internal set; }
```
***

### FixedDeltaTime  
The most recent time between physics step calls.  
```csharp
public double FixedDeltaTime { get; internal set; }
```
***

### FixedTimeStep  
The fixed time for each physics step.  
```csharp
public double FixedTimeStep { get; internal set; }
```
***

### LastStepMilliseconds  
The time spent completing the last physics step in milliseconds.  
```csharp
public double LastStepMilliseconds { get; internal set; }
```
***

* **[Back to the top!](#Contents)**
