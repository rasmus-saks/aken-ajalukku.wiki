1. The app supports at minimum Android 4.1 (>95% market share)
  * That information is stated here: [https://github.com/rasmussaks/aken-ajalukku/blob/master/App/app/build.gradle#L9] (https://github.com/rasmussaks/aken-ajalukku/blob/master/App/app/build.gradle#L9) (Android SDK version 16 means 4.1)
2. The app supports both Estonian and English
  * In settings menu the user can choose between Estonian and English language and the application reflects the selection.
3. The app file size downloaded from Play Store is at most 20 MB
  * In the Play Store the current size is 2.25 MB
4. The user is able to visually discern if they are close enough to a PoI to view it in detail
  * The markers in the application are different colour and have a different icon on them. Real user tests confirm effectiveness here: [User Testing Notes](https://github.com/rasmussaks/aken-ajalukku/wiki/User-testing-notes) 
5. Memory usage should not exceed 50 MB during normal usage
  * [Starting a journey with two PoIs](http://i.imgur.com/DQSP2r3.png)
  * [Starting a journey with twelve PoIs](http://i.imgur.com/yYYQkUU.png)
6. CPU should not exceed 25% over 5 seconds.
  * See pictures above