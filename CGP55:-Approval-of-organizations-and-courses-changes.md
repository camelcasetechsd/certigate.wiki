* Store all fields -not only updated ones- in log entry
  * [x] override loggable listener
* Prepare approved version
  * [x] Get versions per entity
  * [x] Get latest approved version
  * [x] Update entity with approved version data
  * [x] Get associations instead of ids
* [x] Versioning should be used for admin side
* [x] Entity should keep only approved version - non-approved version in case of create only -
* [x] Versioning should delete old entries in case of approval
* [x] Edit/index action should view latest approved version
* [x] add user id and status to log entries

***

* Status is not approved when non-admin edit:
  * [x] Evaluation questions
  * [x] Resources
  * [x] Outlines
* Forbid deletion for non-admin:
  * [x] outlines
  * [x] evaluation questions
* Make sure all needed fields are logged
  * [x] Evaluation entity and it's question association in course entity need to be versioned
* Status field should be called status
  * [x] Evaluation entity should use status instead of isApproved
  * [x] Organization entity should use status instead of active
* get approved version
  * course:
     * [x] voteAction
     * [x] moreAction
     * [x] calendarAction
     * [x] New approval action should view edited versions - with approve action for admin - that would update entities with that data
       * [x] add link in index
  * organization:
     * [x] New approval action should view edited versions - with approve action for admin - that would update entities with that data
       * [x] add link in index, atp and atc lists

For the training manager

 * [x] change edit button to be "Submit for admin approval"
 * check notification sent after every change .
   * [x] organization create
   * [x] organization edit
   * [x] course create
   * [x] course edit
   * [x] evaluation create
   * [x] evaluation edit
   * [x] resources create
   * [x] resources edit

For both Training manager and admin

 * [x] put a notice in the header of the edit form to notify the training manager that there are some changes pending for Admin approval , and add a link to the pending url to view latest changes of the course / organisation

For Admin

 * [x] Add a button for disapprove the version submitted