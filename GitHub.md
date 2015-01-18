If you're looking for how to setup GitHub with Eclipse for FRC, scroll down.

### What is GitHub?

GitHub is basically a massive cloud for programmers. It allows multiple programmers to work on a project at the same time. 

### How does GitHub work?

GitHub works on **repositories**, or repos, basically huge folders that hold entire projects. There are basically two kinds of repositories: remote and local. The **remote** repository is what GitHub holds, and there are two types of remote repos, the main repo and the personal repo. The **main repo** is the project that everyone has access to and commit to. The **personal repo** is the one only you have access to, and you are free to change whatever you want. The **local repo** is what is held on your computer and that you can change directly. 

#### BadRobot GitHub

In team 1014, we use GitHub to hold all copies of our code, from the first week to the World Championship. The working code is held on the main repo, at github.com/BadRobots1014/BadRobot2014. When you want to work on the code, you **fork** the main repo. Forking it make copy in your personal repo. In order to get that code into your local repo, you need to **pull** into the local repository. After you make a change, you will **push** into the personal repository. After that, you send a **pull request** to the main repo, and if it is accepted, your code is now part of the main robot code.

### Why is it so useful?

First of all, it is clean, much better than sending emails of code everywhere. That would make programming a huge pain, and it would be extremely messy. Another reason is GitHub's ability to save old versions of code, so we can see what messed up in case something did mess up.

# Setting Up GitHub

Assuming that everything in the Setting up FRC Programming has been done, the first set up need to do is make a GitHub account. Once that's done, you need to fork this repository (top-right corner). This creates another repository. Then, copy this URL: **https://github.com/BadRobots2014/BadRobot2015**. (Not the period)

Now, open Eclipse. Click on File -> Import. Open the Git folder and click on "Projects from Git". Click on "Clone URI", then paste that link that you copied into the top box. Everything should fill except for the bottom part, and you should put in your credentials (click on Store in Secure Store, this makes your life easier) and continue. Then, make sure only master is checked and advance. Store the repository in C:\Users\"Your Username"\git\BadRobot2015 and click "Next". After that, click "Next" then "Finish". You should now have all of the code for the robot!

## Using GitHub

PAY ATTENTION TO THIS! This is critical to make sure that the robot's code is messed around. 

When you want to push something to your personal repository and submit a pull request, follow these steps:  
1. Make sure that everything has been committed and there are no run-time errors.  
2. Then, right click the project -> Team -> Remote -> Configure Push to Upstream  
3. Where the box says URI, change it (if necessary) to your personal repository (https://github.com/YourGitHubUsername/BadRobot2015)  
4. Once that is done, go down to Add..., then type "master" and click on the option in the dropdown menu. The line should read "refs/heads/master". This is normal, and you want this to happen. Do the same with the line below it and check Force Update. The final line should read "+refs/heads/master:refs/heads/master". DO NOT MESS WITH THIS LINE! Click OK, then Save and Push.  
5. Almost done. Now, right click the project -> Team -> Pull. Now the code should be on your local repository. 

When you want to pull from the main repo:
Do the same thing as above, except go to Team -> Remote -> Configure Fetch from Upstream. In the URI, you want the URI for the main repo (https://github.com/BadRobots1014/BadRobot2015). Do the same thing for the ref mappings, and click Save and Fetch. This should pull the code onto your local repository. If it doesn't let one of the leads know.