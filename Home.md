Welcome to the atjax wiki!

# trying some documentation

### quick references/ links for handy git commands
* some key commands

```
some code snippets
```

### commands needed while setting up workspace
on several occasions while working in a non-active-development role, you will find your self setting up blank and new workspaces just to get started with trying out coding samples and examples .. these following commands will help you for setting up one; the tech stack considered is java/ gradle/ git

```
git --version
gradle --version
java -version
which java
// NOTE: if there is no admin-access available to adjust system environment variables, make use of gradle.properties file under c:\users\RACF\.gradle\
git clone <http url of app> -b release/1.2.3 app-folder-on-local
// update app names for similar branches using settings.gradle
gradle clean build -x test
gradle cleanEclipse eclipse
git update-index --assume-unchanged <filename> // this places temporary ignore on that file
gradle test jacocoTestReport

// following commands will be needed to configure git on your local workspace
git config --global user.name "author-name"
git config --global user.email "authors@email.com"
git config --global core.autocrlf

```

### commands to run for day-to-day usage
```
run "git branch" == see how many branches you have on local and which is current
run "git branch -r" == see only remote branches
run "git branch -a" == see local as well as remote branches
run "git status" == verify at what state is your local workspace
run "git pull" == get latest changes from remote into local workspace
run "git checkout <branch-name>" == switch branch to the one you want
run "gradle clean build -x test" == see if the source code is compiling correctly
only after above start doing local changes

// while working with team of developers, following will be handy
git stash show
git stash save "message"
git stash pop stash@{2}
git stash apply
git reset filename.txt 

```

### commands to give you oversight
```
git log --since"1 week ago" --untill="yesterday"
git whatchanged --since="1/1/2021"
git whatchanged --since="1 week ago"
git whatchanged --since="last Tuesday"
git shortlog -sn --since=2022-01-01 --all  // who committed most changes since given date
git log --pretty=format: --name-only | sort | uniq -c | sort -rg | head -10
git log --since=3.weeks --pretty=format: --name-only | sort | uniq -c | sort -rg | head -10
git log --first-parent release/1.1.1 --pretty=format:"%h%x2C%x22%an%x22%x2c%aI%x2c%x22%s%x22"

// sadly gitinspector has not been working since its version of 2019; it used to give a very good overview
gitinspector -HlmrTw --since=2021-03-23 --format=htmlembedded > output_report.html
gitinspector --metrics --timeline --hard --since=2021-03-23 --format=htmlembedded > report.html

```
