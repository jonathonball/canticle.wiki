This guide is for contributors to this project.  If you have a general issue with or feature request for Canticle, please open an issue here on Github.

# What's in the backlog?

The [backlog](https://tree.taiga.io/project/jonathonball-canticle/backlog) is where you create top-level user stories.  Each story should be a short description of a feature of Canticle. 

Example story title:
- "I can make the app hack SETI and confirm extraterrestrial life"

It's okay to be somewhat broad in the title, but it should still be a single unit of work.

# What's in the Taskboard?

The Taskboard shows each story that is in the current sprint.  You can find a link to the Taskboard in the [backlog](https://tree.taiga.io/project/jonathonball-canticle/backlog).

Example taskboard:
- https://tree.taiga.io/project/jonathonball-canticle/taskboard/carnage-1?milestone=185157

## This thing sucks
If you find the Taskboard awkard you can avoid it entirely.  
    - You can see each story in the current Sprint in the [backlog](https://tree.taiga.io/project/jonathonball-canticle/backlog)
    - You can open the story in its own page directly from the [backlog](https://tree.taiga.io/project/jonathonball-canticle/backlog)
        - In the story page you can manage its Tasks

## What's essential?
Top-level stories (also seen in the [backlog](https://tree.taiga.io/project/jonathonball-canticle/backlog)) are the leftmost column of the Taskboard.
    - Top-level stories have:
        * Detailed descriptions
        * Have story points
        * Have sub "Tasks" that serve as UATs

Each top-level story will have a number of Tasks.      
    - Tasks
        * Tasks represent short user stories that serve as UATs
        * Rarely have detailed descriptions
        * Do not have story points
        * Can be as simple as repeating the name of the top-level user story
        * Starts in status new. (Second column of Taskboard) 

# Workflow

## Developers
1. Developers can choose from stories that are:
    - Unblocked
    - Unassigned
    - Status "New"
2. Assign each Task in the story to yourself and change each status to "In Progress".
3. Update development from canticle's main github development branch
4. Create branch off of development with an integer only title, same integer as the story number in tiaga.
    * Example: `git checkout -b 42`
    * Tasks don't get their own branches
    * You don't have to separate tasks between commits, code however works for you.
    * While working you can add Tasks, they will also serve as defacto testing instructions.
5. Code
6. Do your own testing
7. Push integer titled branch to origin
    * Finish commiting changes.
    * `git push origin 42`
8. Unassign Tasks
9. Change each Task status to "Ready For Test"
10. Create pull request
11. Post link to pull request as comment in top-level story.

Note: If testing for a story involves merging with development, another dev should test the ticket. If that's the case, assign it directly to them.

## Testers
1. Testers can choose from stories that are:
    * All tasks unassigned
    * Status "Ready to Test"
2. Assign each Task to yourself
3. Open a shell and `cd` to your Canticle install directory
4. Copy your database file (default `canticle.sql`) to a safe place
5. Change to development
    * `git checkout development`
6. Update development
    * `git pull origin development`
7. Change to the branch you are testing.
    * The branch name is an integer, same integer as the top-level user story.
    * `git checkout 42`
    * `git pull origin 42`
8. Update node modules
    * `npm install`
9. Test each Task in the story
    * If it works as advertised, change the status to "Closed"
    * If you can't make it work do the following:
        * change the Task status to "In Progress"
        * assign it to the original developer
        * open the Task and make a comment about why you can't make it work
        * continue testing the other Tasks, if possible please

## Planning

Tasks to complete as a group during the monthly meeting:
* Move stories from the backlog and into the sprint.
* In the Taskboard go through each top-level story in the sprint and write the tasks, if needed.
* Developers will estimate each top-level story using whatever type of poker they want that night
* Ask for a volunteer to update README.md



