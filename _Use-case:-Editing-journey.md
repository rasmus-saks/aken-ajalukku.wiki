## Use case description
Editing journey.

## Primary Actor
The admin.

## Precondition
The admin has opened the application. There is an existing journey.

## Trigger
The admin needs to edit a journey.

## Basic flow (BF)
1. Admin sees the main screen of the application containing two main categories.
2. The "Journeys" category has at least one journey.
3. Clicking on the journey the admin wants to edit brings them to a new page.
4. On this page the admin:
  * changes title and description in both Estonian and English.
  * changes PoIs that will be in the journey.
    1. The admin moves the third PoI to the second position.
    2. The admin deletes the PoI they already included in the journey.
4. The admin clicks submit.

## Alternate flow (AF n)
AF 1:

 1. Same as BF.
 2. Same as BF.
 3. Same as BF.
 4. Same as BF.
 5. Since this is the first time the admin tries to change data, the admin is asked for a username and password. The admin enters a username and password.

AF 2:

 1. Same as BF.
 2. Same as BF.
 3. Same as BF.
 4. The admin presses the browser "Back" button and returns to the previous menu, clearing the fields.

AF 3:

 1. Same as BF.
 2. Same as BF.
 3. The admin leaves one field blank.
 4. The admin tries to submit.
 5. A warning message is displayed at the appropriate field.

AF 4:

 1. Same as BF.
 2. Same as BF.
 3. Same as BF.
 4. Same as BF.
 5. Since this is the first time the admin tries to change data, the admin is asked for a username and password. The admin enters a username and password.
 6. The admin enters the wrong username/password
 7. The system asks for the username/password until the admin enters the right information

## Postcondition
Data of the journey has been edited.