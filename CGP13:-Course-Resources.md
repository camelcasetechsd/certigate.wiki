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
    * [x] filtered by course id or not
    * [x] delete only accessible by admin
    * [x] name is a downloadable link
    * [x] original file path is not visible to user
    * [x] download action need to access resource instead of course to get file path
 * Create:
    * Add more/ remove js functionality need to be supported
    * [x] Status is not seen by ATP, not approved is set
 * Edit:
    * [x] Status is kept as is if by ATP
    * [x] only current record is edited [no add more/ remove here]
 * Delete:
    * Delete file physical and delete entity
* Course Calendar More:
 * [x] Resources available for logged in users with granted access to course calendar
 * [x] Not enrolled students can neither view nor download resources
 * [x] Resources are accessed via course resources relation

ACL:
* [x] resources list per course is accessible by ATP
* [x] resources list is not accessible by ATP
* [x] ATP can access resources CRUD other actions

Old Data:
* Remove entity/ controller/ form/ views old changes

Course CRUD:
* Edit/ List for ATP must be his ATP
* Create should list current ATPs for logged in ATP only

Nice to have
* weight field to order resources by
* courses selector in resources list
* file deleted should be moved to trash dir, which will be freed every set of days '30 for instance'