* New no agreement action
  * [x] create proper action/ view
  * [x] action should have anon. access

* User entity
  * [x] add method to get agreement status per each role

* Authentication data
  * [x] agreement status should be available in session

* User model
  * [x] refresh session when current user edit itself

* Training Manager
  * ACL
    * [x] user must be the owner or 302-noAccess
    * [x] user must accept agreement or 302-noAgreement
  * Manage courses
    * [x] indexAction [Course and Resources controllers]
    * [x] newAction [Course and Resources controllers]
    * [x] editAction [Course and Resources controllers]
    * [x] editEvaluationAction [Course controller]
    * [x] newEvaluationAction [Course controller] 
    * newAction [OrganizationUser controller]   
    * editAction [OrganizationUser controller]  
    * deleteAction [OrganizationUser controller]  
    * editAction [Organization controller]  
    * newAction [Organization controller]  
    * typeAction [Organization controller]  
    * saveStateAction [Organization controller]  



1. Create/edit ATP
2. Manage ATP accounts (adding/removing TMs)

The roles of TCA (Testing Center Admin):
1. Create/edit ATC
2. Manage ATC accounts (adding/removing TCA, Proctors)
3. Manage book exams