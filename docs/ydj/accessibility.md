# Accessibility

!!! info

    **Last updated:** December 20, 2026 for OJS 3.5.0-7

As of January 1, 2021, all YDJ sites and article galleys published after January 1, 2012 must comply with the [_Accessibility for Ontarians with Disabilities Act_ (AODA)](https://www.ontario.ca/laws/statute/05a11).

AODA requirements for websites are based on the [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/) version 2.0, level AA. You can find a quick reference guide called [How to Meet WCAG](https://www.w3.org/WAI/WCAG21/quickref/) online but you may find that this is overly technical and complex for your purposes: WCAG covers content types and technologies not used with OJS, and many WCAG requirements are covered by the OJS platform itself.

The best starting point for making accessible, AODA compliant content in OJS is PKP’s [Creating Accessible Content: A Guide for Journal Editors and Authors](https://docs.pkp.sfu.ca/accessible-content/en/) guide. Although the guide does not cite AODA, it is based on the WCAG standards used by AODA. The guide is most applicable to article galleys, but the same principles apply to content on the OJS site itself.

You should also refer to the [Inclusive and Accessible Theming](https://docs.pkp.sfu.ca/designing-your-journal/en/inclusive-and-accessible-theming) guide to understand how to keep make and keep your OJS pages accessible.

York University faculty and staff members can also follow the self-paced [Designing Accessible Word Documents](https://yulearn.yorku.ca/local/yulearn/learning_opportunity.php?id=1586) course through YU Learn.

!!! info

    Under AODA, journals should be prepared to provide articles in more accessible formats upon reader request. Please [contact YDJ](ydj-contact) if you require guidance in responding to such requests.


## Creating accessible articles in Word

!!! info

    **Last updated:** December 20, 2026

One of the most important things you can do to make your article galleys accessible is to tag the title and headings in your article galley. This structures your document so that it can be parsed and browsed by readers using assistive technologies such as screen readers.

In Word, you add these title and heading tags by using styles. The easiest way to access styles is through the Styles pane in the Home toolbar (Figure 1).

![The Styles pane in Microsoft Word](/images/Word-Styles-pane-marked-1.jpg)

Figure 1: the Styles pane in Microsoft Word.

Styles have two functions:

1.  they dictate the design and layout of the text, and
2.  they apply semantic tags that structure the document.

The second function is the most important one for accessibility purposes.

If you have already chosen the font and paragraph layout for your headings you haven’t applied the styles, you can match the style to your design by following the steps described in [Updating styles to match formatted text](#updating-styles-to-match-formatted-text), below.

### Applying styles to text

To apply styles to your text, select the relevant text and then click the appropriate style in the Styles pane. Alternatively, you can click on a style and then start typing: the text you type will use that style.

In more recent versions of Word, a button to access styles may appear automatically alongside other formatting options above highlighted text.

See also: [Apply styles](https://support.microsoft.com/en-us/office/apply-styles-f8b96097-4d25-4fac-8200-6139c8093109) from the Microsoft Word Help & Training site.

### Heading structure

Your title and heading styles must be applied in a hierarchical and logical way. The title of the article must use the Title style; first-level headings must use the Heading 1 style; second-level headings must use the Heading 2 style, etc. You must not skip heading levels for the sake of design.

### Updating styles to match formatted text

If you have already formatted your text before applying the styles, you can update the appearance of the title and heading styles to match your formatting.

To update styles based on your document formatting:

1.  Select the text of your title or a heading (number 1 in Figure 2)
2.  Right-click the appropriate style in the Styles pane (number 2 in Figure 2)
3.  Click "Update \[style\] to Match Selection" (number 3 in Figure 2)

![The styles pane in Word, showing the option to update a style to match text formatting](/images/word-styles-modify-1.png)

Figure 2: when you right-click a style in the Style pane, you have the option to update the style to match selected text.

Once you have updated your styles, you can then select all of the title and heading text in your document and apply the styles where required (see [Applying styles to text](#applying-styles-to-text), above).

See also: [Customize or create new styles](https://support.microsoft.com/en-us/office/customize-or-create-new-styles-d38d6e47-f6fc-48eb-a607-1eb120dec563) from the Microsoft Office Support site.

### Creating article templates in Word

!!! info

    **Last updated:** December 20, 2026

Although doing article design and layout in Microsoft Word may not seem like a professional approach, there are significant advantages to using it:

*   **Design features:** Word features Themes that configure design elements such as font family, colours, and styles so that the articles won’t look like default Word output. You can also customize and create new Themes for your journal. Learn more about [Styles and Themes](https://support.microsoft.com/en-us/office/design-and-edit-in-word-bc819ecd-9887-4a15-8eda-d90cbc58f8fb) and about [customizing Themes](https://support.microsoft.com/en-us/office/change-a-theme-and-make-it-the-default-in-word-or-excel-c846f997-968e-4daa-b2d4-42bd2afef904) in Word.
*   **Templates:** You can create article templates in Word that you can apply to your submissions and that you can share with your fellow editors. Templates include Theme and Style information, and allow you to lay out standard elements such as journal information, article metadata, and copyright/licensing info. Learn more about [working with templates](https://support.microsoft.com/en-us/office/create-a-template-86a1d089-5ae2-4d53-9042-1191bce57deb) in Word.
*   **Accessibility:** Word includes many features to help you make documents accessible. Tools include [title, sub-title, and heading styles](https://support.microsoft.com/en-us/office/make-your-word-documents-accessible-to-people-with-disabilities-d9bf3683-87ac-47ea-b91a-78dcacb3c66d#bkmk_builtinheadings_win), easily editable [alt-text for images figures](https://support.microsoft.com/en-us/office/make-your-word-documents-accessible-to-people-with-disabilities-d9bf3683-87ac-47ea-b91a-78dcacb3c66d#bkmk_altvisuals_win), and an [Accessibility Checker](https://support.microsoft.com/en-us/office/improve-accessibility-with-the-accessibility-checker-a16f6de0-2f39-4a2b-8bd8-5ad801426c7f#PickTab=Windows&picktab=windows). You can preserve many of these accessibility features in your galley PDF by using the option to save a file as a PDF (_not_ printing as PDF). Learn more about [creating accessible documents in Word](https://support.microsoft.com/en-us/office/make-your-word-documents-accessible-to-people-with-disabilities-d9bf3683-87ac-47ea-b91a-78dcacb3c66d) more generally, and see also PKP’s guide on [creating accessible journal content](https://docs.pkp.sfu.ca/accessible-content/en/).
*   **Sustainability:** Word is widely used and most editors already have some experience with it. The learning curve for features such as Styles, Designs, and Templates will be move quicker than for more specialized software. Because it is so widely used, you can easily search the web for help and ideas. In addition, many universities provide students and faculty with free or discounted access to the Word. Other software such as InDesign is difficult to learn, requires significant work to make its outputs accessible, and may be prohibitively expensive.