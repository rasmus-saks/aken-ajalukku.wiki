## Introduction

The first iteration consisted mostly of documentation and meetings with the customer. During the first iteration we also created the first low fidelity mockup. In the second iteration we started with building the core feature set and created a high fidelity mockup to base the app's appearance on. In the third iteration, we fleshed out the app with all the other core functionalities and added automated tests. In the fourth iteration, we finalized the design, improved usability and built a content management system from the ground up.

## What should have been done differently?

We found that usability tests should have been done as soon as possible, because leaving them for the last iteration means they will have no effect on the end product, however if they had been done after the first iteration, the errors could have been easily fixed and all future decisions would have been made from a much more informed standpoint. 

Looking back at the work we did in the first iteration with the knowledge we have now, we would have done things very differently depending on how the grading system. If the grading system was the same, we would have written down the requirements using use cases instead of an interactive mockup based documentation, because our mentor is more familiar with this style of documentation. However, realistically, the style of documentation should depend on the project itself. If design is important, a mockup based documentation should be preferred. If not then detailed use case based documentation is preferable.

## What went well?

Our clients were very easy to co-operate with. Additionally, they were always informed of our progress and were always involved in making important decisions. The clients were also very understanding and reasonable and highly valued our input and ideas. 

In the fourth iteration the client asked us to prioritize the CMS over all other features. We accepted the challenge and ended up essentially doubling our scope to deliver a fully working content management system in addition to our already existing Android application. Since this is a consumer-facing application, we concentrated on design and usability and we believe hit the mark.

## What kind of changes were made during the development process?

We made a number of design changes over the course of the project. For an overview of those, see [Design notes](https://github.com/rasmussaks/aken-ajalukku/wiki/Design-notes). 

We made multiple large refactorings to our codebase, which made subsequent changes to the code much easier. For instance, we created an abstract superclass `AbstractMapActivity` with common map operations and extended it in `MapActivity` and `JourneyActivity`, which made the two activities much easier to write. 

## Customer's plans

Because of financial reasons, the future of the developed app is uncertain. If the client can acquire funding, the app is expected to be launched in Q3 2017. However, before launching, the client would like to further develop the functionality of the application.