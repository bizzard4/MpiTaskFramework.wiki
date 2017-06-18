# Task flow
One big feature of this framework is the capability to easily work on the flow of a program. To do so, we use 2 features: 

1) wait and signal loop 
2) task flow strategies.

## Wait and signal
This loop is responsible to wake-up task that were put to sleep using message_notify. The loop will signal each task with messages in the Q. We used this technique to remove de possiblity for a task to go to sleep, but never wake-up (a deadlock). 

## Flow strategies
Each task can call strategies when needed. The programmer is responsible to use the right strategy at the right time.

**Message_wait** : This strategy yield the cpu. In the LocalRepReq example, the client will use this strategy because the server probably did not have the time to process the request just after the send.

**Message_notify** : This strategy will put the task to sleep if there is no message in the Q. Use this strategy just before receiving a message that could take a very long time to build. Do not use message_wait for this case because the task will go back to execution and still may not have any message in the Q, leading to busy looping.

**Message_immediate** : This strategy simply return true if there is no message in the Q. This strategy can be used for task that want to periodically check if any message is present.

## Good practices
1) When writing the program for the first time, do not use any strategy. Instead, finish the program and then use strategies to optimize the task flow.
2) Do not try to use a strategy for each send/receive call. As a rule of thumb, long wait ahead -> notify, if another has to run for this task to finish -> wait.

## Warning
Performance goes down very fast if the wrong strategy is used.