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

We can see that main thread is blocking by `ActivityThread.handleStopActivity` -> `QueuedWork.waitToFinish` -> `SharedPreferencesImpl$EditorImpl.run`. By looking at the source code for SharedPreference you will find that the `QueueWork` is an internal queue used by SharedPreference write operations like `apply()`. At some points in the app, main thread will wait for all queued write to be done.

If the IO on the device is slow enough or there is some work blocking IO, the above ANR will happen. One example of slow IO work is fsync as shown in this [StackOverflow thread](https://stackoverflow.com/questions/36905415/how-to-analyze-anr-in-sharedpreferences):

```
"pool-1-thread-1" prio=5 tid=10 SUSPENDED
| group="main" sCount=1 dsCount=0 obj=0x41ca62e0 self=0x6034b008
| sysTid=4246 nice=0 sched=0/0 cgrp=apps handle=1612996584
| state=S schedstat=( 189967314 218846863 555 ) utm=15 stm=3 core=2
#00  pc 00021af0  /system/lib/libc.so (__futex_syscall3+8)
#01  pc 0000f0b4  /system/lib/libc.so (__pthread_cond_timedwait_relative+48)
#02  pc 0000f114  /system/lib/libc.so (__pthread_cond_timedwait+64)
#03  pc 000566e7  /system/lib/libdvm.so
#04  pc 00056ca9  /system/lib/libdvm.so (dvmChangeStatus(Thread*, ThreadStatus)+34)
#05  pc 0005115f  /system/lib/libdvm.so (dvmCallJNIMethod(unsigned int const*, JValue*, Method const*, Thread*)+406)
#06  pc 00029960  /system/lib/libdvm.so
#07  pc 00030dec  /system/lib/libdvm.so (dvmMterpStd(Thread*)+76)
#08  pc 0002e484  /system/lib/libdvm.so (dvmInterpret(Thread*, Method const*, JValue*)+184)
#09  pc 000635b9  /system/lib/libdvm.so (dvmCallMethodV(Thread*, Method const*, Object*, bool, JValue*, std::__va_list)+336)
#10  pc 000635dd  /system/lib/libdvm.so (dvmCallMethod(Thread*, Method const*, Object*, JValue*, ...)+20)
#11  pc 000582bb  /system/lib/libdvm.so
#12  pc 0000d2c0  /system/lib/libc.so (__thread_entry+72)
#13  pc 0000d458  /system/lib/libc.so (pthread_create+240)
at libcore.io.Posix.fsync(Native Method)
at libcore.io.BlockGuardOs.fsync(BlockGuardOs.java:97)
at java.io.FileDescriptor.sync(FileDescriptor.java:74)
at android.os.FileUtils.sync(FileUtils.java:154)
at android.app.SharedPreferencesImpl.writeToFile(SharedPreferencesImpl.java:597)
at android.app.SharedPreferencesImpl.access$800(SharedPreferencesImpl.java:52)
at android.app.SharedPreferencesImpl$2.run(SharedPreferencesImpl.java:511)
at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1112)
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:587)
at java.lang.Thread.run(Thread.java:841)
```

Here is a detailed explanation of how the codes work in Android N (codes is taken from [https://android.googlesource.com/platform/frameworks/base/+/nougat-mr1-release/core/java/android/app/SharedPreferencesImpl.java](https://android.googlesource.com/platform/frameworks/base/+/nougat-mr1-release/core/java/android/app/SharedPreferencesImpl.java)):

**[SharedPreferencesImpl.java]**
```
public void apply() {
    // This triggers save all changes in this editor to the in memory key-value map.
    // The return value is a MemoryCommitResult instance that can be used to listen for
    // when is the disk write done.
    final MemoryCommitResult mcr = commitToMemory();
    
    // This is a Runnable that waits for the above mcr being written to disk.
    final Runnable awaitCommit = new Runnable() {
            public void run() {
                try {
                    mcr.writtenToDiskLatch.await();
                } catch (InterruptedException ignored) {
                }
            }
        };

    // The above Runnable is added to the QueuedWork.
    // QueueWork is a static queue that stores all apply infos.
    QueuedWork.add(awaitCommit);

    // A Runnable that waits for awaitCommit to be done and then remove it from QueuedWork.
    Runnable postWriteRunnable = new Runnable() {
            public void run() {
                awaitCommit.run();
                QueuedWork.remove(awaitCommit);
            }
        };

    // This is the actual places that schedule to write the memory commit result to disk.
    // It's also provided with the postWriteRunnable which will remove the awaitCommit
    // Runnable from QueuedWork when the disk write is done.
    SharedPreferencesImpl.this.enqueueDiskWrite(mcr, postWriteRunnable);
    
    // Okay to notify the listeners before it's hit disk
    // because the listeners should always get the same
    // SharedPreferences instance back, which has the
    // changes reflected in memory.
    notifyListeners(mcr);
}
```

So what is does is pretty simple: It calls `commitToMemory()` to commit the changes into memory and uses `enqueueDiskWrite()` to enqueue the memory changes for a disk write. It also offers `QueuedWork` a Runnable that can listen for when the disk wrtie is done, and uses a post write Runnable to remove it from QueueWork.

For comparasion we can also take a look at `commit()` method:

> TODO

## How to Fix

> TODO

***

Note that this issue is fixed in Android O.

> TODO: Add references to the code changes.