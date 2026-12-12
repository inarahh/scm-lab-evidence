#Session 2 Reflection

Q1. How do Issues and pull requests together support change control?
-Issues and pull requests work together to make software changes easier to manage and track. 
-An Issue records the reason for a change, the problem that needs to be solved and the expected result. 
-A pull request shows the actual changes made and allows them to be reviewed before merging into the main branch. 
-This helps ensure that every change has a clear purpose and is properly checked before being accepted.


Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
-The merge conflict happened because two different branches modified the same line of a file with different content. Git could not automatically decide which version should be kept. A team can reduce these conflicts by communicating regularly, dividing tasks properly, making smaller changes and frequently updating their branches with the latest changes from the main branch. This can help avoid multiple developers editing the same part of a file at the same time.


Q3. What would be lost if people merged straight into main without a pull request?
- If developers merged changes directly into the main branch without using pull requests, the project would lose an important review and checking process. Other team members would not have the opportunity to identify mistakes, suggest improvements or check whether the changes meet the requirements. It would also be harder to track who reviewed the changes and why they were made. As a result, the risk of introducing bugs and reducing software quality would increase.
