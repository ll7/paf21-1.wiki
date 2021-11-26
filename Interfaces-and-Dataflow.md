# Interfaces

## Global & Local Planner + Vehicle Control 

### Global Planner: 
**Subscribe: **
- GPS Signal (Point, Orientation)
- Human Interface (Target Position)
- Driving Metadata (for Reinforcement learning)
- Recalculate new Route (send blocked Route)

**Publish:**
- Global route (Set of points, context) 

### Local Planner 
**Subscribe: **
- GPS Signal (Point, Orientation)
- Perception

**Publish:**
- Driving Metadata (for Reinforcement learning)
- Recalculate new Route (send blocked Route)
- Local route (Set of points, context) 

### Vehicle Control 
**Subscribe:**
- Local route (Set of points, context) 
- GPS Signal (Point, Orientation) 

**Publish:**
- Ackermann Signals

![](https://github.com/ll7/paf21-1/blob/master/imgs/interfaces-and-dataflow.png)