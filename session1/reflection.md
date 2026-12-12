1. Why is commit history useful when maintaining software? Give one example using your own commits.
-Commit history is useful because it allows developers to track changes made to a project and understand its development over time. It helps identify when a problem was introduced and makes it easier to return to an earlier version if something goes wrong. 
-For example, in my practical, I created several commits when adding the README file, updating my student information and creating the .gitignore file. By checking git log --oneline, I could see the changes I had made and identify which commit contained each update.

2. What is the difference between Git and GitHub? Use your two repositories as examples.
-Git is a version control system that allows developers to track changes, create commits and manage branches on their computers. GitHub is an online platform that hosts Git repositories and provides collaboration features. 
-In my practical, I used Git to manage changes in my local scm-lab-evidence repository, while GitHub stored the online version of that repository. 
-I also used GitHub Skills' skills-introduction-to-github repository to practise creating branches, commits and pull requests.

3. What risk is reduced by using a branch and pull request instead of changing main directly?
-Using a branch and pull request reduces the risk of introducing mistakes or bugs directly into the main version of a project. It allows developers to make changes separately and review them before merging into the main branch. This also gives other team members an opportunity to check the changes and provide feedback. As a result, it helps maintain code quality and prevents untested changes from affecting the main project.

4. Which commands changed only your computer, and which commands changed GitHub?
-Commands such as git init, git add, git commit, git status, git diff, git log, git switch and git merge changed or managed the repository on my local computer. The git remote add origin command also configured the remote connection locally. 
-Commands such as git push uploaded my commits and changes to GitHub, while git pull downloaded and integrated changes from GitHub into my local repository. Therefore, I learned that committing saves changes locally, while pushing sends those commits to the online repository.