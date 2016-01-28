1- The Testing Center Admin can add more Testing Center Admins under its ATC

2- The Training Manager can add more Training Manager under ATP

View:
  * [x] Atcs view would have manage users icons per each atc
  * [x] Atps view would have manage users icons per each atp
  * Manage:
    * [x] View Users attached with add/edit/delete
    * [x] Current user would not be displayed can not delete him/herself

ACL:
  * [x] Atc and Atp can access manage page
  * [x] Atc can not access Organization with type atp only, same for atp
  * [x] Atc can not access Organization s/he is not attached to, same for atp
  * [x] Current User can not delete himself

Form:
  * [x] OrganizationUser fields used
  * [x] User supports autocomplete
  * [x] Types for Atc are Atc or Proctor, Atp only for Atp
  * [x] User, type and organization are unique together

Model:
  * [x] Role not existing for user should be added automatically

Entity:
  * [x] Organization user should have role instead of type