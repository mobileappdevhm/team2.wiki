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