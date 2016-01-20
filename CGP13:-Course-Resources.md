Resources entity:
* [x] type [Presentations, Activities or Exams] text*
* [x] name text*
* [x] path array*
* [x] course Course*
* [x] status int*

Course entity:
* [x] resources one to many

View:
* Courses list
 * [x] link for resources with course id passed
* Static Admin menu
 * [x] resources for all courses
* Resources CRUD
 * List resources 
    * filtered by course id or not
    * delete only accessible by admin
    * name is a downloadable link
    * original file path is not visible to user
    * download action need to access resource instead of course to get file path
 * Create:
    * Add more/ remove js functionality need to be supported
    * Status is not seen by ATP, not approved is set
 * Edit:
    * Status is kept as is if by ATP
    * only current record is edited [no add more/ remove here]
* Course Calendar More:
 * Resources available for logged in users with granted access to course calendar
 * Not enrolled students can neither view nor download resources
 * Resources are accessed via course resources relation

ACL:
* [x] resources list per course is accessible by ATP
* [x] resources list is not accessible by ATP
* ATP can access resources CRUD other actions

Old Data:
* Remove entity/ controller/ form/ views old changes

Nice to have
* weight field to order resources by
* courses selector in resources list