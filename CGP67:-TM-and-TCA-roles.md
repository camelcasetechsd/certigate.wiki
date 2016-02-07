* New no agreement action
  * [x] create proper action/ view
  * [x] action should have anon. access

* User entity
  * [x] add method to get agreement status per each role

* Authentication data
  * [x] agreement status should be available in session

* User model
  * [x] refresh session when current user edit itself

* ACL
  * [x] user must be the owner or 302-noAccess
  * [x] user must accept agreement or 302-noAgreement

  * Manage courses [TM]
    * [x] indexAction [Course and Resources controllers]
    * [x] newAction [Course and Resources controllers]
    * [x] editAction [Course and Resources controllers]
  * Manage Evaluations [TM]
    * [x] editEvaluationAction [Course controller]
    * [x] newEvaluationAction [Course controller] 
  * Manage Organizations [TM/TCA]
    * newAction [OrganizationUser controller] {acc. to org. type} 
    * editAction [OrganizationUser controller] {acc. to org. type}  
    * deleteAction [OrganizationUser controller] {acc. to org. type} 
    * indexAction [OrganizationUser controller] {acc. to org. type} 
    * editAction [Organization controller] {acc. to org. type}
    * newAction [Organization controller] {acc. to queried type}
    * typeAction [Organization controller] {at least TM or TCA}
    * saveStateAction [Organization controller] {acc. to submitted type}
  * Book Exam [TCA]
    * bookAction [Exam controller]