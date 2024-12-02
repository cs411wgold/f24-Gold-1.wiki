**Authors:** Reggie Pinder

# Knowtime Task Board
The Task Board is a dynamic and interactive feature in KnowTime that empowers users to effectively organize and prioritize their tasks, assignments, and responsibilities. It acts as a centralized workspace where students can visually manage their academic workload, ensuring that nothing slips through the cracks.

![taskboard1](https://github.com/user-attachments/assets/19ac2e0a-2f14-497d-a7d4-7c7cefd2d0ec)

1. KnowTime's header for logged in students. Users are able to access KnowTime's other features from here.
2. To access the Task Board page, click on the Study drop down menu located on KnowTime's header. After clicking on Study, the drop down menu will open displaying the Timer button. Clicking on the Task Board button will redirect the user to the Timer page.
3. This is how to access the Assignments pulled from Canvas API.
4. This is where New assignments are populated after selecting a task.
5. After a task is populated, this is how to add a tag associated with the task.

# Selecting an Assignment

Assignments pulled from Canvas API are seamlessly integrated into the Task Board. Users can select assignments to add to the Task Board, where they appear in the "New" column by default.

# Adding Tasks

Navigate to the Task Board and click the "Add Assignment" button. A list of all assignments in each registered class is now available.
![taskboard2](https://github.com/user-attachments/assets/0b10ce31-5a07-43f8-8d54-bb7036f6ad0d)
1. Select an assignment
2. The selected assignment will populate here.
3. Click here to add the assignment to the task board.
4. Click here to close the modal and not add an assignment.

![taskboard3](https://github.com/user-attachments/assets/bc5cc28f-9846-41a8-8154-aa5ad6c38f49)
Tasks on the Task Board are divided into columns based on their status (e.g., "New," "In Progress," "Completed"). Tasks can be dragged and dropped between columns to reflect their progress. 

# Updating Task Status

Drag and drop tasks between columns to update their status. For example, move a task from "New" to "In Progress" as you begin working on it. The interactive drag-and-drop feature allows users to seamlessly update task statuses, which are automatically saved in the backend. Every task created, updated, or deleted on the Task Board is synchronized with the backend, ensuring data consistency and persistence. Tasks are saved in the database, allowing users to access their updated Task Board across devices.
![taskboard4](https://github.com/user-attachments/assets/21b6b226-68bb-4b95-85b9-625278311cac)

# Tagging Task
Users can assign color-coded tags to tasks for better categorization. The background of a task changes to match the color of its selected tag, providing a visually appealing and intuitive way to organize tasks.
![taskboard5](https://github.com/user-attachments/assets/d0934631-ff03-49eb-ad68-706be214ee49)
1. This is the area students enter a tag name.
2. This is where students can link the tag to an assignment on the task board.
3. Students can select the color of the tag.
4. When a tag is saved the assignment is updated with the corresponding color on the task board.
5. This is the option to close the tag modal and not add a tag.

After adding a tag the task board is updated.
![taskboard6](https://github.com/user-attachments/assets/915af0a0-1392-4096-9548-9e56a80223ff)

# Editing Tag
Users can edit any tag made and the changes are updated to the database.

![taskboard7](https://github.com/user-attachments/assets/11503fd6-42dc-4bc1-a27e-20ae5913042a)
1. This is the tag name.
2. Click this button to edit the tag name.
3. This is the area to edit the tag name.

Tag name is changed from "Study" to "Lab."
![taskboard8](https://github.com/user-attachments/assets/1205e68b-92c7-4393-b28e-a2a379736031)
![taskboard9](https://github.com/user-attachments/assets/b0701f64-f222-4f7b-a4f6-9d120cf4baaa)

# Deleting Tag
Users can delete a tag and the changes are updated to the database.
![taskboard10](https://github.com/user-attachments/assets/2f96e1ae-2042-42a0-b7e7-ca120cd43eaa)
A confirmation is required when deleting a tag.
![taskboard11](https://github.com/user-attachments/assets/0ae6b37d-d3a6-4775-aa0f-4de5045b722f)
After a tag is deleted, the tag color on the task board is removed. 
![taskboard12](https://github.com/user-attachments/assets/45fa8766-db54-4783-8709-7222184ba7a5)

# Removing Task
Click the "Delete" button on any task to remove it from the board and database.
![taskboard13](https://github.com/user-attachments/assets/0c1e1fc3-f95f-4331-96d1-a20717101248)
After deleting a task, the task board is updated. 
![taskboard14](https://github.com/user-attachments/assets/3ba544fa-2163-4478-9708-1f13dda34859)
