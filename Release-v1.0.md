# Features:
* ["Background Work"](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#background-work)
* [Features Completed](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#completed-features)
    * [Homepage](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#homepage)
    * [Course Overview](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#timetable)
    * [Timetable](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#timetable)
    * [Maps](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#maps)
    * [Favorites](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#favorites)
    * [Mock Data](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#mock-data-provider)
    * [Loading Animation](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#loading-animation-)
* [Issues/Difficulties](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#issues--difficulties)

## Background Work
Setting up and getting used to github and working in a team can be pretty time consuming - However, we believe that we ended up with a good workflow, that respects multiple important aspects. 
Our personal highlights are:
* **Protected branches** - Protected branches ensure that no changes are pushed directly to the master or sprint branches that could break them. Instead we use feature branches that are merged in the sprint branch, including every commit having to pass the travis build which ensures code quality
* **Travis** - Our build script is quite advanced in that it uses multiple build stages and multiple jobs
* **Automatic format check** - Our travis script checks if files are formatted correctly according to dartfmt and if filenames meet dart conventions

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

## Issues / Difficulties
* No tests for Widgets that use `.then`(?) - Sadly, we couldn't test a large part of our app, as it uses Futures to represent potentially waiting for downloaded data. Apparently flutter has some problems in testing these widgets. We have opened an issue on the official flutter github for this.
* Calling setState() when the widget isn't drawn anymore - this can happen when using the already mentioned futures. It causes some ugly errors and potential leakage. Fix: use `if (mounted)` before calling `setState()`
* Dartfmt - Many of our pull requests failed because of the required dartfmt formatting - this however has improved readability drastically
