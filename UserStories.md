# User Stories

- [User Stories](#user-stories)
    - [Roles](#roles)
  - [Authorization](#authorization)
  - [Organisation rules](#organisation-rules)
  - [Viewing shifts](#viewing-shifts)


### Roles
- Owner - a logged-in user with `owner` user role.
- Admin - a logged-in user with `administrator` user role
- Employee - a logged-in user with `employee` or `administrator` user role.
## Authorization
    
1. As a user, I want to be able to register my organisation in the app, so that my organisation can start managing shifts.

    **Acceptance criteria**: 

    *Rules*:
    - the user should enter their email, phone number, first name, last name and create a password 
    - the user should enter their organisation's name and size
    - the user and organisation information should be validated before creating a request 
    - the user should be able to define organisation rules when registering organisation 
    ___
    *Scenario 1*:
    - *Given*: the user has not yet registered their organisation
    - *When*: the user enters valid information
    - *Then*: organisation is successfully registered
    - *And*: the user is able to log into their owner account with provided email and password.
    ___

    *Scenario 2*:
    - *Given*: the user has already registered their organisation
    - *When*: the user enters valid information
    - *Then*: organisation is not registered
    - *And*: the message is displayed saying that there is already an organisation with the same info
---

2. As a registered user, I want to be able to log into my account, so that I can get access to my organisation's internal information.

     **Acceptance criteria**: 

    *Rules*:
    - the user should enter their email and password, provided during registration  
    - the user should not be able to access organisation's internal information without logging in
    - the email should be validated before making a log in request
    ---
    *Scenario 1*:
    - *Given*: the user is registered
    - *When*: the user enters incorrect data
    - *Then*: the user can not log into the account
    - *And*: the message is displayed saying that there is already an organisation with the same 
---
## Organisation rules

1. As the owner, I want to be able to change organisation rules, so that I can control access of the employees to certain functionality.

    **Acceptance criteria**: 

    *Rules*:
    - only owner should be able to change organisation rules
    - as soon as the rules have changed, the availability of functionality should change according to new rules. 
  --- 

2. As the owner, I want to be able to change `SwapShift` rule, so that I can allow or prohibit swapping shift between employees. 

   **Acceptance criteria**: 

    *Rules*:
    - the `SwapShift` rule should have 3 options: `allowed`, `allowed with approval` and `prohibited`
    ---
    *Scenario 1*:
    - *Given*: the `SwapShift` is set to `allowed`
    - *When*: the employee views someone else's shift
    - *Then*: the employee can send 'Swap shifts' request
    - *And*: the other employee is able to accept or decline the 'Swap shifts' request
    ---
    *Scenario 2*:
    - *Given*: the `SwapShift` is set to `allowed with approval`
    - *When*: the employee views someone else's shift
    - *Then*: the employee can send 'Swap shifts' request
    - *And*: the other employee is able to accept or decline the 'Swap shifts' request
    - *Given*: the other employee has received the request
    - *When*: the other employee accepts the request
    - *Then*: the admin receives the request to swap shifts
    - *And*: the admin is able to accept or decline the 'Swap shifts' request 
    ---
    *Scenario 3*:
    - *Given*: the `SwapShift` is set to `prohibited`
    - *When*: the employee views someone else's shift
    - *Then*: the employee can not send 'Swap shifts' request
---

3. As the owner, I want to be able to change `SubstituteMe` rule, so that I can allow or prohibit employees to give up shifts for other employees to pick them up. 

   **Acceptance criteria**: 

    *Rules*:
    - the `SubstituteMe` rule should have 3 options: `allowed`, `allowed with approval` and `prohibited`
    ---
    *Scenario 1*:
    - *Given*: the `SubstituteMe` is set to `allowed`
    - *When*: the employee views their shift
    - *Then*: the employee can request to substitute them on this shift
    - *And*: the other employees can take this shift for themselves
    ---
    *Scenario 2*:
    - *Given*: the `SubstituteMe` is set to `allowed with approval`
    - *When*: the employee views their shift
    - *Then*: the employee can request to substitute them on this shift
    - *And*: the other employees can request to take this shift for themselves
    - *And*: the admin is able to accept or decline the 'Substitution' request 
    ---
    *Scenario 3*:
    - *Given*: the `SubstituteMe` is set to `prohibited`
     - *When*: the employee views their shift
    - *Then*: the employee can not request to substitute them on this shift

4. As the owner, I want to be able to change `CheckIn` rule, so that I can define the actions an employee should take to check-in on the shift. 

   **Acceptance criteria**: 

    *Rules*:
    - the `CheckIn` rule should have 4 options: `button`, `geo`, `photo` and `geoAndPhoto`
    ---
    *Scenario 1*:
    - *Given*: the `CheckIn` is set to `button`
    - *When*: the employee presses the 'Check-in' button
    - *Then*: the employee has successfully checked in 
    ---
    *Scenario 2*:
    - *Given*: the `CheckIn` is set to `geo`
    - *And*: the employees is at the organisation location 
    - *When*: the employee presses the 'Check-in' button
    - *Then*: the employee's geolocation is checked
    - *And*: the employee has successfully checked in 
    ---
    *Scenario 3*:
    - *Given*: the `CheckIn` is set to `geo`
    - *And*: the employees is **not** at the organisation location 
    - *When*: the employee presses the 'Check-in' button
    - *Then*: the employee's geolocation is checked
    - *And*: the employee has failed to checked in 
    - *And*: a message is displayed, saying that the employee is currently not at the organisation location
    ---
    *Scenario 4*:
    - *Given*: the `CheckIn` is set to `photo`
    - *When*: the employee presses the 'Check-in' button
    - *Then*: the employee takes a selfie
    - *And*: the employee has successfully checked in 
    ---
    *Scenario 5*:
    - *Given*: the `CheckIn` is set to `geoAndPhoto`
    - *And*: the employees is at the organisation location 
    - *When*: the employee presses the 'Check-in' button
    - *Then*: the employee's geolocation is checked
    - *And*: the employee takes a selfie
    - *And*: the employee has successfully checked in   
---
5. As the owner, I want to be able to change `UnassignedShift` rule, so that I can allow or prohibit creating shifts without assignees. 
 
    **Acceptance criteria**: 

    *Rules*:
    - the `UnassignedShift` rule should have 2 options: `allowed` and `prohibited`
    - When the rule is set to `allowed`, `maxApplications` number should be defined
    - There can not be more than `maxApplications` applications for unassigned shifts from the same employee 
    ---
    *Scenario 1*:
    - *Given*: the `UnassignedShift` is set to `allowed`
    - *When*: the admin creates a shift
    - *And*: the admin does not assign employees on the shift
    - *Then*: the shift is successfully created
    ---
    *Scenario 2*:
    - *Given*: the `UnassignedShift` is set to `prohibited`
    - *When*: the admin creates a shift
    - *And*: the admin does not assign employees on the shift
    - *Then*: the shift is not created
    - *And*: the message is displayed, saying that creating shifts with no assigned employees is prohibited
---

## Viewing shifts

1. As an employee, I want to be able to view the shift schedule, so that I can follow the updates and know about my shifts. 
 
    **Acceptance criteria**: 

    *Rules*:
    - The shifts should be displayed in a calendar-like view
    - The employee should be able to filter the shifts by assignees
    - The employee should be able to view any shift details 
---
2. As an employee, I want to be able to view my next shift details, so that I know when I need to come to work next time.

     **Acceptance criteria**: 

    *Rules*:
    - The employee's next shift should be displayed in a separate tab 
    - It should be possible to view the shift on the calendar view
---
3. As an employee, I want to be able to check-in, so that I can report that I am at work during my shift.

    **Acceptance criteria**: 

    *Rules*:
    - The employee can check-in on the screen, displaying their next shift
    - The 'Check-in' button should be enabled not earlier than 30 minutes before the shift start
    ---
    *Scenario 1*:
    - *Given*: the employee's next shift starts in 1 hour
    - *When*: the employee views their next shift 
    - *Then*: the 'Check-in' button is disabled
    ---
    *Scenario 2*:
    - *Given*: the employee's next shift starts in 20 minutes
    - *When*: the employee views their next shift 
    - *Then*: the 'Check-in' button is enabled
    - *And*: the employee can check-in
---
