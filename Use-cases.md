# General use case

**1.** The participant sits in from of the stimuli PC and opens the app to start with the experiment.

**2.** The participant window opens. If there is an active session, the information is shown, otherwise the form is empty. 

**2.a.** The participant fills in the form (ID, GROUP) of the participant window to continue with the experiment.

> Note: None input can be empty to continue with the experiment.  
> Note: Continuing with the experiment creates a participant session file to maintain the status of the participant.  
> Note: If the ID already exist in the system, the system should warn the user and suggest using the action for loading the participant’s information (experiment session).

**2.b.** The participant loads his/her information. The system shows the status of the participant with regard the experiment in the same window. The participant continues with the experiment.

> Note: If there is a participant already loaded, lading a new participant will change the active participant.

**2.c.** The participant exits the experiment run. The application ends.

**3.** The description of the system is shown in the system window.

> Note: The first experimental system’s code shown is for the warm-up system. The following systems are shown randomly.

**3.a.** The participant reads it and chooses to see the comprehension tasks for that system.

**3.b.** The participant decides to go back with the intention of exit the experiment and continue later. [-> 2]

**4.a.** The participant reads the tasks in the task window to have a reason to read the code. To complete the tasks, the participant should read the code in order to answer the questions. The participant chooses to read the code.

> Note: The computer randomly chooses the task the first time a task.  
> Note: The submission action should be disabled the first time a task is shown. He/She cannot submit the task without reading the code.  
> Note: There are 4 tasks for each system.

**4.b.** The participant completes the tasks by submitting his/her answer.

> Note: If the participant submits the last task, the system shows a message saying the experiment has finished.

**5.** The participant read the code by navigating it in the code viewer window. When the participant believes know the answer or part of the answer, or need to re-read the questions, he/she could go back to the tasks description windows.

> Note: The first time the code is to be shown for a participant, the code viewer window only shows the list of files of the system and waits the participant’s click on one of the files to show the code.  
> Note: The list is randomly ordered. The randomly ordered list is always the same for the same participant and same system.  
> Note: The system tracks the participant’s gaze on the text area where the code appears.  
> Note: The system tracks the scroll bar displacement.  
> Note: The system tracks the file switching during participant's navigation of source code.  
> Note: The code viewer window should remember each file’s scroll displacement position to place the code in the position left in its last read.
