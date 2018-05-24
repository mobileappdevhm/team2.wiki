# Features:
* ["Background Work"](https://github.com/mobileappdevhm/team2/wiki/Release-v1.0#background-work)
* [Features Completed]()
    * [Timetable](https://github.com/mobileappdevhm/team2/wiki/Timtable---View)
* [Issues/Difficulties]()

## Background Work
Setting up and getting used to github and working in a team can be pretty time consuming - However, we believe that we ended up with a good workflow, that respects multiple important aspects. 
Our personal highlights are:
* **Protected branches** - Protected branches ensure that no changes are pushed directly to the master or sprint branches that could break them. Instead we use feature branches that are merged in the sprint branch, including every commit having to pass the travis build which ensures code quality
* **Travis** - Our build script is quite advanced in that it uses multiple build stages and multiple jobs
* **Automatic format check** - Our travis script checks if files are formatted correctly according to dartfmt and if filenames meet dart conventions

## Completed Features

### Homepage
We agreed to try out multiple styles of a homepage, one using the Bottom Navigation Bar and one using a Drawer Menu. We will decide on which style to use in the end on a later date.

_insert image 1 here_ ![Drawer Home](https://i.imgur.com/aAqm49ol.jpg)

### Course Overview
We implemented a color-coded, scrollable overview of courses.
_insert image here_

Course details are also visible

![Course Details](https://i.imgur.com/VKeiYgkl.jpg)

### Timetable
The Timtable view allows the user to which courses he has today and which he has the follwoing week(next 7 days).
On this view he can see all the essential inforamtion about the course. In the next sprint a plausability check(are your courses to close to each other) and a redirect to the main course page if the timtable entry is tabbed will be added.

![PhoneScreen](https://github.com/mobileappdevhm/team2/blob/Wiki/Timtable.PNG)

### Maps

### Favorites

### Mock Data Provider
Seeing as we need data to test some features, we decided to implement a data provider that can provide data for every object that we currently use in our app.

### Loading Animation ;)