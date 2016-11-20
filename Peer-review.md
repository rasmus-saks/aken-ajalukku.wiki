This is our peer review of [xLaw for Android](https://github.com/riimeik/xlaw-android).
This peer review is based on the commit with hash [746ccf9](https://github.com/riimeik/xlaw-android/commit/746ccf9d62c08b7438dae0e9d5b717e3e91c6cce)

# Installation
The build process was described well. We had no problems building or running the application.

# Code Review
Overall code quality is good. Some issues that we found are as follows.

## Code style
1. The class `eu.xlaw.LawActivity.lawDataLoader` should be named `LawDataLoader` as per Java naming conventions and the general coding style used throughout the project.
2. The packages `eu.xlaw.JSON`, `eu.xlaw.XML` and `eu.xlaw.XML.Elements` should be in all lowercase to avoid confusing them with class names as per Java naming conventions.

## Redundant code
1. The method [`eu.xlaw.JSON.XlawEntry#fromJsonObject`](https://github.com/riimeik/xlaw-android/blob/master/app/src/main/java/eu/xlaw/JSON/XlawEntry.java#L37) declares exception `ParseException` which is never thrown
2. The method [`eu.xlaw.XML.XMLHierarchyGenerator#generateXMLResource`](https://github.com/riimeik/xlaw-android/blob/master/app/src/main/java/eu/xlaw/XML/XMLHierarchyGenerator.java#L127) declares exception `XPathExpressionException` which is never thrown
3. Unused imports in `eu/xlaw/XML/Elements/LawElement.java`, `eu/xlaw/SearchTests.java`, `eu/xlaw/SearchTests.java` and `eu/xlaw/XML/XMLHierarchyGenerator.java`

## Performance issues
1. [`eu/xlaw/XML/XMLLawDocument.java:87`](https://github.com/riimeik/xlaw-android/blob/master/app/src/main/java/eu/xlaw/XML/XMLLawDocument.java#L87), [`92`](https://github.com/riimeik/xlaw-android/blob/master/app/src/main/java/eu/xlaw/XML/XMLLawDocument.java#L92) - string concatenation using += in a loop. It is better to use `StringBuilder` in these situations.
2. [`eu/xlaw/db/DbCommons.java:118`](https://github.com/riimeik/xlaw-android/blob/master/app/src/main/java/eu/xlaw/db/DbCommons.java#L118) - severe performance issues when loading abbreviations on the app's first startup. An insert query is done in a loop synchronously for every one of the loaded 371 abbreviations without using a database transaction. This results in a first startup time of around 25 seconds. Wrapping the loop in a transaction reduces the startup time to about a second. See [this Gist](https://gist.github.com/rasmussaks/00c279d2bae47bf3ebe21c43c14c4328) for example code on how to do this.

## Possible bugs
1. [`eu/xlaw/XML/XMLHierarchyGenerator.java:110`](https://github.com/riimeik/xlaw-android/blob/master/app/src/main/java/eu/xlaw/XML/XMLHierarchyGenerator.java#L110) - dereference of `document` may produce `NullPointerException`
2. When switching between laws, occasionally the console is flooded with:
    ```
    W/SQLiteConnectionPool: A SQLiteConnection object for database '/data/user/0/ee.xlaw/databases/lawInfo.db' was leaked!  Please fix your application to end transactions in progress properly and to close the database when it is no longer needed.
    ```
    This is possibly caused by the `DbHelper` class having a publicly accessible constructor. See more info in [this post](http://www.androiddesignpatterns.com/2012/05/correctly-managing-your-sqlite-database.html)

## Tests
1. Compiling the tests produces a compiler error:

    ```
    [...]\app\src\androidTest\java\eu\xlaw\BrowsingTheLawTests.java:87: error: cannot find symbol
                    .check(ViewAssertions.matches(Matchers.withListSize(paragraphActivity.getParagraphElements().size())));
                                                                                         ^
      symbol:   method getParagraphElements()
      location: variable paragraphActivity of type ParagraphActivity
    ```
2. Commenting out that specific test makes the tests compile, but run with 2 failures:

    ```
    eu.xlaw.xLawTests > testIfCorrectXLawActivityOpens[Nexus_5_API_23(AVD) - 6.0] FAILED
            android.support.test.espresso.base.DefaultFailureHandler$AssertionFailedWithCauseError: 'with text: is "EPS | ¦1 | (5)"' doesn't match the selected view.
            Expected: with text: is "EPS | ¦1 | (5)"
    
    eu.xlaw.xLawTests > testIfCorrectXLawActivityOpensWhenClickingOnParagraph[Nexus_5_API_23(AVD) - 6.0] FAILED
            android.support.test.espresso.base.DefaultFailureHandler$AssertionFailedWithCauseError: 'with text: is "EPS | ¦1"' doesn't match the selected view.
            Expected: with text: is "EPS | ¦1"
    ```

# Usability & acceptance
1. First startup time is extremely long (see above, Code -> Performance issues -> 2). It is even possible to get an 'App Not Responding' notice 

    <img src="http://i.imgur.com/aWBkIT0.png" height="500"/>

2. Some 'Related links' views do not have a title. For example, Ehitusseadustik §11 section (2) points 1) through 11) show the following view: 

    <img src="http://i.imgur.com/C9KaXvJ.png" height="500"/>

3. Searching by abbreviations seems unintuitive. For example, it is unclear why 'EPS' matches 'Eesti Panga seadus' but 'EHS' does not match 'Eesti Haigekassa seadus'. The law's actual abbreviation ('HKS') is hidden from the user, which makes it more cumbersome to find the law. Some form of fuzzy searching might benefit in this regard.
4. Searching from the middle of a law name does not work. For example, searching for 'Panga' does not yield 'Eesti Panga seadus'. Although we know this is not a requirement, it seems weird seeing as searching this way does work inside laws.
5. The existence of xLaw information for any given point is not obvious from the user interface. The relevant user interaction currently leads to wild clicking of laws to find out if any of them has additional XLaw information. We recommend adding some sort of markers to relevant laws to prevent frustration and confusion.
6. The fact that favorited laws are available offline is not obvious in the application (hidden feature)