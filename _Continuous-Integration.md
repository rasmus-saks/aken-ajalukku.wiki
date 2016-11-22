We use [Greenhouse](https://greenhouseci.com/) for our app's CI process.

# Process
The CI process listens to changes on our repository using a webhook, builds the project, reports the results on our Greenhouse project dashboard and then (if no errors are detected) deploys the new version to Google Play Store as an alpha version. The alpha version can only be accessed by our team and our clients. This makes it easy for all of us to test new versions as Google Play keeps the app on our phones updated.

# Testing
Greenhouse also runs our unit and instrumented tests. Currently, some instrumented tests fail because of unknown reasons on Greenhouse. We have contacted them about the issues and received a response on Nov 2 from Nikita stating that he would look into it and get back to us when he finds any information about it, but as of Nov 6 there has been no further communication from Greenhouse.

**Update Nov 22:** We have finally traced the problem and fixed the Greenhouse test problems. It seems that creating a camera update with `CameraUpdateFactory.newLatLngBounds` with a `LatLngBounds` that has points that are too far apart updates 
the camera in a way that the points we specifically requested to be in view are actually displayed off screen. We had a number of markers in Estonia that we wanted to include along with the user's location. By default on new emulators, this location is Google's HQ in California, which is a very long way from Estonia. As it turns out, our testing locations (that were near the markers) were somehow cached or transferred to new emulators on the same machine, which made the tests pass 
perfectly on our machines. But on other machines (like Greenhouse's testing machines), where that location had not been changed, the map's camera failed to include the user's location and all the markers as they were too far apart. The markers were off-screen which meant that they weren't drawn on screen or even added to the view hierarchy, which in turn meant that the UiAutomator tests which looked for the markers in the view hierarchy couldn't find them.

**Update 2 Nov 22:** Turns out there are some deeper issues with the tests. We took a build that worked perfectly: ![Successful build](http://i.imgur.com/tgW4dUI.png) and pressed **Restart build** to build it again with the *same exact code* and got a result of *tests failed*: ![Failed build](http://i.imgur.com/Z1IdHBG.png)

Investigating the *logcat.log* file from the failed build's artifact, we found 

```E Google Maps Android API: Google Maps Android API v2 only supports devices with OpenGL ES 2.0 and above```

This suggests that at least on the second build, the emulator was run without GPU emulation (which should enable OpenGL).