**Creating Threads:**
* 2 ways to create a thread in java 
* by extending thread class or by implementing runnable interface and override the run() method.
* when we call t.start() then it starts behaving as a thread.
* t.start() will invoke run() method(as part of java implementation) and no guarantee that thred will start immediately.

**Thread States**
* assigned by thread scheduler
* NEW  -> when created new thread object using (Thread t = new Thread())
* RUNNABLE - > when t.start() is invoked.When thread is in runnable state it's not executing the run method but it's ready to run.
* RUNNING STATE -> When thread starts execution.
* when Thread is in new, runnable and running states thread is said to be active and alive.
* when thread finish run() method thread is in dead state and you cannot use t.start() again on this object once thread is dead.
* SLEEP - goes to sleeping state when use sleep method
* WAIT
* BLOCKED 

**Sleep():-**
* used to stop executing the running thread for a particular period of time.
* accepts time in milliseconds and throw interrupted executing.
* no guarantee thread go to sleep for specific time and go to sleep state immediately.
* once sleep state is complete, thread can move to the runnable or running state.

**InterThread Communication:**
* All about synchronized threads to communicate with each other.
* Mechanism in which a currently running thread is paused running in it's critical section and allowed other thread to enter in the same critical section to be executed.
* implemented by wait(),notify() and notifyAll methods of object class.

**Wait():-**
* causes the current thread to wait(release the lock) until another thread invoke the notify() or notfiyAll() method for this object or specific amount of time has elapsed.
* method of object class and non static method.

* notify() - method of Object class and used to wakes up a single thread that is waiting on object monitor.
* notifyAll - method of Object class and used to wakes up all threads that are waiting on object monitor.
* Interrupt():- used to interrupt a thread which is in sleep state.

**Thread Priorities:**
* all thread carry normal priority unless specified.
* priorities can be specified from 1 to 10 where 10 -> higher 5-> normal 1-> lowest
* thread with highest priority will be given preference in execution and no guarantee it will be in running state the moment it starts.
* Always currently executing thread will have high priority than threads that are in thread pool.
* Priorities should be set before the start() method is invoked.
* setPriority() - used to set priorities on the thread object.

**Yield()**
* actually a static method and tells the currently running thread to give chance to other threads with equal priority in the thread pool.
* makes currently executing thread to runnable state - do not tell to go to sleep, wait or blocked state.
* no guarantee that yield() will make the currently executing thread to runnable state.

**Join():**
* used to indicate that the currently running thread should run after the thread on which join in invoked completes.
* guarantee that the currently running thread will stop it's execution and will run after the joined thread completes.

**Thread Safety:**
* Synchronization is the tool using which we can achieve thread safety, JVM guarantees that synchronized code will be executed by only one thread at a time. java keyword synchronized is used to create synchronized code and internally it uses locks on Object or Class to make sure only one thread is executing the synchronized code.
* Thread that is trying to access the code that is marked as synchronized should acquire lock from the object.

**Deadlock:**
* when two or more threads are waiting for each other to release lock and get stuck for infinite time, situation is called deadlock . It will only happen in case of multitasking.
* use ordering access to resolve dead lock issue.

* stop(),suspend(),resume() and destroy() are deprecated methods instead use sleep or interrupt()