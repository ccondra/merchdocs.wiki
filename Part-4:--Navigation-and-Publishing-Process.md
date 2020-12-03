## Contents

Step 1: [Navigation](#step-1-navigation)<br />
Step 2: [Commit your branch](#step-2-commit-your-branch)<br />
Step 3: [Publish your branch](#step-3-publish-your-branch)<br />
Step 4: [Create a pull request](#step-4-create-a-pull-request)<br />
Step 5: [Complete review](#step-5-complete-review)<br />
Step 6: [Complete final checks](#step-6-complete-final-checks)<br />
Step 7: [Merge your branch](#step-7-merge-your-branch)<br />

## Tutorial

### Step 1: Navigation

Our documentation has a responsive theme that adjusts to the width of different devices. The navigation options are the same, but are displayed differently for each device.

1. Go to the published [Magento User Guide](https://docs.magento.com/user-guide/).

   On a desktop device, the main menu appears across the top of the page, and there are three columns of tiles on the landing page.
 
   _Magento User Guide – desktop view_

   Although the main menu isn’t available on a tablet or mobile device, the same options are available by clicking the menu button in the upper-left corner.

1. If you're working on a desktop computer, reduce the width of the browser window until the main menu at the top of the page disappears. 

   On a tablet, the main menu is replaced by the menu icon and there are two columns of tiles. 
  
   _Magento User Guide – tablet view_

1. Reduce the width of the browser window until there is only one column of tiles.  This is how the user guide looks on a mobile device.

   _Magento User Guide – mobile view_

2. Restore your browser to the normal desktop view. Then, go to **Configuration Reference** > **Sales** > **Payment Methods** > **Recommended Solutions** > **Braintree**.

    In addition to the sidebar navigation, the "On this page" section in the right sidebar has a link to each heading on the page. This additional navigation is generated automatically when the browser window is wider than 1200 pixels.

   _“On this page” navigation_

**YML Files**

The navigation is maintained in YML files that provide the menu options and links for each section of the navigation. Whenever you add a new topic, rename or remove a topic, or reorganize existing topics, you will need to update the related YML files. The navigation for the User Guide and Configuration Reference is located in different YML files.

1. Launch **GitHub Desktop** and verify the following:

   * The repository is `merchdocs`.
   * The current branch is `tutorial`.

2. Open your branch in **Visual Studio Code**.

**Configuration Reference navigation**

The _Configuration Reference_ navigation is located in a single YML file.

1. In the Explorer pane on the left, go to `src/_data/toc/config-ref.yml` and open the file in the editor.

2. Scroll down and find the following navigation labels:

   * “Sales” on line 89
   * “Payment Methods” on line 113
   * “Recommended Solutions” on line 116
   * “Braintree” on line 121

   _Configuration Reference navigation_

**User Guide navigation**

The User Guide navigation is maintained in multiple YML files that correspond to user guide sections.

1. In the Explorer pane on the left, go to `src/_data/toc/config-sales.yml`.

2. In the config-sales.yml file, scroll down and find the following:

   * “Payments” on line 202
   * “Recommended Solutions” on line 205
   * “Braintree” on line 217

   Although you’re not going to make any changes to the navigation at this time, now you know how to find the YML files for your bundled extension.

3. **Close** both YML files.

**YML file structure**

The following components define each entry in the YML file. Indentation controls the hierarchy and must be carefully preserved when you edit the file.

```
-  label:	(The text that appears in the navigation.)
   url: 	(Relative link to the published HTML file.)
   children:	(If applicable, identifies the next entries as subtopics.)
```

### Step 2: Commit your branch

So far, you have learned how to manage content in Markdown and commit your changes to your local branch.  Now you're going to publish your branch to the remote server, create a pull request in GitHub, and submit your content for review. The process is simplified because your branch of the forked repository has connections to the `master` branch of the Magento `merchdocs` repository.
  
1. Return to **GitHub Desktop**.

2. If there are any uncommitted changes in your branch, enter a description of each and commit them to the 'tutorial' branch.

### Step 3: Publish your branch

In addition to submitting your content for review and publication, in this part of the tutorial you will learn how to resolve common problems that might occur. To learn more, see our Contributor Guidelines on GitHub.

So far, the commits you have made to your local branch exist only on your local computer. After your branch is published, it will be visible to other users on GitHub.

Our GitHub server is an actual work environment and is not used as a sandbox.  So please do not actually commit your tutorial files to GitHub. The following instructions are for reference only. 

1. In order to commit changes to the server, you must be granted permission to join the MerchDocs GitHub project.  Speak to your manager, if necessary, to get the necessary permissions.

2. In GitHub Desktop, verify that the **Current Repository** and **Current Branch** are correct.

   This is especially important if you work on multiple issues in different repositories and branches.

3. When you are ready to publish your local branch to the server from GitHub Desktop, click **Publish your branch**.

 
   _Publish your branch_

4. In the GitHub Desktop main menu, go to **Repository** > **View on GitHub**.

   A note at the top says that you recently published content to a forked repository.
 
   _Branch published to GitHub_

5. Click **Compare & pull request**.

### Step 4: Create a pull request

The pull request is the beginning of your conversation with your review team and should provide all the information they need to understand and review your updates. The PR template provides an outline for each section.

1. Because the base branch defaults to master, always make sure that the correct base branch is selected. If you are working in a development branch, click base:master and choose the correct base branch from the list.

   * If other writers have merged changes to the original branch since your local branch was created, the message “Can’t automatically merge” appears in red. You can go ahead and submit the PR and resolve the differences later.
   * If your local branch is in sync with its base branch, a message in green text indicates that the branch can be merged.

   _Verify base branch_

2. The branch name appears as the default title of the pull request. You can update the title to be more descriptive, if needed.

3. Under the first heading, complete the following description to briefly explain the purpose of the pull request.

   ```
   This pull request (PR) ...
   ```
 
4. Under _Magento release version_, mark the correct version with an **x**.

5. Under _Product editions_, select the specific product edition where your changes apply. If your updates apply to all editions, you can skip this step.

6. Under _Affected documentation_ pages, list each page that is affected by the pull request.  Enter the title of each page with a link that goes to the currently published (HTML) topic.

   * If it’s a new topic that's not yet available in production, enter the future link to the page.
   * List any navigation (YML) files that were updated, although they can't be linked.

5. Delete any unused headings and comments from the template.

**Add labels**

It's important to apply correct labels to your pull request because they are used to automate many of our processes.

1. In the right sidebar under Labels, click the Settings icon.
 
2. Choose the **Community** label to identify yourself as a member of the Magento community.

   The bot will identify you as a member of `vendor.org` and will add the correct `Technology Partner:` label to your PR.

3. Choose the label for the version of Magento where the pull request applies. For example; 2.4.x

   If your updates are for a future release in development, choose the label that applies to the specific release.

4. Identify your update as one of the following:

   * Editorial
   * Major Update
   * Maintenance
   * New Topic
   * Small Changes

5. Under _Additional information_, enter anything else that you want to share with reviewers.

_Reviewers and Labels_

**Assign Reviewers**

1. Under Reviewers at the top of the right sidebar, choose two members of our Documentation team to review your work.  

   Approval from only one reviewer is required to merge your content. 

2. Proofread the pull request and make any changes necessary. 

3. When ready to submit your work for review, click Create Pull Request.

4. Take note of the Pull Request # that appears at the top of the page.  

To make it easy, copy the URL and paste it in your notes about your project. As a best practice, keep complete notes about each documentation assignment you work on, because you might need to refer to it later.
 
_Pull Request #882_

5. Reviewers will read your description on the Conversation tab of the pull request, and examine the files that have changed. To view the detail of each change, click the Files changed link.
 
_Files changed_

6. Verify that the list of changed files matches the list in your pull request description.  If necessary, go back and edit the description so it is accurate. The pull request in this example has two Markdown files and one image.

   If the list doesn't match the work that you have done, ask someone on the Docs team for help. It's easy to get mixed up while working on multiple local branches, and it's possible that you made some changes to the wrong branch. Always make sure that GitHub Desktop points to the correct local branch before you edit any files.

### Step 5: Complete review

The review process is a conversation between you and the reviewer team. A reviewer will add a comment and either approve the pull request or request changes. Depending on the circumstance, a reviewer might also make the needed changes and commit them if necessary.
 
1. To return to your pull request, click the **Conversation** tab. Scroll down the page to see all reviewer comments, and respond as needed.

   For each change, the original version of the code is shaded pink, and the changed version is shaded green.

2. Read all comments from reviewers and apply their suggested changes. If there’s a reason why a suggested change doesn’t apply, you can a leave a comment to explain the situation.

   When all suggested changes have been addressed or resolved, you can request an additional round of reviews, if needed, to verify your changes.

3. If a reviewer wants to proofread your edits, click the **Refresh** icon that appears after the reviewer’s name to request another round of reviews.

   A green checkmark appears after the reviewer’s name when your pull request is approved.

4. When your content passes review, scroll down to the bottom of the _Conversation_ tab to the _Changes approved_ section.
 
**Update branch and resolve conflicts**

During the review process, your branch might become out of date with the base branch. Your branch must be in sync with the base branch before it can be merged.  The following example resolves conflicts with Marketplace documentation files in the DevDocs repository, but the process is the same.
 
_Branch out of date_

1. If necessary, click **Update branch** before proceeding.

   If someone else has made changes to any file in your pull request, you will have to resolve the conflicts before proceeding. In this example, there are two conflicts in the file.

   _Branch has conflicts_

2. To resolve the conflict, click **Resolve conflict**.

   The file opens in the web editor with the conflicting lines highlighted yellow. Each version of the line is followed by a comment line that shows the source of the content.
 
   In this example, the first version of the line originates in the `tutorial` branch, and the second version originates in `master`. The two versions of the conflicted content are separated by a line of seven equal signs.
 
   _Conflict to resolve_

3. Choose which version of the highlighted lines are correct and delete the others.
  
4. Delete the comment and separator lines, so that only the correct version remains. Make sure there are no extra blank lines in the code. Then in the header, click **Next**.

   ```
   <<<<<<< tutorial

   =======

   >>>>>>> master
   ```
 
   _Comment and separator lines to delete_

5. Scroll down to the next conflict that is highlighted yellow and repeat the process. 

6. When all conflicts are corrected, scroll up to the top of the page and click **Mark as resolved**.

   _Mark as resolved_

7. To confirm the changes and merge the update into your branch, click **Commit merge**.

   _Commit merge_

### Step 6: Complete final checks

The green "Cannot merge" message means that there are some final checks to complete before your approved changes can be merged with the base branch. A green checkmark marks each completed test. The Markdown linting and the Adobe CLS Signed tests complete quickly. However, Jenkins takes a while longer. 
 
   * Lint Code Base
   * Markdown linting
   * Adobe CLA Signed
   * Jenkins
 
_Checks to complete_

To put your job in the Jenkins queue for the final check, do the following:

1. In the **Comment** box, enter the following text on a single line and DO NOT press Enter.

   ```
   running tests
   ```
 
2. Press **Comment**.

   _Running tests_

3. Wait until all checks have passed before continuing.
 
   _All checks passed_

### Step 7: Merge your branch

When all checks have passed, you can merge your branch with its base branch and publish your updates.

1. Click **Squash and merge**. 
 
   _Merge pull request_

2. When prompted, click **Confirm merge**.

3. After the pull request is successfully merged and closed, click **Delete branch** to remove it from the remote server.
 
   The branch can later be restored, if necessary.
 
   _Delete branch_

**Delete your local branch**

1. To complete the process, return to **GitHub Desktop**.

2. Confirm that GitHub Desktop is pointing to the branch that you want to delete.

3. On the **Branch** menu, click **Delete**.
 
4. When prompted to confirm, click **Delete**.

**Congratulations! You're ready to go!**
