# Interfaces
The interface and Dataflow diagrams are not flixed but should only be edited in consultation with the rest of the Team. 
## Global & Local Planner + Vehicle Control 
It's planned that in this iteration, the message from global planner could be directly interpretet from vehicle controller. The local planner is used enrich or alter the global planner data. The global planner provides a baseline of waypoint and information. The local planner uses  Therefore local and global planner uses the same message type for communication. Message types are definened in the following picture. 
![](https://github.com/ll7/paf21-1/blob/master/imgs/interfaces-and-dataflow.png)
### Global Planner: 
Subscribe:
- GPS Signal (Point, Orientation)
- Human Interface (Target Position)
- Driving Metadata (for Reinforcement learning)
- Recalculate new Route (send blocked Route)

Publish:
- Global route (Set of points, context) 

### Local Planner 
Subscribe:
- GPS Signal (Point, Orientation)
- Perception

Publish:
- Driving Metadata (for Reinforcement learning)
- Recalculate new Route (send blocked Route)
- Local route (Set of points, context) 

### Vehicle Control 
Subscribe:
- Local route (Set of points, context) 
- GPS Signal (Point, Orientation) 

Publish:
- Ackermann Signals

