# Step 1: Create a New Branch
Navigate to the Cloned Repository on Your Local Machine:

Open your terminal (or Git Bash on Windows) and navigate to the directory where you cloned the repository.

Create a New Branch for Your Changes:

It's essential to give your branch a meaningful name that reflects the changes you plan to make. If you're working on a specific feature, use a feature identifier in the branch name. If you're fixing a bug, include the bug number or a brief description.

To create a new branch and switch to it, use the following command:


`git checkout -b my-feature-branch`
Replace "my-feature-branch" with a descriptive name for your branch.

# Step 2: Make and Commit Your Changes
Make the Necessary Changes to the Code:

Use your preferred code editor to make the required changes to the codebase. This can include adding new features, fixing bugs, or making improvements.

Save Your Work:

After making the changes, save your work in the code editor.

Stage the Changes to Be Committed:

Before committing your changes, you need to stage them to let Git know which files you want to include in the commit. Use the following command:


`git add .`
This command stages all the changes you've made.

Commit the Changes with a Descriptive Message:

It's essential to provide a clear and descriptive commit message that explains what you've changed. Use the following command to commit your changes:

`git commit -m "Added a new feature"`
Replace "Added a new feature" with a concise and meaningful description of the changes you made.

# Step 3: Push the Changes to the Designated Branch 
Push Your Branch to Your Designated Branch: 

Push your local branch to your forked repository on GitHub using the following command:

`git push origin <my-feature-branch> <main or any other branch your creating pull request from>`

note: <> is not part of git syntax and are only used to show two different branches 

Replace "my-feature-branch" with the name of your branch.

# Step 4: Create the Pull Request

Open your web browser and navigate to your link on our local machine to GitHub.

Initiate the Pull Request:

Press the green button "Pull Request" to initialize pull request 

Provide a Descriptive Title for Your Pull Request:

In the pull request creation form, enter a title that clearly describes the purpose of your pull request.

Add Additional Comments:

Use the comment box to provide more details about your changes. Explain what the pull request accomplishes, why it's necessary, and any relevant information.

Reference Related Issues (Optional):

If your pull request is related to an issue in the repository (bug report, feature request, etc.), you can reference it by mentioning the issue number in your comment using a hashtag, like Fixes "#123". 
Here is the full documentation: https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword 

Review Changes and Create Pull Request:

Review the changes in the "Files changed" tab to ensure everything looks correct. When you're satisfied, click the "Create pull request" button.****