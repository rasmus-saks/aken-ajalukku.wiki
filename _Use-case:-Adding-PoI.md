## Use case description
Adding PoI.

## Primary Actor
The admin.

## Precondition
The admin has opened the application.

## Trigger
The admin needs to add new PoI.

## Basic flow (BF)
1. Admin sees the main screen of the application containing two main categories.
2. Clicking on "Add new PoI" brings the admin to a new page.
3. On this page the admin:
 * adds title and description both in Estonian and English.
 * sets latitude and longitude manually or on a map.
 * adds video and image url.
3. The admin presses submit.

## Alternate flow (AF n)
AF 1:

1. Same as BF.
2. Same as BF.
3. Same as BF.
4. The admin presses the browser "Back" button and returns to the previous menu, clearing the fields.

AF 2:

1. Same as BF.
2. Same as BF.
3. The admin leaves one field blank.
4. The admin tries to submit
5. A warning message is displayed at the appropriate field.

AF 3:

1. Same as BF.
2. Same as BF. 
3. Same as BF.
4. Same as BF.
5. Since this is the first time the admin tries to change data, the admin is asked for a username and password. The admin enters a username and password.
6. The admin enters the wrong username/password
7. The system asks for the username/password until the admin enters the right information

## Postcondition
PoI with the correct data has been added.

