h1. Multitasking Overview:

In YASDOE the TaskManager is a bit lower level than it is in RISC OS.  This is because it must handle preemptive multitasking, and task queuing.

YASDOE allows for a maximum of 256 total tasks, including 3 that are always allocated as part of the OS.



---
h2. Task Scheduling:

Task scheduling is very simple in YASDOE, taking advantage of the nature of most applications being written for cooperative multitasking.  If more than one task is currently in the active queue (more rare than you likely think) then the TaskManager performs normal preemptive switching 100 times per second in round robin fashion on the active queue, otherwise the current task is kept in.

There are 4 task queues:
* *Active Queue* : Contains tasks currently active.
* *Event Wait Queue* : Contains tasks waiting for an event.
* *Time Wait Queue* : Contains tasks waiting to wake on a specific time (such as in a WIMP_PollIdle call), this queue is kept sorted by time left, with soonest at the head of the list.
* *Back Wait Queue* : Contains tasks waiting for a background system task that is blocking to that task.

A task may be moved to the Event Wait queue by calling WIMP_Poll or WIMP_PollIdle (either by SWI or by the library call interface).  In the case of WIMP_PollIdle said task is also moved to the Time Wait Queue.

When a task makes a blocking system call that may take some time it may end up in the Back Wait Queue while the call spawns a task of its own to handle the call asynchronously to other tasks.  In some cases part of the time in the Back Wait Queue may be to a call having to complete from other tasks before handling the request of the most recent caller (so there can be multiple levels of blocking).

A task is moved from the Back Wait Queue to the Active Queue when it is no longer blocked.

A task is moved from the Event Wait Queue to the Active Queue when it has an event to process.

A task is moved from the Time Wait Queue to the Active Queue when its time to go active has passed (or is present).



---
h2. Task Preemption:

The TaskManager performs a task switch 100 times per second normally.  Task switching is disabled in the case of being in an SWI Handler.

If there is a task other than the current task in the active queue when the centasecond timer calls the TaskManager a task switch is performed, allowing the other task time to run.

Some system calls are able to start a background task to perform there operation, while blocking only the task that expects the call to block.  This is done by calling the library function BackProcess of the TaskManager's library interface, with the call specifying the task handle to block until done.