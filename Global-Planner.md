# Global Planner

## First Draft Global Planner
The global planner consists of the path Provider, Map Manager and a reinforcement learning part.  
<img src="https://github.com/ll7/paf21-1/blob/master/imgs/Global%20Planer.png" alt="" width="600"/>

### Path Provider: 
Plans the route from the Start position to the destination with the given weighed edges from the Map Manager. After calculation the shortest path it sends the Route Info to the local planner. 

### Map Manger: 
Saves and calculate weighed Edges and Route info and provide the map for Path Provider. 

### Reinforcement learning

_Planned for later sprints_

In every step the weight of a lanelet will be updated. Depending on the actual traffic situation and traffic light situation. 

### Input 
- GPS
- Opendrive Map 
- Landmarks 
- Start/ Destination Position
- Map Update 
- Blocked Routes

### Output
- Route Info (Waypoints, actual-lane, possible-lanes, legal-speed, dist_next_Traffic_Light, end_of_Road_section)
