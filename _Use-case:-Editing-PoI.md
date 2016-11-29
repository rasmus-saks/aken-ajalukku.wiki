## Use case description
Editing PoI

## Primary Actor
The admin

## Precondition
The admin has opened the application

## Trigger
The admin needs to edit PoI

## Basic flow (BF)
1. Admin sees the main screen of the application containing two main categories
2. Clicking on PoI the admin wants to edit brings them to a new page
3. On this page the admin:
 * changes title and description both in Estonian and English
 * changes latitude and longitude manually or on a map
 * changes video and image url
4. The admin presses submit

## Alternate flow (AF n)
AF 1: The first three steps are the same as BF
4. The admin presses the browser "Back" button and returns to the previous menu, clearing the fields

AF 2: The first two steps are the same as BF 3. The admin leaves one field blank
4. A warning message is displayed at the appropriate field

## Postcondition
Data of the PoI has been edited
