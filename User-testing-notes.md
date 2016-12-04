The goal of this document is to detail the user testing acceptance tests

Disclaimer: It has to be noted that anyone working in the field of user experience would reject the premise of doing user testing at the end of the project. The biggest value is attained when running user tests early in the development process. This is because user testing reveals flaws in the user experience that can be fixed, but if user tests are run at the end of development, the results of the user testing is close to useless. This information is not actionable, as there is no one to act on it. 

###Description

As non-functional requirements only features a point of "The user is able to visually discern if they are close enough to a PoI to view it in detail" (NFR 4), we decided to run general user tests by observing 10 people using the app and  asking them to explain what is going on. 

We did this as an exploratory process to gather information about the usability of the system. We did these tests with minimal interference so we would not influence the user to act in the expected fashion. Essentially, this was the [talk-aloud protocol](https://en.wikipedia.org/wiki/Think_aloud_protocol). When the people said something interesting, we asked them to elaborate in an encouraging way (ex: "Hmm.. I see. Why is that?")

After the test, we asked the user to explain why there were two different markers. 

###Sample size

We did this process with 10 people of whom 6 were men and 4 were women. The average age was around 24 with the oldest person being 30. 4 of the people were total strangers recruited from a coffee shop. All tests were done with the subject's approval. The user tests were conducted over two days (a Friday and a Saturday).

###The findings

7 people tried pressing on the PoI far marker and 4 said, that the resulting screen was something they expected.

All of the people who pressed the PoI far marker pressed the button that results in directions.

9 people tried clicking on the PoI close marker and 9 correctly expected to see some sort of video. 

4 people were reluctant to press the "Select Journey" button saying that they were not sure what the button did. They all eventually pressed it.

5 people felt that the "Start Journey" interaction was unexpected.

10 people were very confused at the interaction when stopping the journey. (When stopping the journey, the screen essentially flickers for a moment and then displays the "start journey" screen which is almost identical, technically the stop journey button should be red, but this was postponed due to technical problems related to how button are colored in runtime). 

3 people tried swiping down some drawer (this was an initially intended interaction we did not get to implement due to time constraints)

One person commented that the interface "looked like it was made by students". When asked to elaborate, he cited the lack of polish in the animations and interactions. 

One person tried pressing the android built-in back-button on the "start journey" screen and was surprised, when it brought them back to the map instead of sending them to the journey list. 

When asked to later explain the difference between the two markers, all 10 successfully identified, that one marker is displayed when the point of interest is too far for the person to view it. 

2 people mentioned that they found this limitation to be contrived, when asked to elaborate, one mentioned that they understood this as some sort of decision to make the app more game-like, the other said that they felt frustrated by the artificial barrier and did not like it at all.


###Analysis

The user tests showed that the non-functional requirement seems to be successfully implemented. We also uncovered a lot of usability problems that currently will not be fixed in the actual app. This might be useful if anyone was to ever continue development on the app. 