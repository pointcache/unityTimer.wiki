Welcome to the unityTimer wiki!
# WHY
I was working on this 
![](http://i.imgur.com/aLkBRod.jpg)
[https://www.youtube.com/watch?v=chZxUO4wGww](https://www.youtube.com/watch?v=chZxUO4wGww)
And realized i need some complex logic to achieve behaviors i need. So i made a class that allowed me to have that logic, like alternators and it stuck with me for a year. This is the refactoring of that class in a sense that i took all the things i lacked, and made it into extensible framework for complex timers.
It can work as a simple, customizeable and efficient alternative (no garbage generated, very small performance cost) 
to System.Timers , or can be extended to serve intricate and particular needs. 

UnityTimer is a simple timer manager that lets you have different types of timers.
* Timers are reused and never left to gc.
* To make new timer type just inherit TimerBehaviorBase and implement ITimerBehavior interface

Examples of possible configurations
![](http://i.imgur.com/3KabwIi.png)
[Scheme](https://docs.google.com/drawings/d/1LAk6MvXW621HoyMN-dUcCXwSfAfat4AnOqgmgldeaT8/edit?usp=sharing)

# Structure

* [[Timer]] class - Handles pooling under the hood and implements a container for DI behaviors.
   * [[TimerBehaviorBase]] - Base class, stores data used by most types of timers.
   * [[ITimerBehavior]] - Acts as DI, inherit to make your own timers.
* [[Timer_Behaviors]] - part of Timer class, split for better organization.

[[TimerHelper]] - Acts as a connection between unity Update loop and timers.
