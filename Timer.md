You can say that any work in the system starts when you create new timer.

Start with 
```csharp
Timer.[someTimerType]
Timer.Countdown(1f, x=> Debug.Log("Start countdown");
```

This will initiate whole system.
1. TimerHelper gets created in scene, it relays Update message to static part of Timer class.
```csharp
public static Timer Countdown(float exitTime, Action<Timer> callback)
        {
            //We use getTimer, it tries to find already created Timer in the pool, or makes new one
            Timer timer = getTimer();
            //We inject our concrete behavior type, it also first looks in the pool of behaviors or makes new
            timer.SetBehavior<CountdownBehavior>();
            //we decorate our timer to the needs of the behavior
            timer.behaviorBase
                .SetFloats(exitTime, 0, 0, 0)
                .SetCallbacks(callback, null, null, null);
            //Initialize is part of implementation and is customizable 
            timer.behavior.Initialize();
            return timer;
        }
```

