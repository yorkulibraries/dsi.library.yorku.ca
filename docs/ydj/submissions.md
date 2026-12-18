# Articles & Submissions

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

**Article** refers generically to any item that is published or slated for publication in an issue. It may be a peer-reviewed article, a review, an editorial, or other.

**Submission** refers to adding new content OJS via the submission workflow or QuickSubmit, and information associated with the editorial process. Articles are tracked by their submission IDs in the editorial queues in the OJS dashboard. Submission IDs are also unique identifiers in the URL for the metadata/landing pages of published articles (e.g., https://tnm.journals.yorku.ca/index.php/default/en/article/view/1409; 1409 is the submission ID). If you request help with a specific article in YDJ, you should use the submission ID to identify it.

Earlier versions of content in this guide often used "submission" interchangeably with "article."

"Publication" refers to information pertaining to the publication of an article, including the issue assignment, the version, and the galley file. There is a publication ID that appears in the URL of published article galleys (e.g., https://tnm.journals.yorku.ca/index.php/default/en/article/view/1409/1361; 1361 is the publication ID). The publication ID is generally less useful than the submission ID for editorial purposes. Title and contributor metadata are used in both the submission workflows and by publications.

Every publication has a submission, but not every submission has a publication. A submission may have multiple publications if it has multiple published versions.

**Submission file** refers to the initial manuscript uploaded to OJS via the submission workflow. Subsequent iterations of the submission file during the editorial process are called "files for revision," "revisions," "draft files," or "production ready files," depending on the workflow stage.

**Galley** refers to the final version of the article text - fully reviewed and revised, copyedited, and laid out - that is attached to a publication after the completion of the editorial workflow; the galley is the version of article that readers read. Galleys are often uploaded as PDFs. When using the QuickSubmit plugin, the editor skips the submission workflow and goes straight to uploading the galley.


## Using the QuickSubmit Plugin

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

QuickSubmit is a tool for uploading submissions that bypasses all stages of the workflow. Use it to upload content that does not require review (such as editorials) or if you conduct your review and editorial workflow outside of OJS. See [Bypassing the editorial workflow in OJS](alternative-publication-models#bypassing-the-editorial-workflow-in-ojs) to learn more about issue publication that does not rely on using OJS' editorial workflow.

**Important note:** do _not_ use this process to upload a single galley file of your full issue. Instead, see the instructions for [Adding a full-issue PDF galley](issues#adding-a-full-issue-pdf-galley).

Contents:

*   [Uploading submissions with the QuickSubmit plugin](#uploading-submissions-with-the-quicksubmit-plugin)
*   [Published or Unpublished: which option to use?](#published-or-unpublished-which-option-to-use)
*   [Finding and editing submissions after completing QuickSubmit](#finding-and-editing-submissions-after-completing-quicksubmit)

### Uploading submissions with the QuickSubmit plugin

To find QuickSubmit click **Tools** in the left-hand sidebar of the dashboard. This brings you to the Import/Export tab of the Tools page. You should see **QuickSubmit Plugin** in the list of tools – if you do not, contact [contact YDJ](ydj-contact.md) to have the plugin upgraded.

Use the form once for each submission.

1.  Choose **Submission Language**, if applicable
2.  Choose appropriate **Section**
3.  Full title goes in **Title**
4.  Add the **Abstract**, if applicable
5.  For each contributor, Click **Add Contributor**
    1.  In the Add Contributor window, enter the author’s **Name**
    2.  Under **Contact**, enter the author's email address
    3.  Select the **Country** (this is a mandatory field but does not appear anywhere on the website)
    4.  Select the **Contributor’s Role** (usually "Author")
    5.  Then, click **Save**
    6.  Repeat the Add Contributor process for all authors
6.  Click **Add galley** to upload the completed article file
    1.  In the Create New Galley window, enter the file format under **Galley Label** (usually "PDF") and ensure the **Language** is properly set. Click **Save**
    2.  Select the **Article Component**. This will almost always be **Article Text**. Then either drag the file from your desktop to the window or click **Upload File** to search for it
    3.  Once the file name appears in the window with a green check, click **Continue**
    4.  In the next tab, click **Continue**
    5.  In the next tab, click **Continue**
    6.  If you have galleys in other languages or other formats, repeat steps a-e with appropriate label
7.  Select either **Unpublished** or **Published**.
    1. NB: the terms Publish/Unpublished are misleading - see [Published or Unpublished: which option to use for your publication model](published-or-unpublished-which-option-to-use) for more information
8.  In the **Schedule for publication** drop-down, select the appropriate issue
    1.  If you assign the submission to an issue that was already published, submission will be published when you click Save. If you assign the submission to a future issue, it will only be published when you publish the issue
9.  Enter the Date of Publication under **Published**
10.  Click **Save**. You will be brought to a confirmation screen.

### Published or Unpublished: which option to use?

All publication in OJS happens at the _issue_ level, so using QuickSubmit alone does not necessarily publish the submission. There are three ways to publish the submission, depending on your publication model:

To schedule the article for publication in a future issue:
1. In Step 7, select **Published**
2. In Step 8, assign the submission to a Future Issue that has not yet been published
3. When you complete the process, the submission will appear online when you [publish the issue](issue#publishing-an-issue).

To publish the article immediately to a Current or back issue:
1. In Step 7, select **Published**
2. In Step 8, assign the submission to a Back Issue or the Current Issue that has already been published
3. When you complete the process, the submission will immediately appear online as part of that issue.

To leave the article unassigned until a later date:
1. In Step 7, leave the selection as **Unpublished**
2. You can then [find the submission at a later date](#finding-and-editing-submissions-after-completing-quicksubmit) and edit the details later to assign it to an issue.

### Finding and editing submissions after completing QuickSubmit

If you need to edit a submission after creating and saving it in QuickSubmit, you can find it in one of your submissions queues:

*   If you _did not_ assign an issue in step 7, the submission will appear in **All in production stage**. If you are retrieved the submission with the same account that uploaded it, it will also appear in **Assigned to me**
*   If you _did_ assign an issue in step 7 and
    * the issue has not yet been published, the submission will appear in **Scheduled for publication**
    * the issue has been published, the submission will appear in **Published**

Once you find the submission in the proper queue, you can edit it. To edit the submissions:

1.  Click **View** to the right of the submission entry in the queue
2.  Select the appropriate tabs under "Publication" to edit the submission metadata, [upload or change the galley file](#adding-and-replacing-galleys), [change the section](#changing-the-section-of-an-article), or assign it to an issue
3.  Click **Save** at the bottom of the screen after making any changes.

## Adding and replacing galleys

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

The galley is the final form of the article – editing, copy edited, and laid out – that is posted to the OJS site for reading. Galleys are usually uploaded as PDFs.

### Adding a galley

Galleys are not brought forward from the submission’s Workflow tab. They must be manually added to the Galleys facet of the Publication tab.

To upload a galley for an submission:

1.  Open the submission and then click on the **Galleys** tab
2.  Click **Add Galley**. This opens the Create New Galley window
3.  Add the **Galley label**. This is typically the file format
4.  Select the **Language**
5.  Click **Save**
6.  Select the **Article Component**. This is usually "Article Text"
7.  Drag and drop the galley file from your desktop to upload area OR click **Upload File** and select the galley file from your file directory
8.  Click **Continue**
9.  Rename the file if you wish, the click **Continue**
10.  Click **Complete**

### Replacing a galley

If the submission has already been published, you will need to [create a new version](#editing-an-article-after-publication) in order to replace the galley. Replacing the galley constitutes a major change and requires a new version.

1.  Open the submission and then click on the **Galleys** tab
2.  Click the blue arrow next to the galley label and click **Change File**
3.  In the first drop-down, select the file you wish to replace
4.  Drag and drop the galley file from your desktop to upload area OR click **Upload File** and select the galley file from your file directory
5.  Click **Continue**
6.  Rename the file if you wish, the click **Continue**
7.  Click **Complete**

## Changing the section of an article

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

To change the section to which an article is assigned:

1.  Open the submission and then click on the **Issues** tab
2.  Use the drop-down menu under **Section** to change the Section.

## Editing an article after publication

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

!!! warning

    Once an article is published for the first time, it starts to get indexed and joins the scholarly record in earnest. After publication, you must *create a new version* when making significant changes. This includes changes to the title, contributor names, issue assignment, or galley. If you do not do this, there will be disparities between the journal's content and its indexing the bibliographic databases. Citation data may also become fragmented.

Under "Editor Dashboard, open your **Published** queue to find a list of published submissions. You can search for articles by name or by submission ID. Alternatively, you can find a link to submissions in the tables of contents of published issues via **Issues > Back Issues**.

To edit the submission:

1.  Click **View** to the right of the submission entry in the queue
2.  Open the **Publication** tab
3.  Click **Create New Version**
    1.  If the edit is a minor change to metadata (e.g., author bios, page numbers), you do not need to create a new version
4.  Make edits in the Production tabs, as required. Click **Save** at the bottom of each screen as you edit
5.  When finished, click **Publish**. The result will be published as a new version of the same article
    1. If you did not create a new version, you do not need to publish the new version; the live article will be updated as you save your changes.

You should also sync the DOI metadata with Crossref. This is important because numerous bibliographic and citation databases draw directly from Crossref metadata.

1. Open **DOIs** in the dashboard
    1. You can use the **Needs sync** error to see which articles need syncing, but this is not necessary
2. Click **Deposit All** above the list of articles
3. In the pop-up, click **Deposit all DOIs** to update the metadata associated with the DOI.

### Fixing the error: "the submission must be in the Copyediting or Production stages…"

When you attempt to republish or publish new versions of very old submissions, you may encounter an error message that says, "The submission must be in the Copyediting or Production stages before it can be published" (Figure 1, below). This may happen when submissions have been created and published in much older versions of OJS and lack an editorial decision. Such submissions often lack an editor, too.

To resolve this error:

1. Assign an editor, if required
    1.  View a submission's workflow information and click the **Submission** tab
    2.  If no editor is listed under "Participants," click **Assign**
    3.  In the Assign Participant window that pops up, set the drop-down menu under **Locate Role** to the appropriate editorial role for your account
    4.  In the list of names, select your user account
    5.  Ensure the predefined message template and Message fields are blank
    6.  Click **OK**.
2.  Update the decision:
    1.  In the Submission sub-tab, click **Change decision**
    2.  Click **Accept and Skip Review**
    3.  In the Accept and Skip Review window that pops up, select **"Do not send an email notification"**
    4.  Click **Next: Select Files for Copyediting**
    5.  Click **Record Editorial Decision**. 

==![Screenshot of error message: the submission must be in the Copyediting or Production stages before it can be published.](/images/screenshot-edit-error-1.png)==

_Figure 1: a screenshot of the error message that prevents some submissions from being re-published or having new versions published. This screenshot comes from an earlier version of OJS._


## Cleaning up unwanted submissions in the editorial queues

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6
	
You may end up with several kinds of unwanted submissions:  

* incomplete submissions abandoned by the authors,  
* duplicate submissions created in error,  
* submissions created for purposes of testing, training, or troubleshooting

The method of cleaning these up depends on whether the submissions are [complete](#declining-completed-submissions) (have gone through the entire Submission Wizard and are awaiting editorial review) or are [incomplete](#deleting-incomplete-submissions).

### Declining completed submissions

If a submission is complete, you must decline it. You must do this individually.

This is the case for submissions at any stage of the Workflow, inlcuding those that have completed Production (this will be the case for submissions made through QuickSubmit). The process will vary slightly, depending which Workflow stage it has reach and if it has been scheduled for publication.

In summary, you must revert any editorial decisions until you reach either the Submission or Review stage of the workflow, and then decline the submission as an editorial decision.

To decline a completed submission:

1.  Find the submission in your editorial queue and click **View**  
2.  If the submission information opened to *Publication: Title & Abstract* (or any other tab whose title starts with *Publication*), click the **Production** tab in the left-hand menu  

    a.  if it did not, skip to step 3  
   
3.  If you are now at *Workflow: Production*, click **Back to Copyediting**  

    a.  if you are not, or if the *Back to Copyediting* button does not appear, skip to step 5  
   
4.  On the resulting page, click **Record Decision** and then click past the confirmation  
5.  If you are now at *Workflow: Copyediting*, click **Cancel Copyediting**  

    a.  if you are not, or if the *Cancel Copyediting* button does not appear, skip to step 7  
   
6.  On the resulting page, click **Record Decision** and then click past the confirmation  
7.  If you are at *Workflow: Submission* or *Workflow: Review*, click **Decline Submission**  
8.  On the resulting page, click **Record Decision**  
9.  If prompted, you may opt to send the email notification to the author or skip it.  

Upon completing this process, the submission will move to the *Declined* queue.

### Deleting incomplete submissions

If a submission is incomplete, you may delete it outright. This is process can be done in bulk to multiple submissions simultaneously.

To delete incomplete submissions:  

1.  Go to the *All in Submission Stage* queue  
2.  Click the icon with three dots next to the *Filters* button  
3.  The **Delete Incomplete Submissions** button will appear. Click it  
4.  Follow any resulting prompts as appropriate.  

Deleted incomplete submissions will be purged from the system.

## Adding data sets to articles

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

You can either link an article to a data set in an external repository (such as [Borealis](https://borealisdata.ca/dataverse/york)) or upload it to OJS as a supplementary galley.

To link to an external data set:

1.  Go to submission’s **Production** tab and click **Galleys**
2.  Click **Add Galley**
3.  In the Create New Galley window, enter the file format under **Galley Label**. You may wish to add a descriptive title in parentheses, e.g., "CSV (data set)"
4.  Check the box **This galley will be available at a separate website**
5.  Add the URL for the data set
6.  Click **Save**.

To upload a data set as a supplementary galley:

1.  Go to submission’s **Production** tab and click **Galleys**
2.  Click **Add Galley**
3.  In the Create New Galley window, enter the file format under **Galley Label**. You may wish to add a descriptive title in parentheses, e.g., "CSV (data set)"
4.  Click **Save**
5.  Select the "Data Set" in the **Article Component**
6.  Upload the data set by dragging and dropping the file or clicking **Upload File**
7.  Click **Continue**
8.  Edit the **Name the** file field, if necessary
9.  Click **Continue**
10.  Click **Complete**.

Once published, a link to the data set will appear on the submission’s metadata page (see Figure 1).

![An article&#039;s metadata page showing the link to the data set file](/images/data-set-galley-1.jpg)

Figure 1: Once published, a link to the uploaded data set will appear below the link to the Article Text galley.

## Adding DOIs to galleys before publication

!!! info

    **Last updated:** December 14, 2026 for OJS 3.5.0-6

As of OJS 3.4, DOIs can be managed through the **DOIs** page, accessible via the left-hand menu of the dashboard. The list on that page shows every submission which is eligible for a DOI or has had one assigned. Most YDJ journals that recieve DOIs have been configured to automatically assign a DOI to a submission once it has been accepted - see [DOIs](/ydj/dois) for more information about DOI configuration and assignment.

## Retrieving peer review requests

!!! info

    **Last updated:** August 26, 2026 for OJS 3.5

If a peer reviewer is unable to locate the initial peer review request email or the link to the peer review, there are two ways to get access to the required information:

1. If the reviewer has already created an account, they can log into OJS and access the request through the dashboard.
2. If the reviewer has not created an account yet, you can retrieve the review request email, copy the details, and manually share it with them.

### Directing a reviewer to access the OJS dashboard

For a reviewer to access their OJS account and peer review requests:

1. Log into the journal's OJS site

    1.  If the user cannot access their account, see [Helping users who cannot access their accounts](ojs-site#helping-users-who-cannot-access-their-accounts)

2. Once logged in, the first thing they see should be the list of active reviews requiring action; alternatively, they may consult the queues listed under "My Assignments as a Review" in the left-hand menu of the dashboard.

### Retrieving the review request email

To retrieve the contents of the original review request email:

1. Go to the submission information page for the submission in question
2. Click **Activity Log** at the top right of the window
3. Look for the log entry for the original review request. In the _Event_ column, the entry should say something like "An email has been sent: \[JOURNAL ABBREVIATION\] Article Review Request"
4. Click the blue arrow next to the date
5. Click **View Email**
6. Copy the relevant information and email it to the reviewer

## Making sense of reviewer recommendations

!!! info

    **Last updated**: December 18, 2026 for OJS 3.5.0-7

This section was created to address uncertainty editors have expressed on interpreting OJS’ reviewer recommendations, and to suggest a rubric for mapping these to editorial decisions. You may find it useful to add or adapt this mapping for the journal’s Review Guidelines (**Settings** > **Workflow** > **Reviewer Guidance**) to ensure that reviewers and editors are on the same page about what the recommendations and decisions mean. 

It adapts material covered in [Learning OJS for Reviewers: Conduct a Review](https://docs.pkp.sfu.ca/learning-ojs/reviewer/en/#conduct-review) and [Learning OJS for Editors: Make an Editorial Decision](https://docs.pkp.sfu.ca/learning-ojs/editorial-workflow/en/review#make-decision). 

| OJS reviewer recommendation | Meaning | Implied editorial decision |
| --- | --- | --- |
| Accept submission | This submission requires no further action from the author | Accept Submission |
| Revisions required | This submission requires revisions from the author. The editor can decide whether those revisions are sufficient for acceptance without further peer review. | Request Revisions |
| Resubmit for review | This submission requires revisions from the author. The editor should send these revisions for another round of peer review. | Request Revisions + Create New Review Round |
| Resubmit elsewhere | The submission is not in scope for the journal. It should be declined for reasons of scope alone, with no reference to the quality of the article. | Decline Submission |
| Decline submission | The submission has shortcomings too great or structural in nature to be resolved through revisions. It should be declined. | Decline Submission |
| See comments | The recommendation does not fit under any of the above categories. | (per comments) |