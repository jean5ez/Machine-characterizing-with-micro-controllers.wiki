Adaptive DC motor control
by Jean Fivaz


Summary
DC motor control which models the system by itself and paves the way to plug and play motor control and condition monitoring.


Documentation
Predictive control requires a reasonable model of the system being controlled.

DC machines are simple enough to characterize, but to remove the characterizing and parameter adjustment phase, we pass the job of characterizing the system to the Arduino and this it does in the first fraction of a second of the first control task.  The model is saved and used repeatedly for two purposes.

1. Predictive control.  A required future state is substituted in the model to provide the voltage that needs to be applied next.  As long as the model is accurate enough, this means no overshoot, no step response, better syncing of speed with no steady state errors or oscillations.
2. Constant re-characterizing is done in order to check the current system against the previously acquired model.  This provides a means to monitor the system:
 a. Change in resistance may indicate worn brushes.
 b. Change in friction coefficient may indicate added friction and bearing wear.
 c. Change in the moment of inertia may indicate load changes.
 d. Parameter changes can, therefore, raise a notice or alarm state to alert maintenance personnel of the issue.


Characterizing is performed by implementing a simple least squares method to find the characteristic parameters of the well-known state equations for DC machines.

The controller can take over all of the above.  You then only need to provide control goals:
1. Position control
2. Speed control
3. Torque control
4. Current limits
5. Acceleration limits
6. Speed or acceleration profiles against the position, etc
7. And rules about when to do what.


All this can be yours without prior knowledge of what poles or zeros are.




 