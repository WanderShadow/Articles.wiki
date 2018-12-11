## The Issue
When using SharedPreference you will probably see the following ANRs:

```
at java.lang.Object.wait(Native Method)
- waiting on <>
at java.lang.Thread.parkFor(Thread.java:)
at sun.misc.Unsafe.park(Unsafe.java:)
at java.util.concurrent.locks.LockSupport.park(LockSupport.java:157)
at java.util.concurrent.locks.AbstractQueuedSynchronizer.parkAndCheckInterrupt(AbstractQueuedSynchronizer.java:813)
at java.util.concurrent.locks.AbstractQueuedSynchronizer.doAcquireSharedInterruptibly(AbstractQueuedSynchronizer.java:973)
at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquireSharedInterruptibly(AbstractQueuedSynchronizer.java:1281)
at java.util.concurrent.CountDownLatch.await(CountDownLatch.java:202)
at android.app.SharedPreferencesImpl$EditorImpl.run(SharedPreferencesImpl.java:363)
at android.app.QueuedWork.waitToFinish(QueuedWork.java:88)
at android.app.ActivityThread.handleStopActivity(ActivityThread.java:3948)
at android.app.ActivityThread.access$1100(ActivityThread.java:)
```

We can see that main thread is blocking by `ActivityThread.handleStopActivity` -> `QueuedWork.waitToFinish` -> `SharedPreferencesImpl$EditorImpl.run`. By looking at the source code for SharedPreference you will find that the `QueueWork` is a internal queue used by SharedPreference write operations like `apply()`. At some points in the app, main thread will wait for all queued wrtie to be done, and causes this ANR.

> TODO: Add detailed code explaination here.

## How to Fix

> TODO

***

Note that this issue is fixed in Android O.

> TODO: Add references to the code changes.