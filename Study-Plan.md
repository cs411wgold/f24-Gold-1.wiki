**Author:** Gabby Ramirez

A unique feature offered by KnowTime is its personalized study plan.  KnowTime's study plan will be generated based on different student information such as grades, assignment due dates, exam dates, and spans of times blocked off on KnowTime's calendar feature.  The study plan will also consider similarly tagged tasks from KnowTime's task board feature and amounts of time studying those tagged items with KnowTime's timer feature.  After reviewing this information, KnowTime will generate a personalized study plan taking these factors into account while also ensuring that the student will take adequate breaks.  All users will receive a generic study plan upon signing up.

KnowTime hopes that with this study plan, students will be able to learn about goal setting, time management, and prioritization of tasks.

To learn more about the features that help contribute to generating the study plan, please visit one of the following pages:
* [Calendar][calendar]
* [Task Board][task]
* [Grade Tracker][grade]
* [Pomodoro Timer][pomodoro]

[calendar]:https://github.com/cs411wgold/f24-Gold-1/wiki/Calendar
[task]:https://github.com/cs411wgold/f24-Gold-1/wiki/Task-Board
[grade]:https://github.com/cs411wgold/f24-Gold-1/wiki/Grade-Tracker
[pomodoro]:https://github.com/cs411wgold/f24-Gold-1/wiki/Pomodoro-Timer

**Disclaimer:** For this prototype, the study plan is simulated and not connected to the other features like it would be in the Real World Product.

***

### Study Plan Example
Upon clicking on the Study Plan button in the header, the following screen will be displayed.  Areas of interest are highlighted by a red box and red number. Information on each area will be described next to their corresponding number.
![studyplan1](https://github.com/user-attachments/assets/ef84d0fd-7e4b-4ae0-b867-7f5419b956a6)
1. KnowTime's header for logged in users. Users are able to access KnowTime's other features from here.
2. To access Knowtime's Study Plan page, click on the Study drop down menu located on KnowTime's header. After clicking on Study, the drop down menu will open displaying the Study Plan button. Clicking on the Study Plan button will redirect the user to the Study Plan page.
3. This card will only be available on the prototype. Here the user can view different examples of study plans.
4. Following the title for the page and study plan examples is the study plan itself.  The study plan consists of a weekly calendar view starting with Monday and ending with Sunday.  The time of day runs down the left side of the weekly calendar and is broken into 30 minute intervals.  Time is also listed in 24-hour clock.

***

### Study Plan Events
The study plan uses different colors and images to represent different "events" on the calendar.  Events include study sessions, meetings, courses, break times, and blocked off times.  An example of each is shown below.
![studyplan2](https://github.com/user-attachments/assets/b67d5655-d7ea-4b79-ba60-867017009f0d)<br>
* **Blocked Times** are represented in red and may contain a tomato image with a stop sign.  These spans of time are blocked off by the user in the calendar feature and represent any time period where the user does not want any study sessions scheduled for them.
* **Relaxation Periods** are represented in green and may contain an appropriate tomato avatar for the type of event.  For example, the break time sessions have a relaxing tomato while the dinner time session includes a tomato eating a meal.  These times are also indicated by the student in the calendar feature.
* **Study Sessions** are represented in blue with a tomato avatar studying.  The study plan will automatically generate these sessions based on student information recorded in the application and pulled from the Canvas API.
* **Meetings** are represented in purple and include an image of tomatoes in a meeting.  Meetings will be set by the student in the calendar feature.
* **Lectures** are represented in orange and include an avatar of a tomato sitting at their desk in class.
