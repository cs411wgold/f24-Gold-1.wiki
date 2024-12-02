**Author:** Gabby Ramirez & Reggie Pinder

# Knowtime Calendar
The Calendar Feature is an integral part of the KnowTime application, designed to help users visualize assignments, tasks, and deadlines in an organized, date-specific format. Assignments are automatically fetched from the backend and displayed on the calendar based on their due dates. The feature provides an interactive interface to view details and navigate seamlessly.
![calendar](https://github.com/user-attachments/assets/1cfa7c18-d475-4cf9-b745-6f55211f6c6e)


# Features
1. Display Assignments
Description: Assignments are displayed on the calendar under their respective due dates.
Dynamic Content: The assignment data is fetched from the backend API and updated dynamically on the calendar.
Clickable Assignments: Assignments with associated links (parsed from their descriptions) allow users to directly navigate to the relevant page.

2. Integration with Backend
API: The calendar fetches assignment data from the backend endpoint:
http://127.0.0.1:8000/assignments/

3. Data Parsing: The API provides assignment details such as:
id: Unique identifier for the assignment.
name: Assignment title.
description: Contains links to assignment resources.
due_date: Date when the assignment is due.

4. Interactive Elements
Previous and Next Navigation: Buttons allow users to navigate between months.
Dynamic Task Adding: Tasks can be added manually for specific dates and saved locally or to the backend.
Color-Coded Tags: Tags can be associated with assignments, and the calendar dynamically reflects the tag’s color on the respective date.

# User Flow
![calendar1](https://github.com/user-attachments/assets/dfa14fa5-6214-4527-8737-c88a4b421cc6)
1. Knowtime navigation bar.
2. The calendar is found within the Study tab of the navigation bar.
3. Assignments are from registered classes are automatically populated.
4. Navigate across months to see future or past assignments. 

Loading Assignments:
Assignments are fetched from registered courses when the page loads.
Due dates are mapped to the correct days on the calendar.

Displaying Assignments:
Assignments with valid links are displayed as clickable text.
Assignments without valid links appear as plain text.

Viewing Assignment Details:
Clicking on an assignment opens the related page if a valid link exists.
Users can view or modify additional task details.

# Adding a Task
Students can manually add tasks to their calendar by clicking the space within the date they desire to add the task to. 
![calendar2](https://github.com/user-attachments/assets/e5bb6424-cc00-44aa-aac5-ea2e49f0b18c)
1. Enter a task description.
2. Enter a start time for the task.
3. Enter an end time for the task.
4. Close the task modal and not create a task.
5. Add the task to the calendar.

After a task is added to the calendar it is saved and can be deleted at any time. 
![Calendar4](https://github.com/user-attachments/assets/4ef2cb01-c68a-45aa-ae1a-b20cff960d12)
