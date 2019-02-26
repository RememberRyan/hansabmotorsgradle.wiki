# Hansab task breakdown

Development steps taken:

## New github repository
![new repo](https://imgur.com/FMMLWGJ.png)
1. Create the repository.

![](https://imgur.com/B5LQE4n.png)
2. Copy the clone url.

## Cloning the git repository in IntelliJ IDEA
![step1 of git clone](https://imgur.com/SD0mqkw.png)
![step2 of git clone](https://imgur.com/nBBnxhh.png)
3. [https://github.com/RememberRyan/hansabmotorsgradle.git](https://github.com/RememberRyan/hansabmotorsgradle.git) 

## Project generation with Spring Initializr. 
![](https://imgur.com/tA6gD49.png)
4. Download it into your project folder that was created after cloning the git repository.

5. Extract the contents to the parent folder.


## Import project option with IntelliJ
![](https://imgur.com/oGUYj4Z.png)

6. Import

![](https://imgur.com/8QXzuSZ.png)

7. Choose ‘Gradle’

![](https://imgur.com/zh4wHXB.png)
8. Make sure the following options are selected. Click ‘Finish’ to proceed to the next screen.
### Terminal 
9. Create git ignore file

`$pwd // make sure you’re in the correct directory`

`$touch .gitignore // to create the (hidden) file`

`$vim .gitignore // an editor`

### VIM
10. Inside the .gitignore file, add: 

`.idea/ `

11. [Save and quit your saved VIM amendment to .gitignore file](https://kb.iu.edu/d/adxz)
To get into it, press Esc and then : (the colon). The cursor will go to the bottom of the screen at a colon prompt. Write your file by entering :w and quit by entering :q. You can combine these to save and exit by entering :wq. However, if you're finished with your file, it's generally more convenient to type Shift-z-z from command mode.

### 12. Terminal
`git add .`  

// unwrited changes, so add to stage. The ‘dot’ adds subfiles

`git commit ‐m "basic structure created"`


### 13. build.gradle
`apply plugin: 'org.springframework.boot'`

The above line within the build.gradle file is needed to run the project from the CLI

`apply plugin: 'io.spring.dependency­management'`

Controls all the dependency versions according to what we set as the springBootVersion

### 14. Terminal
`gradle bootrun`

Run the application with additional Spring Boot features

![](https://imgur.com/MCSbOY0.png)
Success!

![](https://imgur.com/CMib2aM.png)
15. Disabling dependencies not currently in use (to be used later)

![](https://imgur.com/gZYFW0c.png)

Gradle check performed and passed.

## 16. Git: Master branch commit
### Terminal
`git update`

`git status`

`git add .`

`git commit ‐m "master branch initial commit. Tests complete. Some dependencies disabled"`

`git push`

## 17. Front End preparation/conversion
### gradle.build
`implementation('nz.net.ultraq.thymeleaf:thymeleaf­layout­dialect')`

Added thymeleaf layout dependency

### 18. IntelliJ project structure
![](https://imgur.com/rZsQSRU.png)

New directories created within ‘resources’ for the theme page assets to be placed accordingly.

[Git checkout:](https://stackoverflow.com/a/47631215) [new branch](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches)
### Terminal
`$ git pull`

Before creating a new branch, pull the changes from upstream. Your master needs to be up to date.

`$ git checkout -b feature/layout`

Create the branch on your local machine and switch in this branch

`$ git push origin feature/layout`

Push the branch on github

