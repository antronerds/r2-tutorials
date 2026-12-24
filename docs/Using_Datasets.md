<a id="using_datasets"> </a>

Using Datasets: find and select public genomics data in R2
==========================================================

*Find a public genomics dataset and start exploring it in your browser, no coding needed*

Scope
-----

R2 gives you access to 3,000+ public datasets, spanning millions of samples. They cover many cancer types, other diseases, normal tissues and cell lines, and include expression, methylation, single-cell data and much more. New datasets are added frequently.

In this tutorial you will:

- select a dataset and make a first plot with it (Steps 1 to 3);
- search for datasets that fit your own research question (Step 4);
- learn how to analyze several datasets together, save favorites, focus R2 on one topic, and add your own data.

**You do not need an account to start.** Go to [r2platform.com](https://r2platform.com) and choose *Use R2 without an account*. A free account is needed to save favorites and to access private datasets.

The example dataset is *Tumor Colon - Nunes - 1063 - tpm - ensh38e98*, which contains 1063 Colorectal Cancer tumor samples. It is used in many of the other tutorials as well.


Step 1: Open the dataset grid
-----------------------------

1. The numbered boxes (fields) on the main page guide you through an analysis. In field 1, select *Single Dataset* if it was not already selected.

    ![](_static/images/Usingdatasets/UsingDataset_selectv1a.png "Figure 1: Select Single Dataset in field 1")

    [**Figure 1: Select Single Dataset in field 1**](_static/images/Usingdatasets/Usingdatasets_type1a.png)

2. In field 2, click on the name of the preselected dataset (It could already be the right one).

    ![](_static/images/Usingdatasets/Usingdatasets_type1a.png "Figure 2: Click on the dataset name in field 2")

    [**Figure 2: Click on the dataset name in field 2**](_static/images/Usingdatasets/UsingDataset_selectv1a.png)

A popup window with the dataset grid appears. Each row is a dataset, and each column describes one of its characteristics.


Step 2: Select the example dataset
----------------------------------

1. Type *Nunes* in the search box of the **Author** column and *1063* in the **N** (number of samples) column. The grid now only shows the datasets that match both filters.
2. Click on the row of *Tumor Colon - Nunes- 88 - tpm - ensh38e98*. An information panel appears below the grid. It describes the dataset and, if available, links to the original data source and the PubMed record. Any changes made by the R2 team, such as data transformations or annotation changes, are listed under *Adjustments*.

    ![](_static/images/Usingdatasets/UsingDataset_select_by_row.png "Figure 3: Filter the grid and click on a row to select a dataset")

    [**Figure 3: Filter the grid and click on a row to select a dataset**](_static/images/Usingdatasets/UsingDataset_select_by_row.png)

3. Click the blue *Confirm selection* button. The dataset name now appears in field 2 of the main page, and the dataset is ready for analysis.


Step 3: Make your first plot
----------------------------

1. In field 3, select *View a Gene* and click *Next*.
2. Type *vim* in the *Search by Gene* field and click on the first VIM reporter in the list.
3. Keep the default settings and click *Next*.

R2 now shows the expression of Vimentin in all 1063 tumors, ordered from low to high. The colored tracks below the graph show the annotation of each sample, such as CMS classification. Hover over a sample to see its details. Many things are possible from this view

The [View a Gene](One_Gene_View.html) tutorial explains this graph and its settings in more detail.


Step 4: Find a dataset for your own question
--------------------------------------------

**Search the grid**

Every column of the grid has its own search or filter option, and you can combine them. For example:

- **Tissue/Tumor**: type part of a word, such as *medull* for medulloblastoma pediatric cancer datasets.
- **Data type**: use the *Select Filter* dropdown to show, for instance, only methylation datasets.
- **Author**: find the dataset of a specific research group or publication.
- **N**: search for a specific number of samples, or sort the datasets by size.

The number of datasets that match your filters is shown in the bottom right corner of the grid.

   ![](_static/images/Usingdatasets/UsingDataset_select_autofill_text.png "Figure 4: Type a keyword to filter the list of datasets")

   [**Figure 4: Type a keyword to filter the list of datasets**](_static/images/Usingdatasets/UsingDataset_select_autofill_text.png)

To find the largest neuroblastoma (a pediatric cancer) datasets, for example, type part of the word *neuroblastoma* in the **Tissue/Tumor** column. Then use the dropdown of the **N** column to sort the datasets in descending order.

   ![](_static/images/Usingdatasets/UsingDataset_combine_grid_filters_v1.png "Figure 5: Combine a keyword with sorting on the number of samples")

   [**Figure 5: Combine a keyword with sorting on the number of samples**](_static/images/Usingdatasets/UsingDataset_combine_grid_filters_v1.png)

**Check that the dataset suits your analysis**

- **Survival analysis**: the dataset must contain survival data. The Kaplan-Meier module in the left-hand menu shows which datasets have it. See [Working with Kaplan Meier](Kaplan_Meier.html).
- **Comparing groups**: check that the samples are annotated with the groups you want to compare, and that each group contains enough samples. See [Differential expression](Differential_Expression.html).
- **Comparing datasets in the MegaSampler**: the datasets must share the same chip type and normalization. See [Multiple datasets overview with Megasampler](Multiple_Datasets.html).

----------

  ![](_static/images/R2d2_logo.png)**Did you know that a dataset name tells you what is in the dataset?**   The parts of the name correspond to the columns of the dataset grid. R2 serves many different types of data, from the latest single cell resources, to bulk RNAseq, but even older microarray platforms. In this way you can reuse all of the public inheritance, to assess your data science queries effectively. Below an example for a microarray study, that shows the skeleton for any dataset in R2.

  For *Tumor Neuroblastoma public - Versteeg - 88 - MAS5.0 - u133p2* these are:

  - *Tumor Neuroblastoma public*: the type of dataset
  - *Versteeg*: the author
  - *88*: the number of samples
  - *MAS5.0*: the normalization method, here a standard method for Affymetrix arrays
  - *u133p2*: the chip type or platform, here the Affymetrix Human Genome U133 Plus 2.0 array

  ![](_static/images/Usingdatasets/UsingDataset_understanding_dataset_names.png "Figure 6: The parts of a dataset name correspond to the columns of the grid")

  [**Figure 6: The parts of a dataset name correspond to the columns of the grid**](_static/images/Usingdatasets/UsingDataset_understanding_dataset_names.png)

----------


Analyze several datasets together
---------------------------------

To work with more than one dataset, select *Across Datasets* in field 1. Field 2 then shows the analyses that are available for multiple datasets, such as viewing the expression of one gene in many datasets.

   ![](_static/images/Usingdatasets/UsingDatasets_SelectAcrossDatasetsInR2v1.png "Figure 7: Select Across Datasets in field 1")

   [**Figure 7: Select Across Datasets in field 1**](_static/images/Usingdatasets/UsingDatasets_SelectAcrossDatasetsInR2v1.png)

See [Multiple datasets overview with Megasampler](Multiple_Datasets.html) for a step-by-step example.


Optional: Save your favorite datasets
-------------------------------------

If you often use the same datasets, you can mark them as favorites, which will make them appear at the top of the dataset grid. This requires a free account, which you can create via *Login/Register*.

1. Open the dataset grid by clicking on the dataset name in field 2.
2. Tick the favorite box in the last column on the right for each dataset you want to keep. Untick the box to remove a favorite.

Favorites are always listed at the top of the grid and have a green background in the selection column.

   ![](_static/images/Usingdatasets/UsingDataset_selectfav_v1.png "Figure 8: Manage your favorite datasets")

   [**Figure 8: Manage your favorite datasets**](_static/images/Usingdatasets/UsingDataset_selectfav_v1.png)


Optional: Focus R2 on one topic with data scopes
------------------------------------------------

A data scope limits R2 to a selection of datasets, for example only neuroblastoma datasets. Some scopes also have their own landing page, with extra functions and shortcuts for a specific publication or subject.

To use a scope, click *Change Data Scopes* in the left-hand menu and choose one of the available scopes. You can remove the scope in the same place.

**Writing a paper?** You can link your readers directly to a scope. This link, for example, opens R2 with only the neuroblastoma datasets:

[https://hgserver1.amc.nl/cgi-bin/r2/main.cgi?&dscope=NRBL](https://hgserver1.amc.nl/cgi-bin/r2/main.cgi?&dscope=NRBL)

See [DataScopes](DataScopes.html) for more details. If you would like a scope for your own publication or consortium, contact <r2-support@amsterdamumc.nl>.


Add a dataset to R2
-------------------

**Public data.** We regularly scan public repositories for interesting datasets. Is the dataset you need not in R2 yet? Send an email to <r2-support@amsterdamumc.nl> with a link to the publicly accessible files, such as a Gene Expression Omnibus number (GSE\*\*\*\*\*). We will then have a look and will try to add it to the platform as a service to the community.

**Your own private data.** You can also analyze your own unpublished data in R2. Access can be restricted to you with a private account or to your research group, via a usergroup. Send an email to <r2-support@amsterdamumc.nl> to ask about the procedure.

See [R2 Dataset Addition](R2_Dataset_Addition.html) for the file formats and other details.


Where to go next
----------------

- [View a Gene](One_Gene_View.html): explore the expression of a gene in your dataset.
- [Differential expression](Differential_Expression.html): find genes that differ between groups of samples.
- [Working with Kaplan Meier](Kaplan_Meier.html): relate gene expression to survival.
- [Multiple datasets overview with Megasampler](Multiple_Datasets.html): compare a gene across datasets.

Prefer to watch? Demonstration videos are available on the [R2 YouTube channel](https://www.youtube.com/c/R2GenomicsPlatform).


Final remarks
-------------

All the procedures described in this chapter can be carried out in the R2: Genomics Analysis and Visualization Platform ([r2platform.com](https://r2platform.com) or [r2.amc.nl](http://r2.amc.nl)).

If you encounter any quirks or issues, please do not hesitate to contact R2 support at <r2-support@amsterdamumc.nl>.

We hope that this tutorial has been useful.

Best regards,
The R2 support team.
