## Contents

* Step 1: Start with the right tools
* Step 2: Create a fork
* Step 3: Clone the repository
* Step 4: Create a branch
* Step 5: Explore the workspace
* Step 6: Find some text
* Step 7: Install Ruby
* Step 8: Generate a preview

## Tutorial

### Step 1: Start with the right tools 

1. Read the [guidelines](https://github.com/magento/merchdocs/blob/master/.github/CONTRIBUTING.md#get-started) for Magento contributors.
1. Before you begin, download and install the following software:
 
   * [GitHub Desktop](https://desktop.github.com/)
   * [Visual Studio Code](https://code.visualstudio.com/download))
   * [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) (optional)

1. If necessary, open a [GitHub](https://github.com/) account.
1. The GitHub repository is public and read access is available to everyone. To request read/write access, do one of the following:
1. Create a ticket in the [Jira DOC project](https://jira.corp.magento.com/projects/DOC/issues/DOC-199?filter=allopenissues) and request read/write access to the `merchdocs` GitHub repository.
1. If you need help, contact one of our documentation managers on Slack or by email:

   * @tilling	[Leslie Tilling](tilling@adobe.com) - Manager, Technical Writing
   * @jmattew	[Jeff  Matthews](jmatthew@adobe.com) - Manager, Technical Writing

1. Sign in to your GitHub account and open the `merchdocs` repository.

### Step 2: Create a fork

As an external contributor, you need to fork the `merchdocs` repository under your GitHub account. A fork is a remote-to-remote copy of the repository that resides on GitHub. To learn more, see [Forking Projects](https://guides.github.com/activities/forking/).

1. In the upper-right corner, click **Fork**.
1. When asked where to fork the `mechdocs` repository, click the name of your personal GitHub account or organization.
1. Wait a few moments for the fork to be created. 
The upper-left corner of the page shows the path to your fork from your account and that it was forked from `magento/merchdocs`.
 
### Step 3: Clone the repository

From your fork, the `merchdocs` repository points to the `master` branch, which contains content that is currently in production. In this step, you will create an exact copy of the 'merchdocs' repository to your local computer.
 
1. To clone the `merchdocs` repository, click the green **Code** button. Then click **Open with GitHub Desktop**.
1. When prompted to confirm, click **Open GitHub Desktop app**. It might take a few minutes to clone the repository.
1. On the GitHub Desktop main menu, go to **Repository** > **Repository Settings**.
1. In the left panel, choose **Fork Behavior**. 
1. Verify that your fork is set to **contribute to the parent repository**.
1. Click **Save**.

### Step 4: Create a branch

Rather than risk working in the master branch, your routine work will always take place in a separate branch that is usually based on the master branch. However, if your updates are scheduled to go live as part of a specific release, your working branch will be based on the release development branch rather than master.  For example, the 2.4.x-develop branch contains updates to be merged with the master branch at the time of release.
 
As a best practice, your work should be associated with an issue in the Jira DOC or GitHub project. The issue might be a request to document a new feature, process or UI change, to clarify instructions or correct an error. Usually a separate branch is created for each issue.  When you create a working branch for an issue, include the issue number in the branch name for reference. After your updates pass review, they are merged into the master branch and published, and your temporary working branch deleted.

1. In the header of GitHub Desktop, click **Current Branch**. Then in the menu, click **New Branch**.
1. Name the branch `my-branch`.  Accept the default option to base the branch on master and click **Create Branch**. 
1. When you return to GitHub Desktop, look for the fork and branch icons in the header just before the _Current Repository_ and _Current Branch_.
1. To open your branch in the editor, click **Open in Visual Studio Code**.

### Step 5: Explore the workspace

### Step 6: Find some text

### Step 7: Install Ruby

### Step 8: Generate a preview
