Administration Introduction
* [x] The courses can be created by portal admin or by Team Manager (ATP)
* [x] Only ATP and Portal Admin No. can see the Student No. field & capacity
* [x] Status is not approved if created by ATP
* [x] Status is editable by admin only
* [x] Status is as it is if edited by ATP

CRUD:
* [x] Inactive rows are red
* [x] Edit/ List for training manager must be his ATP
* [x] Create/ Edit should list current ATPs for logged in ATP only

Course Fields
* [x] Course Name
* [x] Course Start Date
* [x] Course End Date
* [x] Course Capacity
* [x] Students No. ( number of students enrolled to that course)
* [x] ATP Name
* [x] AI Name
* [x] Course Brief
* [x] time
* [x] duration

Calendar Introduction
* [x] The course is accessed by Student, ATP, ATC, CI (certified instructor)
 
The table mainly contains brief about the course 
* [x] Course name
* [x] Course brief
* [x] Start Date
* [x] End Date
* [x] More link
* [x] Enroll link

* [x] By clicking more link
A complete description of the course slides below the record. 

Enroll
* [x] The Student, ATP, ATC and Portal Admin can enroll themselves to the courses [no instructor or proctor]
* [x] The course enrollment is disabled once the Course Capacity = Student No.
* [x] Associate users with courses through many to many relation
* [x] Enroll should increment students number, throw exception if capacity is already reached
* [x] Enroll should create association between user and course
* [x] Leave action should clear the association and decrements students number

Delayed Till Admin-Approval is ready:
* [x] Course calendar is a table that shows the courses added by ATPs, Only approved courses are displayed

Nice to have:
*  calendar is sortable table of courses without student number [current enrolled] and capacity [max. students number]
*  course brief appear under table row expanding the row a bit to include the paragraph