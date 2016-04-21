# CertiGate Testing Plan

* CMS
 * Menus
  * Admin CRUD of Menus
  * Admin CRUD of Menu Items
  * Activation/Deactivation of Menu items and Menus
 * Static Page
  * Admin CRUD
  * Page Details ( Title, Picture/no Picture, Body )
  * Testing Path vs Page
  * Activation/Deactivation 
 * Press Release
  * Admin CRUD 
  * Page Listing ( Title, Picture, Author, Summary, Details Link )
  * Page Details ( Title, Picture, Author, Date, Summary, Body )
    1. Subscription
    2. PDF
    3. Send to friend
* Registrations ( Users )
 * Test registration types as guest 
  * ( No Type, Training Manager, Testing Center Admin, Student, Proctor, Instructor )
  * Testing with and without agreements
  * Test one user with multiple types
 * Test  required fields and field validations as guest
 * Check Auto-login after registration as guest
 * Check forbidden registration in case of logged in user except the 3 roles ( Admin, TM and TCA )
 * Check Admin, TM and TCA can create users and other roles cannot create users
 * Admin CRUD
* Organizations ( Management )
 * Admin CRUD
 * Create organization for logged in users only
 * Create the 4 types of organizations ( ATP, ATC, Distributer, Reseller )
 * Check the required fields and field validation
 * Check the user has to agree on TM and TCA agreements before creating ATP or ATC
 * Check organization management
  * assign/un-assign user with different and same roles
  * renew organization form
 * Check cron for organization expiration
 * Check admin organization approval
 * Check admin renewal approval

