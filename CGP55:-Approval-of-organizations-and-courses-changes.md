* Store all fields -not only updated ones- in log entry
  * [x] override loggable listener
* Prepare approved version
  * [x] Get versions per entity
  * [x] Get latest approved version
  * [x] Update entity with approved version data
  * [x] Get associations instead of ids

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
* get approved version
  * course:
     * [x] voteAction
     * [x] moreAction
     * [x] calendarAction
  * organization:
     * moreAction
     * calendarAction