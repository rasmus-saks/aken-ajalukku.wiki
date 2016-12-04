This document seeks to describe the design process and thoughts while making the app.


#Initial sketches
![Initial sketches 1](https://i.imgur.com/7kx2AHE.jpg)

It started out with a few sketches trying to get a general feel for the way the app should work. The main initial inspiration was taken from Pokemon Go, as the client had referred to this as the main inspiration for their idea. Another big reference was Google Maps. 


#Later sketches
![Later sketches 1](https://i.imgur.com/JIWrQBL.jpg)

From there, we produced a few sketches that started to demonstrate the "drawer" concept that we ended up using heavily to navigate through the map, journeys and PoIs. In-fact the only menu that is not consistent with the drawer design is our settings menu, which we found would benefit from a full-screen interaction in addition to being much simpler to implement and scale. 

The drawer concept is mainly justified by the fact, that in this way users never actually leaves the map in hopes that the experience better maintains it's context. Ideally users could simply swipe down the drawer to return to whatever they were doing on the map.
 
In the sketches above a few other concepts can be seen, which did not make it into production. We toyed with the idea of the button on the bottom acting as kind of a "handle" in which the drawer could be swiped up to be interacted with. Sadly we found that this would be heavily inconsistent because the drawer would also expand when pressing on a PoI. This would note intuitive at all, as the expanding drawer would have an inconsistent definition. In the end we decided to hide the entire drawer until it had to be displayed, as this interaction ensured consistency in interactions.
 
![Clear sketches](https://i.imgur.com/vumzgZJ.jpg)

The first InVision prototype was made out of the paper sketches. We found that this was an awful idea. We definitely don't for anyone else to ever do this. Paper prototypes are great, but not for use in InVision. 



#Figma sketches
![figma sketches](http://i.imgur.com/9n1cq7P.png)

(The whole Figma project visible here: https://www.figma.com/file/YWO0xORyAzq2nZmxgbpCyLl1/Window-to-the-past)

After the sketches we proceeded to create high-fidelity mockups in Figma. The reasoning was threefold: so we could have a clear idea of what the app looked like aesthetically, so the clients could have better visual material to pitch they idea with and so we could have a better InVision prototype since our current one was totally sub-par.



#Changes to the map UI
![The map ui changes](http://i.imgur.com/KJPaZnn.png)

From the above image a few different changes can be observed.

One of the main problems we uncovered was related to the map's journey button. No clear icon exists which could clearly inform the user that this button will bring up a list of Journeys they could select from. In addition, when already on a Journey, there was obvious way that the same button could inform the user that this was the place where they could view information about their Journey. Because of these reasons, we opted for a clearly worded text button that would change it's text depending on if the user was in the main map or on the Journey map. We hope that this will better communicate the function of the button.

We also changed the markers, as the old markers did not communicate clearly enough that they were interactable objects. The new markers also feature larger icons which is very helpful to people with bad eyesight or people who are viewing the screen in bright sunlight.

We also restyled the settings button and added a button for the user to re-center on their location. We found that this was something users are used to and should be provided.


#Changes to the Point of Interest when viewed from too far away
![Point of Interest far view](http://i.imgur.com/hVV7XGx.png)

We used text on-top of the point of interest's image to communicate if the user is close enough to the PoI. We found that the users would greatly benefit from this screen also functioning as a way to get directions to go to the specified PoI. To communicate this, we added a "Press to get directions" prompt to the content overlaying the PoI image.


#Changes to the Journey screen when Journey is ongoing
![Journey ongoing view](http://i.imgur.com/wd1NSdV.png)

We found that it would be good for the sake of consistency to add some sort of useful interaction ontop of this image aswell. Since we found that sometimes users would prefer to skip certain points of interest (perhaps because they had already been there), so we added a skip button which would reduce frustration when navigating through the world.


#Changing the styling of the map in the app
From previous images of the mockups it is clear, that the regular app is not meant for the use we are putting it to. It provides too much unnnececary information. For instance, the yellow "40" signs are of no particular use to a tourist walking on foot. Because of this, we made a custom map style, which excludes most unnececary information and additionally brings the map in-line with the applications color scheme.

The map style can be found here: https://snazzymaps.com/style/82926/reduced-jade









