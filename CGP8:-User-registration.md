User
* [x] First name * (text)
* [x] Middle name (text)
* [x] Last name * (text)
* [x] Country * (dropdown)
* [x] language * (dropdown)
* [x] Birthdate * (calendar)
* [x] address/line1 * (text)
* [x] address/line2 (text)
* [x] address/city * (text)
* [x] Zip Code (text)
* [x] Phone (text)
* [x] Mobile * (text)
* [x] Nationality * (dropdown)
* [x] ID Type (National ID / Iqama / Passport) * (text)
* [x] ID # * (text)
* [x] Expiry Date * (calendar)
* [x] Username * (text)
* [x] email * (text)
* [x] confirm email * (text)
* [x] Password * (password)
* [x] Confirm Password * (password)
* [x] Security Question 1 * (text)
* [x] Security Answer 1 * (text)
* [x] Captcha Image Verification * (captcha)
* [x] Roles which appears as multi-checkboxes *
* [x] Privacy Statement * (link to modal with with agree/decline buttons)
* [x] Student (checkbox) - Declaration (link to modal with with agree/decline buttons)
* [x] Proctor (checkbox) - Proctor Agreement (link to modal with with agree/decline buttons)
* [x] Instructor (checkbox) - Instructor Agreement (link to modal with with agree/decline buttons)
* [x] Test Center Administrator (checkbox) - Administrator Agreement (to allow to setup ATC and manage ATC) (link to modal with with agree/decline buttons)
* [x] Training Manager (checkbox) - TM Agreement (to allow to setup ATP and manage ATP) (link to modal with with agree/decline buttons)


Data :
* [x] All Types of users’ roles should be added through phinx seeds
* [x] User should have unique username and email

View :
* [x] Admin should view CRUD with admin role available as a choice
* [x] Anonymous User can access create user
* [x] Logged in User - Non-Admin - can access edit user without viewing Admin role in roles choices
* [x] Logged in User - Non-Admin - can not access edit user for other users

Nice To Have :
* Use specific Validations for each data type
* Use nationality instead of country name
* Password strength should be measured and force it being strong

###  15 h elapsed so far