User
* [x] First name * (text)
* [x] Middle name (text)
* [x] Last name * (text)
* [x] Country * (dropdown)
* [x] language * (dropdown)
* [x] Birthdate * (calendar)
* address/line1 * (text)
* address/line2 (text)
* address/city * (text)
* Zip Code (text)
* Phone (text)
* Mobile * (text)
* Nationality * (dropdown)
* ID Type (National ID / Iqama / Passport) * (text)
* ID # * (text)
* Expiry Date * (calendar)
* Username * (text)
* email * (text)
* confirm email * (text)
* Password * (password)
* Confirm Password * (password)
* Security Question 1 * (text)
* Security Answer 1 * (text)
* [x] Captcha Image Verification * (captcha)
* Privacy Statement * (link to modal with with agree/decline buttons)
* Student (checkbox) - Declaration (link to modal with with agree/decline buttons)
* Proctor (checkbox) - Proctor Agreement (link to modal with with agree/decline buttons)
* Instructor (checkbox) - Instructor Agreement (link to modal with with agree/decline buttons)
* Test Center Administrator (checkbox) - Administrator Agreement (to allow to setup ATC and manage ATC) (link to modal with with agree/decline buttons)
* Training Manager (checkbox) - TM Agreement (to allow to setup ATP and manage ATP) (link to modal with with agree/decline buttons)


Data :
* All Types of users’ roles should be added through phinx seeds

View :
* Admin should view CRUD with admin role available as a choice
* Anonymous User can access create user
* Logged in User - Non-Admin - can access edit user without viewing Admin role in roles choices

Nice To Have :
* Use specific Validations for each data type
* USe nationality instead of country name
