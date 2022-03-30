# Speed State Machine

This component makes sure to transition the acceleration beheaviour based on the the input from the Prec)eption layer.
To accomplish this the state machine uses the states [ACCEL, BRAKE, KEEP]. A input in form of a Sensor Fusion called SpeedObservation delivers input information to  the Speed State Machine where a transition Function will determine the next State.

## Speed State Machine
![The State Machine](https://github.com/ll7/paf21-1/blob/master/imgs/Statemachine.PNG)

## Speed Observation