Entity:
 * [x] Add isForInstructor in Course entity

Form:
 * [x] Add isForInstructor checkbox only if user is admin

View:
 * Instructor calendar:
   * [x] isForInstructor set to true
   * [x] Order by id DESC
   * [x] Limit 1
 * Normal calender
   * [x] Ignore course with isForInstructor set to true
 * Menu
   * [x] Add menu item for instructor training calendar

ACL:
 * [x] Instructor calendar is accessed by Instructors only