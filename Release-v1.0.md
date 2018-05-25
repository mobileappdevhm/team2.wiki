<p align="center">
<img src="https://github.com/mobileappdevhm/team2/blob/BullshitPingu-patch-1/res/sprint1.png"/>
</p>

# Features:
* [Code Quality](#code-quality)
* [Features Completed](#completed-features)
    * [Homepage](#homepage)
    * [Course Overview](#timetable)
    * [Timetable](#timetable)
    * [Maps](#maps)
    * [Favorites](#favorites)
    * [Mock Data](#mock-data-provider)
    * [Loading Animation](#loading-animation-)
* [Issues/Difficulties](#issues--difficulties)
## Code Quality
How do we ensure code quality?
- protected master and sprint branches - instead we're using **feature branches**
- **two man rule** for merging feature branches into sprint branches
- dartlang style guidelines for formatting - enforcing readable code by using **dartfmt**
- dartlang style guidelines for filenames - enforcing lowercase_with_underscores by using _homemade_ **bash script**
- static code analysis - avoiding errors by enforcing **flutter analyze**
- unit tests - enforcing **flutter test**

## Completed Features

### Homepage
We agreed to try out multiple styles of a homepage, one using the Bottom Navigation Bar and one using a Drawer Menu. We will decide on which style to use in the end on a later date.
<p align="center">
<img src="https://i.imgur.com/aAqm49ol.jpg"/>
</p>

### Course Overview
We implemented a color-coded, scrollable overview of courses.

<p align="center">
<img src="https://i.imgur.com/7Ccr9wul.jpg"/>
</p>

Course details are also visible

<p align="center">
<img src="https://i.imgur.com/VKeiYgkl.jpg"/>
</p>

### Timetable
The Timtable view allows the user to which courses he has today and which he has the follwoing week(next 7 days).
On this view he can see all the essential inforamtion about the course. In the next sprint a plausability check(are your courses to close to each other) and a redirect to the main course page if the timtable entry is tabbed will be added.

<p align="center">
<img src="https://github.com/mobileappdevhm/team2/blob/Wiki/Timtable.PNG"/>
</p>

### Maps

<p align="center">
<img src="https://i.imgur.com/wpmoYdxl.jpg"/>
<img src="https://i.imgur.com/4t2kILrl.jpg"/>
</p>

### Favorites
Heart icons in each course entry of the list allow the user to save the course as a favorite. They can then go to the favorites section to see a list of their saved courses at any time. 

### Mock Data Provider
Seeing as we need data to test some features, we decided to implement a data provider that can provide data for every object that we currently use in our app.

### Loading Animation ;)

We have taken a deep look down to user experience and decided that it would maximize user satisfaction by adding this loading animation:
<p align="center">
<img src="https://github.com/mobileappdevhm/team2/blob/sprint1/res/anim_cow.gif"/>
</p>

Especially appealing to exchange students from india (Praise the cow)!

## Issues / Difficulties
* No information regarding timetable / location / credit points (neither ECTS nor US) in CIEApp Wiki
* No tests for Widgets that use `.then`(?) - Sadly, we couldn't test a large part of our app, as it uses Futures to represent potentially waiting for downloaded data. Apparently flutter has some problems in testing these widgets. We have opened an issue on the official flutter github for this.
* Calling setState() when the widget isn't drawn anymore - this can happen when using the already mentioned futures. It causes some ugly errors and potential leakage. Fix: use `if (mounted)` before calling `setState()`
* Dartfmt - Many of our pull requests failed because of the required dartfmt formatting - this however has improved readability drastically

## Goals for next sprints
- Graphical refinement (eg. details page and timetable)
- Search / Filter
- Settings
- external apps (Calendar / Maps)
- Using a real API 
- signing up for courses
- view accumulated credit points
- deciding upon drawer vs buttonnavigationbar
- praising the cow
