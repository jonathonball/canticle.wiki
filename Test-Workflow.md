## Find Tasks in 'Ready For Test'
- Open the [backlog](https://tree.taiga.io/project/jonathonball-canticle/backlog).
- Click "Sprint Taskboard" on the right sidebar.
- Find stories in which **all Tasks** are in 'Ready for Test'.
- If a task is in 'Ready for Test' but doesn't have testing instructions move it to back to 'New' and then make the dev feel bad about it.

## Identify the branch name
- Stories and tasks have a hashtag number in the Sprint Taskboard.  
- Branch names will always be the number of the **story** on the left side of Sprint Taskboard, not the task.
![instructional image](http://i.imgur.com/32Bbauu.png "Branches from stories, not tasks")

## Bring your development branch up to date:
```
$ git checkout development
Switched to branch 'development'
$ git pull origin development
From github.com:jonathonball/canticle
...
```

## Then checkout the branch you would like to test:
```
$ git checkout 3
Branch 3 set up to track remote branch 3 from origin.
Switched to a new branch '3'
```

## Run updates
```
$ npm install
```

## Test each Task in a Story
- Start the application on the branch and test each Task.
- If the Task passes its test move it to 'Closed' and make a comment like `GTG`.
- If the Task fails its test move it to 'New' and make a comment describing how to replicate the failure you experienced.

## Switch back to your main branch
- When you are finished test switch back to master or development if you are brave.
- Stories will be available on the development branch once the dev is notified by the tester that all tasks for a story are in 'Closed'.
- Stories will be available on the master branch at the end of each sprint.
```
$ git checkout origin master
$ npm install
```