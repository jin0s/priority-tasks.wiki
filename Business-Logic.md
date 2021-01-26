# business logic on sort
- there two types of tasks, todays tasks and previously deferred tasks

- today task with highest userWeight
- deferredTask with computedWeight
- rest of today's tasks
  - if a ranged date then return as lower priority
  - if lastDeferredDate is today don't return it 