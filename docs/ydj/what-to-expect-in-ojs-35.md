# What to expect in OJS 3.5

!!! info

	**Last updated**: December 15, 2026 for OJS 3.5.0-7

This document is designed to help you navigate changes to your journal's OJS site that come with the upgrade to OJS 3.5. Most YDJ journals are upgrading from OJS 3.3 so this document also covers some changes that came with OJS 3.4.

These include new features and significant changes to existing features, as well as minor tweaks you should be aware of.

!!! info ""
	
	YDJ initially implemented a custom fix that disabled the new Editorial Masthead in OJS 3.5 and recreated the Editorial Teams page from previous versions. As of 3.5.0-6, the Editorial Masthead is now optional and turned off by default. When YDJ applied that upgrade to our journals, we removed our custom fix. See [Optional Editorial Masthead](#optional-editorial-masthead) for more info.

You can view the official documentation from PKP at:

- [What's New in OJS 3.5?](https://docs.pkp.sfu.ca/learning-ojs/about-ojs/en/#whats-new)
    - [Skipped OJS 3.4?](https://docs.pkp.sfu.ca/learning-ojs/about-ojs/en/#skipped-34)
- [Learning OJS 3.5 for Journal Managers](https://docs.pkp.sfu.ca/learning-ojs/journal-managers/en/)
- [Learning OJS 3.5: The Editorial Workflow](https://docs.pkp.sfu.ca/learning-ojs/editorial-workflow/en/)

PKP has also updated the free, self-guided courses in PKP School for OJS 3.5. These courses should be the first stop for training new editors.

- [Setting up a Journal in OJS 3.5](https://pkpschool.sfu.ca/courses/setting-up-a-journal-in-ojs-3-5/)
    - Note: Module 4, Unit 2 (Editorial Masthead) will not be applicable to the YDJ implementation
- [Editorial Workflow in OJS 3.5](https://pkpschool.sfu.ca/courses/editorial-workflow-in-ojs-3-5/)

This document supplements PKP's documentation with some observations from upgrade testing at YDJ.

## New and changed features

### Redesigned editorial dashboard

This _looks_ like a big change but only changes navigation and not the functionality.

#### Editorial Dashboard

The structure of the left-hand sidebar of the OJS dashboard has changed. As Journal Managers and Journals Editors, you'll see that _Submissions_ has been replaced with _Editor Dashboard._ If you also have reviews or submissions under your account, you may also see entries for _My Assignments as Reviewer_ and _My Submissions as Author_.

You'll see something like this when you first open OJS 3.5:

![The revised dashboard in OJS 3.5, showing the new navigation structure](/images/what-to-expect-editor-dashboard.png "The revised dashboard in OJS 3.5, showing the new navigation structure")

Under _Editor Dashboard_, you will see several filters for different stages in the editorial workflow and submissions' statuses within them. These replace the 4 queues you would have seen in earlier versions of OJS and should make it easier to get an overview of where things stand with all your journals' submissions.

#### Settings

Because _Editor Dashboard_ starts expanded, you may not immediately notice the _Settings_ section in the left side bar. Expand that section to find the familiar _Journal, _Website_, _Workflow_, _Distribution_, and _Users & Roles_ pages.


![You can access the Journal, Website, Workflow, Distribution, and Users & Roles pages by expanding the Settings section of the navigation menu in the dashboard.](/images/what-to-expect-settings.png "You can access the Journal, Website, Workflow, Distribution, and Users & Roles pages by expanding the Settings section of the navigation menu in the dashboard.")

#### Submission information pages

The layout of the submission information page (what you see when you click View on a submission) has also changed. Instead of two levels of tabs across the top of the main work area, the Workflow and Publication pages now appear as sections in the left sidebar, and all the familiar tabs from those pages appear underneath them.

![The new submission information move the Workflow and Publication tabs - and their sub-tabs - to a navigation menu on the left.](/images/what-to-expect-submission-info.png "The new submission information move the Workflow and Publication tabs - and their sub-tabs - to a navigation menu on the left.")

### Redesigned submission wizard (new in 3.4)

The submission workflow looks different from the Author's perspective. [Learn more](https://docs.pkp.sfu.ca/learning-ojs/author/en/) about what this looks like.

#### Changes to Submission settings

The new submission wizard provides authors with new prompts. You can edit these in Workflow settings > Submission > Author Guidance. The Author Checklist has also been folded into Author Guidance.

I encourage you to create a test submission in your journal to get a better understanding of the new submission workflow, and to see where the new prompts come into play.

### Inviting Users

Instead of creating accounts for Users, you will invite them to create their own accounts. It sounds like a minor difference but there are some differences in behaviour.

#### Editing User details

Most of the User's personal information can now only be directly edited by the account holder.

#### Invitations expire

New Users have 3 days to accept an invitation, after which point the invitation expires and a new one must be issued. YDJ will monitor this and may change the default setting if enough journals have problems with it (unfortunately, editors cannot change this directly).

#### Invitation required to add Role

You cannot add a Role directly to an account (e.g., to add the Journal Editor role to their account) and must instead invite them to the new Role.

This may complicate things if you want to change the Role of a User who only has one (e.g., you wish to remove the Journal Editor Role from an account with no other Role): you must invite the User to a new Role.

If the User does not accept the invitation, you can either Disable the account or Remove it. In cases where you do not want to do this, you can [contact YDJ](ydj-contact.md) for assistance.

### Highlights

A new feature and design element often seen on commercial journal platforms, allowing you to highlight specific pages and information with graphics in a carousel on the journal's front page.

### Additional review reminders

In Workflow settings > Review, you can now configure OJS to send review reminders _before_ the deadline expires.

### Additional email settings

In Workflow settings > Email, you now have the option to include all co-authors (not just the corresponding author) on confirmations of submission and editorial decisions. You can also specify additional members of the journal team and email addresses that aren't affiliated with OJS Users to be notified every time there's a new submission.

### Changes to DOI management and DOI format (new in 3.4)

DOIs no longer take the format on ISSN + article ID and instead take a random, 8-digit identifier.

There's a new DOI management page where you determine your articles' DOIs in advance of publishing them. This page is accessible directly in the main, left-hand navigation menu of the dashboard.

### Toggle Categories as submission metadata

Categories (Journal settings > Categories) previously existed in OJS but were not very useful and most journals did not use them. Previously, if your journal used categories they would automatically appear to all authors in the submission workflow. In 3.5, you can decide whether to show authors this field with a toggle at Workflow settings > Submission > Metadata.

### Static pages

It appears that, during the upgrade process, Static Pages are converted to Navigation Menu Items.

### Edit published metadata directly

In recent versions of OJS, you could only edit publication metadata by unpublishing the content or creating a new version. In OJS 3.5, this is no longer required and you can now edit publication metadata directly by editing the desired fields and clicking Save at the bottom of the window.

!!! note

	Direct edits should only be used for minor, exceptional metadata edits. Republishing an article or creating a new version triggers the dissemination of metadata through OAI-PMH. This means that indexers and harvesters will be alerted to the changes and should update their indexing. If you edit metadata directly without republishing or creating a new version, the updated metadata will not be disseminated. See [Editing an article after publication](submissions#editing-an-article-after-publication) for more information.

## Optional Editorial Masthead

OJS 3.5 introduces an automatically-generated Editorial Masthead page as an alternative to the previous Editorial Teams page. Whereas Editorial Teams took its content from a free-text field in the journal settings (Settings > Journal > Masthead), Editorial Masthead is automatically populated by a list of OJS users with specified roles in the journal. Read more about the Editorial Masthead in [Learning OJS 3.5 for Journal Managers](https://docs.pkp.sfu.ca/learning-ojs/journal-managers/en/get-started#masthead).

YDJ turns the Editorial Masthead off by default. You can toggle it via Settings > Website > Appearance > Editorial Masthead. When active, all users with Editor roles in the journal are listed. You can also select an option to list all peer reviewers from the previous year. You can prevent roles from appearing in the Masthead by editing each role's settings in Users & Roles > Roles (the Masthead must be turned on for "Consider role in masthead list" to show up in the Role Options); you can also override appearance in the Mastehead at the level of individual users.

YDJ advises caution to journals considering using the Editorial Masthead, especially for peer reviewers who have not consented to be publicly listed. For the Editorial Masthead, journals who use this function must be assiduous and timely in updating roles for editorial users. Editors and other journal staff cannot be listed here unless they have OJS user accounts.