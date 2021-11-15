# Global Planer

## First Draft Global Planner
The global planer consists of the path Provider, Map Manager and a reinforcement learing part.  
![](https://github.com/ll7/paf21-1/blob/master/imgs/Global%20Planer.png)

### Path Provider: 
Plans the route from the Start position to the destination with the given weighed edges from the Map Manager. After calculation the shortest path it sends the Route Info to the local planer. 

### Map Manger: 
Saves and calculate weighed Edges and Route info and provide the map for Path Provider. 


### Input 
- GPS
- Opendrive Map 
- Landmarks 
- Start/ Destination Position
- Map Update 
- Blocked Routes

### Output
- Route Info (Position, ...)
