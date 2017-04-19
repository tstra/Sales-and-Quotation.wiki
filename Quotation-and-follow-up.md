The Project WBS form helps to create the Work breakdown structure (WBS) (task and their estimates) for the project and its subprojects on the stage of the Project quotation (it is not possible to create subprojects and their WBS on the standard WBS form). 

## Project WBS parameters 
 
A user can setup behavior of the Project WBS functionality on the **Project management and accounting parameters form**. 

_Project management and accounting – Setup - Project management and accounting parameters_  

Open the **Project WBS tab**

There are the next parameters on the **Set up Project WBS group**: 

* The Update estimate lines parameter controls what happens to existing estimate lines on tab Estimates when you change Line property in Project information form: 
* * Never: Line property is not changed on estimate lines when changing line property 
* * Always: Line property is always changed on estimates lines when changing line property. If you also choose to update subprojects, then line property will be changed on estimate lines on this subproject as well. 
* * Prompt: You will get a choice in the Update estimate lines checkbox in the Update subproject prompt. If you choose Yes, the line property will be changed on estimate lines. Default on prompt is No. 
 
* The Mandatory template on top project checkbox, which you can select to set project template mandatory for the top project. This can be done to ensure the subprojects inheriting the correct information from the top project when created. 
 
* The **Create task checkbox** controls task creation and navigation. 
 
* * If the parameter is set to Yes, then a Task will be created automatically with the same name as the project. This parameter can be used if you do not want estimates on the root tasks (project level), meaning only on task levels. Also, when a user changes projects, then the focus will be on the first task. 
 
* * If the checkbox is set to NO, so when a user changes projects, then the focus will be on the root task.
 
![Picture 1](https://github.com/tstra/PP-documents/blob/master/Feature%202274%20pic%201.png)