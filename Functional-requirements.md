Please take a look at our [Glossary](https://github.com/rasmussaks/aken-ajalukku/wiki/Glossary)!

# Mobile app

The Android application is the end user facing application. The purpose of the Android application is to allow the user
to see points of interest (PoIs) on a map, navigate to them and view more details about them when close enough to their location.

## Functional requirements
1. When the app is launched for the first time, a tutorial is shown
2. The user can see a map (with basic map viewing functionality) containing points of interest (PoIs) and use it to navigate to them ([Main Map](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273178))
  1. The user must be close to a PoI to open its close view showing its title, description and video (Turquoise marker on [Main Map](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273178) that leads to [PoI (close)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273181))
    1. When the user clicks on the video, the video starts playing (Pressing video in [PoI (close)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273181) leads to [Media Playing](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273180))
  2. The user can also share and leave feedback about the PoI in the close view. _This is considered nice to have by the client._
  3. If the user is not close enough to the PoI, they can see a similar view to the close view, with the exception of it showing the user how far they are from the PoI and not being able to view the video. This is called PoI far view (Red marker on [Main Map](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273178) that leads to [PoI (far)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273182))
    1. If the user gets close enough to the PoI while viewing the PoI far view, the view transitions to the PoI close view. ([PoI (far)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273182) changes to [PoI (close)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273181))
  4. The user receives a notification when they are near a PoI. Responding to the notification should open the close view of the PoI in question. [Use case for this requirement.](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-case:-notification)
  5. The user can navigate to the PoI by tapping on the PoI, which creates a path to it.
  6. The user can preload data about a PoI. This allows people to pre-download data in a wifi area.  (As simulated in [PoI(close)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273178) when clicking on download icon)
  7. The user can not access information about PoIs without an internet connection or preloaded data.
3. The user can open a settings menu (Settings icon on [Main Map](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273178) that leads to [Settings](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273185))
  1. In the settings menu, the user can enable WiFi-only downloads, change the app’s language and enable or disable notifications. Other settings will be added as they become necessary. ([Settings](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273185))
4. The user can see a list of journeys ([Journey Selection](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273175))
  1. The user can access a detailed view of any journey (Selecting a journey in [Journey Selection](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273175) leads to [Journey Start](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273176))
    1. The detailed view shows the length, title, description and a map of the journey ([Journey Start](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273176))
    2. The user can start the journey from the detailed journey view (Presing "Start Journey" in [Journey Start](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273176) leads to [Journey Map](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273174))
    3. The user can pre-load the data (title, description, video) of all PoIs in a journey (Works in a fashion similar to download simulated in [PoI(close)](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273178))
  2. The user can see a started journey on the map and follow it through multiple PoIs to completion. ([Journey Map](https://projects.invisionapp.com/share/N68MZ2RA9#/screens/195273174))
    1. The user can cancel an ongoing journey.
    2. While on an ongoing journey, the journey map in the journey detailed view is replaced by the image of the next PoI on the journey.

# Content management system

The content management system (CMS) is a webapp meant for the administrators to manage points of interest (PoIs) and journeys. The content management system was chosen as a priority by the client so we concentrated on it.

## Functional requirements
1. The admin can add PoIs.

 * [Use case](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-Case:-Adding-POI)

2. The admin can edit PoIs.

 * [Use case](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-case:-Editing-PoI)

3. The admin can delete PoIs.

  * [Use case](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-case:-Deleting-PoI)

4. The admin can add journeys.
  * [Use case](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-case:-Adding-journey)

5. The admin can edit journeys.
  * [Use case](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-case:-Editing-journey)

6. The admin can delete journeys.
  * [Use case](https://github.com/rasmussaks/aken-ajalukku/wiki/_Use-case:-Deleting-journey)

