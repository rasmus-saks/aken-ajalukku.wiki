## Use case description
Editing PoI.

## Primary Actor
The admin.

## Precondition
The admin has opened the application. There is an existing PoI.

## Trigger
The admin needs to edit PoI.

## Basic flow (BF)
1. Admin sees the main screen of the application containing two main categories.
2. The "Point of Interest" category has at least one PoI. The name of the PoI is the English title.
3. Clicking on PoI the admin wants to edit brings them to a new page.
4. On this page the admin:
 * changes title and description both in Estonian and English.
 * changes latitude and longitude manually or on a map.
 * changes video and image url.
5. The admin presses submit.

## Alternate flow (AF n)
AF 1:

1. Same as BF.
2. Same as BF.
3. Same as BF
4. The admin presses the browser "Back" button and returns to the previous menu

AF 2:

1. Same as BF
2. Same as BF
3. The admin leaves one field blank
4. The admin tries to submit
4. A warning message is displayed at the appropriate field

AF 3: 

1. Same as BF.
2. Same as BF. 
3. Same as BF.
4. Same as BF.
5. Same as BF.
5. Since this is the first time the admin tries to change data, the admin is asked for a username and password. The admin enters a username and password.
6. The admin enters the wrong username/password
7. The system asks for the username/password until the admin enters the right information

## Postcondition
Data of the PoI has been edited
