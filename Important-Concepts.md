Fabricate is crafted to ensure as much freedom is 
## Tasks
Tasks form the lowest level of action in Fabricate. Tasks have the following properties:
* **Inputs** Each task has a required and optional set of inputs that it expects, passed through a hash table. 
* **Conditions** The required conditions that trigger this task. It could be, perhaps, that there are certain inputs met, or that an in-game event occurs. Essentially, it subscribes to events and is triggered when they occur.
* **Actions** This is the actual action that the task performs, passing on its outputs as inputs to the next task.