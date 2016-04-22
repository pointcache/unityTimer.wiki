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
2. While timer was created we registered it in our pool.

3. Pool update loop is static and is called from TimerHelper

```csharp

public static void UpdateAllTimers()
        {
            int c = workingTimers.Count;
            //update all timers
            for (int i = 0; i < c; i++)
            {
                workingTimers[i].Update(Time.unscaledDeltaTime, Time.deltaTime);
            }
            c = toRemove.Count;
            for (int i = 0; i < c; i++)
            {
                workingTimers.Remove(toRemove[i]);
            }
            toRemove.Clear();
        }

```

It runs on each working Timer and calls Update

```csharp

void Update(float REAL_DELTA, float TIMESCALE_DELTA)
        {
            //first check for potential problems
            behaviorBase.CheckErrors();

            if (type == TimeDeltaType.TimeScaleDependent)
                behavior.Update(TIMESCALE_DELTA);
            else
                behavior.Update(REAL_DELTA);

            //Notify pool if we completed work
            if (behaviorBase.Completed)
            {
                OnStopped(this);
                return;
            }
        }

```

If [[ITimerBehavior]] notifies the system that it reached end, or if its killed using Destroy before time,
system will reset it and throw into the pool.


