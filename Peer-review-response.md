This is our response to [Chafity's peer review](https://github.com/kenigbolo/Chafity/wiki/Peer-review:-%22Aken-ajalukku%22) of our project.
# Code review
> There’s inconsistency in the amount of comments used throughout the code for example the class „JourneyAdapter“ is cluttered with comments having a comment even in front of return statement whereas class „JourneyFragment“ doesn’t have a single comment.

> _Suggestion: your code describes itself quite well most of time and therefore I don’t think that you should add too many new comments, but the class “JourneyAdapter” seems to have some comments that don’t give much information and therefore should be removed._

* [We have removed the superfluous comments](https://github.com/rasmussaks/aken-ajalukku/commit/46eacd60dc1c24d9ba6d2a095884402d36288412)

> In class „Journey“ on line 30 list of PointOfInterest-s is called „allpoi“ (lower case p).

> _Suggestion: call that list „allPoi“ or even better „allPois“._

* [We renamed `allpoi` to `allPois`](https://github.com/rasmussaks/aken-ajalukku/commit/6c9f3a8615bd2f086c373b39742759aaf79cc5c0)

> There were also lines slightly exceeding recommended length set by android studio in class „PointOfInterest“ on lines 30 and 34, in class „GeofenceTransitionsReceiver“ on line 55, in class „DirectionsTask“ on line 55, in class „DirectionsTaskResponse“ on line 22 and in class „Journey“ on line 30. It seems though that some effort was made to avoid doing so as there are many lines that are cut to pieces and distributed to multiple lines.

> _Suggestion: distribute the before mentioned lines to multiple lines._

* [We have broken up the mentioned lines into multiple lines](https://github.com/rasmussaks/aken-ajalukku/commit/6e647982f5c3fe602287970e5fc6ac56c23715ea)

> The application did not finish building correctly straight away. The problem came from Android Studio itself, turns out that my IDE is not the latest version. Updating Android Studio from 2.1.8 to 2.2.2 fixed the issue.

> _Suggestion: In the build instruction please specify that the Android Studio version must be atleast 2.2_

* [We have added a note about Android Studio version to the app's readme file](https://github.com/rasmussaks/aken-ajalukku/commit/c868a89aea01dd69b332ad1e362489e10420416a)

> Running the app from Android Studio with a normal mobile phone did not work right away because the default Google Maps API key can't work with a new device. Once again, after talking to the main developer of the product he added my devices API key to the product so after 5-10 minutes of tweaking the product ran smoothly on my device. Other then that little issue there were not problems building the product.

* [We have added a note about using your own Google Maps API key in the app's readme file](https://github.com/rasmussaks/aken-ajalukku/commit/be8d4fbed0559253ed2683bb4c33c64a36c673e9)

# Acceptance test

> Map with fake locations and data -True

> _Suggestion: Look into maybe making the GPS work without internet, right now it seems that the product cannot find the real-time location of the device without a internet connection._

* The app should be able to get your device's location without an internet connection, but as this is an application that heavily utilizes Google Maps, which requires an internet connection to display the map, it is impractical for us to investigate this further.

> User can disable notifications from the settings menu -True, but with a small bug

> _When trying to change the "Notification" setting from on to off or the other way around then the app crashes and restarts. The Notification change is implemented, but the crash seems odd, the review-team suggests to look into "Android Studio Notifications"_

* [This is a bug that has been fixed](https://github.com/rasmussaks/aken-ajalukku/commit/c7fb33146ad9c9ac38e1bda47ec202c404698204)

> In addition to all that the review team would suggest to use the physical menu button on phone to open the drawer (and later close it).

* The physical menu button has not existed on Android phones since Android Honeycomb (3.0), which was released 5 years ago in 2011. We support Android 4.1 and up.