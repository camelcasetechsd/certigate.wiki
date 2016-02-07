* New no agreement action
  * create proper action/ view
  * action should have anon. access

* User entity
  * add method to get agreement status per each role

* Authentication data
  * agreement status should be available in session

* Training Manager
  * Manage courses
    * actions
      * indexAction [Course and Resources controllers]
      * newAction [Course and Resources controllers]
      * editAction [Course and Resources controllers]
    * ACL
      * user must be the owner or 302-noAccess
      * user must accept agreement or 302-noAgreement

1. Create/edit ATP
2. Manage ATP accounts (adding/removing TMs)
3. Manage courses
4. Create course evaluation

The roles of TCA (Testing Center Admin):
1. Create/edit ATC
2. Manage ATC accounts (adding/removing TCA, Proctors)
3. Manage book exams