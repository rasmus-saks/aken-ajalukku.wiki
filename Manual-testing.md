We used the following process to manually test our Android app on an emulator (Android 6.0):

1. Reinstall the app.
2. Launch the app.
3. Ensure that all of the markers are visible on the map.
4. Tap on a random marker to see PoI far view.
5. Ensure that this view contains a title, a description and a button that allows you to create a route to this location, a back and a close button.
6. Tap the "Press to get directions" button.
7. Ensure that the route has been created and is visible.
8. Press the "Back" button.
9. Ensure that the route is no longer visible.
10. Press "Select journey" button.
11. Select first journey.
12. Ensure that the journey detailed view contains a title, a picture and a description, also a back and a close button.
13. Press "Start journey" button.
14. Ensure that the route takes you to Raekoja plats.
15. Load in GPX-data described [here](https://gist.github.com/rasmussaks/542a5aa850f4db2df3443c672e9bd274).
15. Pause after the first datapoint.
16. Open the PoI close view.
16. Ensure that there is a title, a description and a video, also a back and a close button.
16. Press on the video.
16. Ensure that the video plays and you can pause/unpause it.
16. Press the "Back" button twice.
16. Unpause the GPS playback.
16. Repeat steps 16-21.
16. Journey should now be complete.
17. Ensure that where the video was, is now the button that allows you to finish the journey.
17. Press the "Click to return" button.
18. Press the "My location" button.
19. Ensure that the map is now centered on the current position.
20. Tap the "Settings" menu.
21. Change language from English to Estonian.
22. Ensure that the "Settings" menu is in Estonian.
23. Press the "Back" button.
24. Ensure that the "Select journey" button has changed to "Teekonna info" and that the map exists.

Our GPX-data has only two datapoints. This is because the Android emulator plays back the GPS-data in the wrong order possibly due to a bug. Since our route is not dynamically created, except for the first time, it does not matter.