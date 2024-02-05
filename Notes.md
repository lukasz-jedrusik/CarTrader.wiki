- `StartProcessCommandHandler` in Workflow service should save item in db `CarId|CamundaProcessId|TaskId`?

- CompleteTask for Register Car task should be in service Cars `POST /cars/{carId}/register`
- That action shuold call `CompleteRegisterCarCommand` or `RegisterCarCommand`, handler should publish message to WorkflowService `{carId, processId, taskId}`
- Question if should I save `CamundaProcessId` and `CamundaTaskId` in Cars service or Workflow service if in Workflow Service how assign these values?