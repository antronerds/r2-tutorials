<a id="DataScopes"> </a>

Data scopes: explore a publication or focus on one topic
========================================================

*Explore the data behind a publication in your browser, or limit R2 to the datasets that matter to you, no coding needed*

Scope
-----

A data scope is a ready-made entry point to a part of R2. There are two types:

- **Scopes with a landing page** bring together the data and analyses of a publication or subject. You can repeat analyses from the study, and then change the settings or sample selection to answer your own questions.
- **Scopes that limit the datasets** show only the datasets that belong to one subject, such as a tumor type.

In this tutorial you will:

- open a data scope and explore its landing page (Steps 1 and 2);
- go directly to a scope with a link (Step 3);
- limit R2 to neuroblastoma datasets, and return to all datasets (Steps 4 and 5);
- learn how to get a data scope for your own publication.

The scopes you see depend on your account. Some scopes are only available to specific users or groups.


Step 1: Open a data scope
-------------------------

The first example is the scope *medulloblastoma 500*. It belongs to a study of the genomes of 491 medulloblastomas, a type of childhood brain tumor ([Northcott et al., Nature 2017](https://pubmed.ncbi.nlm.nih.gov/28726821/)).

1. Go to [r2platform.com](https://r2platform.com) and click *Change Data Scopes* in the left-hand menu. An overview appears with a tile for each data scope that you can use.

    ![](_static/images/Datascope/Datascope_Overview.png "Figure 1: Overview of the available data scopes")

    [**Figure 1: Overview of the available data scopes**](_static/images/Datascope/Datascope_Overview.png)

2. Click on *medulloblastoma 500*.

You can also choose a scope directly from the menu, where the scopes are grouped by type. This scope is listed under *paper*.


Step 2: Explore the landing page
--------------------------------

1. Click the button *Goto Medulloblastoma 500 Home* in field 0 of the main page. You can also click *About Medulloblastoma 500* near the end of the left-hand menu.

    ![](_static/images/Datascope/DataScope_mb500_1.png "Figure 2: The landing page of the Medulloblastoma 500 scope")

    [**Figure 2: The landing page of the Medulloblastoma 500 scope**](_static/images/Datascope/DataScope_mb500_1.png)

2. Click on the *cohort overview* tile to see which patients and tumors are in the study, and how they are annotated.
3. Go back to the landing page and try another tile.

Each tile opens an analysis or visualization with the settings already filled in. For example:

- **Cohort overview**: which samples are in the study, and what is known about them?
- **Somatic variants**: which mutations were found in the tumors?
- **Circos archive**: which genomic events occurred in one individual patient?
- **tSNE manuscript**: how do the samples group together in the t-SNE map from the publication?

Most of these analyses are also available from the main page of R2. Some, such as *tSNE manuscript*, can only be found in the scope.


Step 3: Go directly to a scope with a link
------------------------------------------

Some scopes have their own web address. One example is the Pan-Cancer Proteome Atlas (TPCPA), which contains 9,670 proteins measured in 999 primary tumors of 22 cancer types ([Cancer Cell 2025](https://doi.org/10.1016/j.ccell.2025.05.003)). The study was led by Connie Jimenez of Amsterdam UMC. You can read more about it in the [Amsterdam UMC news item](https://www.amsterdamumc.org/en/research/institutes/cancer-center-amsterdam/news/the-pan-cancer-proteome-atlas-discovery-of-cancer-biomarkers-and-therapies.htm).

1. Open [r2platform.com/TPCPA](http://r2platform.com/TPCPA).
2. Choose a tile on the landing page to start exploring the protein data.

    ![](_static/images/Datascope/Datascope_tpcpa.png "Figure 3: The landing page of the Pan-Cancer Proteome Atlas")

    [**Figure 3: The landing page of the Pan-Cancer Proteome Atlas**](_static/images/Datascope/Datascope_tpcpa.png)


Step 4: Limit R2 to one topic
-----------------------------

Other scopes do not need a landing page. They limit R2 to the datasets of one subject, so that you do not have to filter the dataset grid each time.

1. In the left-hand menu, go to *Change Data Scopes* and subsequently go to the *tumor* section and click on the *neuroblastoma* tile.

    ![](_static/images/Datascope/Datascope_select.png "Figure 4: Select the neuroblastoma scope from the menu")

    [**Figure 4: Select the neuroblastoma scope from the menu**](_static/images/Datascope/Datascope_select.png)

2. Open the dataset grid by clicking on the dataset name in field 2. The grid now only shows datasets that belong to the neuroblastoma scope.

The number of available samples is also much lower than before. The scope applies to your analyses as well, such as the *2D distribution*.


Step 5: Return to all datasets
------------------------------

A scope stays active while you work in R2. **Are you missing a dataset that you expected to see?** Check first whether a scope is still active.

To return to all datasets, on the main page, at the top section (0 - Dataset Scopes ) click *Exit scope*  and remove the scope there. You can also choose a different scope in the same place.


----------

  ![](_static/images/R2d2_logo.png)**Did you know that you can link to a data scope?**   This is useful in a manuscript, presentation or email. This link, for example, opens R2 with only the neuroblastoma datasets:

  [https://hgserver1.amc.nl/cgi-bin/r2/main.cgi?&dscope=NRBL](https://hgserver1.amc.nl/cgi-bin/r2/main.cgi?&dscope=NRBL)

----------


Would you like a data scope for your own publication?
-----------------------------------------------------

With a data scope, readers of your paper can explore your data themselves, without downloading files or writing code. A scope can offer:

- a landing page for your publication, project or consortium;
- tiles that open your key analyses with the right settings;
- a link that you can include in your manuscript;
- access for everyone, or only for your own group, for example before publication.

Send an email to <r2-support@amsterdamumc.nl> to discuss the possibilities. It helps if you include:

- the title of your publication or project, and a link if it is already public;
- the type of data and the number of samples;
- where the data can be found, such as a Gene Expression Omnibus number (GSE\*\*\*\*\*);
- the figures or analyses that you would like to show;
- who should have access.

Is your data not in R2 yet? See [R2 Dataset Addition](R2_Dataset_Addition.html) for the file formats and other details.


Where to go next
----------------

- [Using Datasets](Using_Datasets.html): find and select datasets for your own question.
- [View a Gene](One_Gene_View.html): explore the expression of a gene in a dataset.
- [Sample maps: t-SNE / UMAP](tSNE_dimensionality_reduction.html): see how samples group together.
- [Integrative Analysis: WGS/NGS data](Integrative_analysis_WGS_data.html): work with whole-genome sequencing data.

New data scopes are added regularly. Have a look at the overview in R2 once in a while, or follow us on [LinkedIn](https://www.linkedin.com/company/72569174/), [Facebook](https://www.facebook.com/r2platform/) or [X](https://twitter.com/r2_platform) for announcements.


Final remarks
-------------

Every data scope is different, so this chapter only covers the basics. If you encounter any quirks or issues, or have an idea for a new data scope, please do not hesitate to contact R2 support at <r2-support@amsterdamumc.nl>.

We hope that this tutorial has been useful.

Best regards,
The R2 support team.
