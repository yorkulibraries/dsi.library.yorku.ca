# Digital Object Identifiers (DOI)

!!! info

    **Last updated:** December 18, 2026 for OJS 3.5.0-7
	
    !!! warning
    
        This version differs significantly from the instructions developed for OJS 3.3.

[Digital Object Identifiers](https://www.doi.org/) (DOIs) may be available for your journal. Please [contact YDJ](ydj-contact.md) to find out if your journal is eligible.

YDJ registers DOIs through York University Libraries’ [Crossref](https://www.Crossref.org/) membership. Our membership specifies that we are obligated to publish [reference lists](https://www.Crossref.org/services/reference-linking/) for submissions which receive DOIs. This section includes a chapter on [how to upload and publish reference lists](#uploading-and-publishing-reference-lists).

## DOI syntax

!!! info

    **Last updated:** December 18, 2026 for OJS 3.5.0-7

There are two parts to a DOI: a prefix and a suffix, separated by a slash. The prefix for all YDJ DOIs is `10.25071`. The format of the DOI depends on whether your journal started to receive DOIs in OJS 3.3 and prior, or in 3.4 and later.

**For journals who first received DOIs in OJS 3.4 and later**, the suffix is a unique, 8-character string randomly assigned by OJS. For example, `10.25071/pykpp957` is the DOI of a YDJ article in this format. It contains no metadata about the publication, and is the format prefered by Crossref.

**For journals who first received DOIs in OJS 3.3 and prior**, the suffix is the journal ISSN (with dash), and period, and the OJS submission ID of the article. For example, `10.25071/1920-7336.40655` is the DOI of a YDJ article. `1920-7336` is the ISSN of the journal and `40655` is the submission ID assigned by OJS.

By default, YDJ configures OJS to assign every submission a DOI once it moves to copyediting (ie, it is accepted). However, you may need to manually assign DOIs for submissions created through QuickSubmit.

### Turning a DOI into a URL

A DOI transforms into a URL by adding `http://doi.org/` at the start of the DOI. This string is technically not part of the DOI; however, DOIs must be transformed into URLs to be useful to most readers.

For example, the URL for the DOI `10.25071/1920-7336.40655` is [http://doi.org/10.25071/1920-7336.40655](http://doi.org/10.25071/1920-7336.40655).

## Uploading and publishing reference lists

!!! info

    **Last updated:** December 18, 2026 for OJS 3.5.0-7
	
!!! warning

    All journals receiving DOIs are obligated to publish reference lists in the metadata of articles with citations.

YDJ registers DOIs through York University Libraries’ [Crossref](https://www.Crossref.org/) membership. Our membership specifies that we are obligated to [publish reference lists](https://www.Crossref.org/services/reference-linking/) for submissions which receive DOIs. This chapter explains how to publish reference lists with your submissions in order to comply with this requirement.

If your journal provides DOIs but does not publish reference lists for new submissions, YDJ may need to cease provision of DOIs for your journal.

### Reference list setup

To publish reference lists, you must first make a policy decision and then make a corresponding change to the configuration of OJS.

The policy decision is a choice between three alternatives:

1.  Are editors solely responsible for uploading reference lists?
2.  Are authors _requested_ to upload reference lists with their initial submission? In this case, editors are responsible for uploading reference lists if the author does not.
3.  Are authors _required_ to upload reference lists with their initial submission?

If you chose the options 2 or 3, you may wish to update your Submission Checklist and Author Guidelines.

Once you have made your policy decision, you must implement this in OJS:

1.  Go to **Workflow Settings** > **Submission** > **Metadata**
2.  Under References, check the box for **Enable references metadata**
3.  Select the radio button corresponding to your policy choice
4.  Click **Save**.

If you chose policy options 2 or 3, the references metadata field will now appear in the regular submission and QuickSubmit interfaces. In all cases, a tab called **References** will appear in the Publication section of the submission's information page.

### Reference list format

The reference lists are style-agnostic. This means the reference lists can be uploaded in any citation style.

Each reference in the list should start on a new line.

OJS will look up references for registered DOIs and automatically add DOIs if they are missing from any of the references.

!!! info

    PKP appears to have addressed the long-standing bug which causes DOIs to appear in duplicate if they were included in the original data entry.

### Publishing the reference lists

The reference lists are published with the article metadata. The editors only need to get involved if the authors do not provide the reference lists themselves, or if the references change during the review process.

## Creating and registering DOIs

!!! info

    **Last updated:** December 18, 2026 for OJS 3.5.0-7

There are two steps to adding DOIs to your submissions:

1.  [Assigning DOIs](#assigning-dois): creating and assigning a unique DOI for the submission, which includes the DOI prefix for YUL and the unique string to identify the submission.
2.  [Registering DOIs](#registering-dois): registering DOI with Crossref (the registration agency with whom YUL is partnered) is required to make DOI links behave like DOIs and redirect to the OJS page for the submission.

In most cases, DOI assignment and registration take place automatically. However, in some cases you will need to assign and register DOIs manually.

### Assigning DOIs

By default, YDJ configures OJS to assign DOIs automatically when a submission reaches copyediting (ie, when it is accepted). If you use QuickSubmit to bypass the editorial process, the DOI may not be assigned until publication. However, you can still manually assign the DOI if this happens.

To manually assign DOIs:

1.  In the dashboard, click **DOIs** in the left-hand menu
2.  In the list of DOIs, click the Status filter **Needs DOI**
3.  Check the box next to the submission title
3.  Click **Bulk Actions**
4.  In the Bulk Actions drop-down, click **Assign DOIs**

You can use this process to assign DOIs to all submissions listed on the results page (up to 30). If you have to assign DOIs to more than 30 submissions, you must repeat the process for each page of 30.

Once articles are published, DOIs must be [registered](#registering-dois).

### Registering DOIs

By default, YDJ configures OJS to register DOIs automatically upon publication. However, you may need to manually register or sync DOIs.

DOI registration takes time. YDJ advises to wait up to an hour for DOIs to register when a new issue is published, although it will likely take less time. When DOIs are submitted for registration, they will appear on the **DOIs** page with the "Submitted" status. Once registration is complete, the status will change to either "Registered" or "Has Error."

!!! tip

    Sometimes the DOIs don’t register automatically for unknown reasons. If this happens, you can register the DOIs manually (see below). Also, [contact YDJ](ydj-contact) so we can check your configuration and update if required.

To register DOIs manually,

1.  Go to the **DOIs** page
2.  Click **Deposit All**


### Resolving DOI registration errors

If you encounter DOI registrations errors, [contact YDJ](ydj-contact) for help with resolving them.

## Syncing DOIs

!!! info

    **Last updated**: December 18, 2026 for OJS 3.5.0-7

If you edit an article's metadata after publication or create a new version, you must sync the DOI registration. This helps ensure that the updated metadata will propagate to indexers and discovery tools.

To sync DOIs:

1.  Go to the **DOIs** page. All reassigned submissions should be listed if you click the **Needs Sync** filter
2.  Click **Deposit All**

## DOIs and QuickSubmit

!!! info

    **Last updated:** December 18, 2026 for OJS 3.5.0-7

As of OJS 3.5, automatic DOI assignment and registration occur more seamlessly than they had in 3.3 and prior.

If you need to retrieve your DOIs prior to publication and they are not automatically created when you upload the submission, see the instructions for [manually assigning DOIs](#assigning-dois), above.