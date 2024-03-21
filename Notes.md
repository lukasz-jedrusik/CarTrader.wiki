# 2024.03.21
- In Workflow service camunda handler, afrer pushing message to send notification and completing this service task, I should get current task from camunda and push message to rabbitmq with queue name as TaskName. Aproprieate service should recieve message from rabbitmq. For example Diagnostic service should subscribe message from DiagnosticQueue

# 2024.02.09
- Create entity to save completedTask `CamundaProcessId|CamundaTaskId|UserId|Time`
- Change primiary key in CarProcess as `CamundaProcessId`
- Create service Task in Camunda to set ParkingPlace


# 2024.02.06
- Workflow service should persistent data relation Carid|CamundaProcessId instead Cars service? That isn't bussines domain of Cars, rather of Workflow
- `StartProcessCommandHandler` in Workflow service should save items in db `CarId|CamundaProcessId|TaskId` after conplete task?
- TaskId should be returned from CamundaService before conplete action

- CompleteTask for Register Car task should be in service Cars `POST /cars/{carId}/register`
- That action shuold call `CompleteRegisterCarCommand` or `RegisterCarCommand`, handler should publish message to WorkflowService `{carId}`
- Question if should I save `CamundaProcessId` and `CamundaTaskId` in Cars service or Workflow service if in Workflow Service how assign these values? Probably not!


- Add Aspire as cloud-prod ready