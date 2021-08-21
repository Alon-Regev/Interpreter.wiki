thread.dll is a library which has 12 thread related functions and 3 thread and synchronization objects.
### content:
name|description
---|---
thread(func, args?, mode?)|Starts a new thread running a specific function. Can send args as a tuple. Can specify mode in creation ("join" or "detached") instead of doing so later. Returns a thread identifier.
joinThread(threadID)|Joins thread to calling thread.
detachThread(threadID)|Detaches thread.
joinAllThreads()|Joins all threads to calling thread (waits for all threads to finish).
<br/>|
mutex()|Creates a mutex. Returns a mutex identifier.
lock(mutexID)|Locks a mutex. Waits for mutex to unlock if needed.
tryLock(mutexID)|Locks a mutex if possible, otherwise continues. Returns whether the mutex was locked or not.
unlock(mutexID)|Unlocks a mutex.
<br/>|
conditionVariable()|Creates a condition variable. Returns a condition variable identifier (cvID).
wait(cvID)|Waits for condition variable notification.
notify(cvID)|Notifies one thread waiting for the condition variable.
notifyAll(cvID)|Notifies all threads waiting for the condition variable.

### notes
- Always join or detach a thread. Failing to do so could cause errors.
- You should lock and unlock mutexes in the same section, by the same thread.

### example
```
#include thread.dll
int m = mutex();

function threadFunction = (int id) =>
{
    foreach(int i, range(4))
    {
        lock(m);
        print(id, i);    // critical section. printing is a shared resource. It shouldn't be done by two threads simultaneously.
        unlock(m);
    };
};

// run threads
thread(threadFunction, (1));
thread(threadFunction, (2));
thread(threadFunction, (3));

// wait for all threads to finish
joinAllThreads();
```
output:
```
0
1
0
0
1
2
1
3
2
2
3
3
```