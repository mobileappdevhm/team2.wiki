# Features
* Code Quality
* Features
   - Settings Page
   - CIE Tracking Page
   - Local SQL Backend
   - Data Model Overhaul
   - Firebase Messaging
   - [Management Server](https://github.com/mobileappdevhm/cie-server-team-2/wiki/Sprint-2---Review)
* Bugs, Bugs, Bugs...
* Issues/Difficulties
* [Download](https://github.com/mobileappdevhm/team2/releases/tag/v2.0)
## Code Quality
Coverage is now tested with coveralls. We ensure new tests are being written by having made an improvement in coverage a requirement to merge.
## Features
### Settings Page
One of the last open features we still had to implement was the settings and profile page. We adressed both of these issues in this sprint and implemented this.
### CIE Tracking Page
We also added full functionality and views to allow CIE course tracking for past courses. Using the Local SQL database we allow users to store and record past CIE courses and show progress towards the certificate.
### Local SQL Backend
We implemented a local SQLite Backend to alleviate the need to constantly pull data from the website. This speeds up the app and saves traffic. Our data model is now optimized to be more adapted to database storage.
### Data Model Overhaul
As mentioned, we overhauled our Datamodel to avoid using Futures in Widgets (to make them testable). Also, we tried to improve the data model so that we can more easily store it in the local SQLite database. At the same time, we adapted it to the data model we use in our API.
### Firebase Message
To facilitate notifications about e.g. course scedule changes, we decided to implement Firebase Messaging. Notifications are - right now - manually deployed from the Management Server, there is however the option to do this automatically.
## Bugs, Bugs, Bugs...
We discovered some more bugs, i.e. when trying to test with the path_provider libary, as well as a travis bug.
## Issues/Difficulties
Once again, one of our issues were the bugs we discovered that changed the things we had/wanted to do, which in turn led to some extensive last minute changes. We had some minor communication issues where issues on the github weren't explained in great enough detail. 
