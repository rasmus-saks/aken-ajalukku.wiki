We use [Greenhouse](https://greenhouseci.com/) for our app's CI process.

# Process
The CI process listens to changes on our repository using a webhook, builds the project, reports the results on our Greenhouse project dashboard and then (if no errors are detected) deploys the new version to Google Play Store as an alpha version. The alpha version can only be accessed by our team and our clients. This makes it easy for all of us to test new versions as Google Play keeps the app on our phones updated.

# Testing
Greenhouse also runs our unit and instrumented tests. Currently, some instrumented tests fail because of unknown reasons on Greenhouse. We have contacted them about the issues and received a response on Nov 2 from Nikita stating that he would look into it and get back to us when he finds any information about it, but as of Nov 6 there has been no further communication from Greenhouse.