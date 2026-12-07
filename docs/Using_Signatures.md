<a id="using_signatures"></a>

Using signatures
================

*Summarize a list of genes in one score per sample, and find gene signatures that correlate with it*

Scope
-----

To interpret gene-expression data at the level of biological processes rather than individual genes, R2 offers several ways to convert a list of genes (a "signature" or "gene set") into a single activity score per sample. These methods differ in how they summarize the expression of the genes in the signature. In this chapter we introduce three approaches: the R2 signature score, which is the average z-score of the genes in a gene set (optionally weighted when an up- and a downregulated gene set are combined), and two methods from the literature, GSVA and ssGSEA.

We define a signature as a collection of genes that are grouped on the basis of a shared property. That property can be membership of a gene-ontology class, the genomic location of the genes, or something potentially more meaningful, such as a functional pathway signature. Functional pathway signatures are mRNA proxies for a particular perturbation, such as the downregulation of a gene or the treatment with a targeted compound (drug). In this context in particular, the collection of genes may predict the activity of a process. Assessing that activity gene by gene is cumbersome; it is much more practical to express the behavior of all the genes in a single value. R2 does this with a signature score, which it calculates for every sample in a dataset. The signature score is simply the average z-score of the genes in the gene set, after a z-score transformation of the dataset (the same transformation R2 uses to draw a heatmap) (Figure 1). R2 calculates these scores automatically when you create a heatmap with "View Geneset (Heatmap)". For very large datasets you can calculate the scores directly with "Create gene set signature score". Most functional signatures contain both upregulated and downregulated genes. If you use both as a single list, the downregulated genes counteract the upregulated genes and the two groups level each other out. To avoid this, you can create 2 separate gene sets: one with only the upregulated genes and one with only the downregulated genes.

![](_static/images/Genesetsignatures/Genesetcorrelation_sig_score_explained_v0.png "Figure 1: Signature score: one gene set vs up/down gene sets")

[**Figure 1: Signature score: one gene set vs up/down gene sets**](_static/images/Genesetsignatures/Genesetcorrelation_sig_score_explained_v0.png)

In this tutorial you will learn:

-   What a gene signature is
-   How to create a track from the scores of a gene signature
-   How to relate a weighted gene signature track to a single gene
-   How to find gene signatures that correlate with a track
-   How to calculate GSVA and ssGSEA scores in R2

------------------------
  ![](_static/images/R2d2_logo.png)**Did you know that you can create gene set couples**
>*R2 can also recognize coupled pairs of up- and downregulated gene sets by their names. When you select multiple gene sets in "View Geneset (Heatmap)", R2 treats 2 gene sets as a couple if their names share the same prefix and end in \_up and \_down (or \_dn), for example mycn\_up and mycn\_down. R2 then subtracts the score of the downregulated genes from the score of the upregulated genes, which gives one combined signature score. The 2 lists are combined in two ways: with equal weight for both lists (the matched score, \_m), or weighted by the number of genes in each list (the weighted matched score, \_wm).*

------------------

Step 1: Creating a gene set signature as a track in R2
---------------

We start by creating the signature scores for a pair of gene sets. In this tutorial we use a published functional MYCN pathway activity signature, which was created on the Neuroblastoma 88 dataset (Valentijn et al. 2012 [1]) and is provided within R2.

1.  Start at the main page. Make sure that "Single Dataset" is selected in box 1.
2.  In box 2, check that the dataset is "Tumor Neuroblastoma public - Versteeg - 88 - MAS5.0 - u133p2".  

Box 3 offers two options to create a signature score (Figure 2). "View Geneset (Heatmap)" first shows a hierarchically clustered heatmap, from which you can then create a track of the signature score. "Create gene set signature score" calculates the signature scores directly, without drawing a heatmap; this is recommended for large (single cell) datasets. 
3. For this tutorial, select "View Geneset (Heatmap)" in box 3 and click "Next".

    ![](_static/images/Genesetsignatures/genesetcorrelation_select_create.png "Figure 2: Generating gene set signatures")

    [**Figure 2: Generating gene set signatures**](_static/images/Genesetsignatures/genesetcorrelation_select_create.png)

4.  On the next page, click "Select gene set" (Figure 3, left).
5.  In the pop-up, select r2 provided gene lists > oncogenomics_valentijn > functional_genesignature > r2_imr32mycn_dn and r2_imr32mycn_up (Figure 3, right).

    ![](_static/images/Genesetsignatures/genesetcorrelation_selectsignatures1a.png "Figure 3: Selecting the gene sets")

    [**Figure 3: Selecting the gene sets**](_static/images/Genesetsignatures/genesetcorrelation_selectsignatures1a.png)

6.  Confirm the selection with the green "Confirm selection" button and click "Submit".
7.  R2 now draws a hierarchically clustered heatmap of the selected gene sets. The red markings at the right side of the heatmap show to which gene set each gene belongs (Figure 4, box A). Below the heatmap (Figure 4, box B), the first two blue-white-red rows show the scores of the two gene sets; the opposite behavior of the 2 signatures is clearly visible: samples with a high score (red) in the r2\_imr32mycn\_up row mostly have a low score (blue) in the r2\_imr32mycn\_dn row, and vice versa. The third and fourth rows show the combined scores of both gene sets (see point 8).

8.  Below the heatmap you find a small table (if you chose "Create gene set signature score", the table is at the top left of the page). The links in this table give the numerical values of the gene set scores. For a pair of gene sets, R2 creates 4 scores: one for each gene set, a matched score (\_m) in which the up- and downregulated genes count equally (50/50), and a weighted matched score (\_wm) in which each list counts in proportion to its number of genes. Click "store" for the weighted matched score (r2\_imr32mycn\_wm), so that we can use it in further analyses.

    ![](_static/images/Genesetsignatures/genesetcorrelation_selectsignaturessave.png "Figure 4: Gene sets and save signature options")

    [**Figure 4: Gene sets and save signature options**](_static/images/Genesetsignatures/genesetcorrelation_selectsignaturessave.png)

9.  R2 now shows the settings for the new track. By default R2 keeps the track for 24 hours, which is enough for this tutorial. Click "Create track" to store the new track (Figure 5).

    ![](_static/images/Genesetsignatures/genesetcorrelation_createscore1a.png "Figure 5: Generating a Track from a gene set signature score")

    [**Figure 5: Generating a Track from a gene set signature score**](_static/images/Genesetsignatures/genesetcorrelation_createscore1a.png)

The "Corr" links in the same table show how strongly each gene of the selected gene sets correlates with the signature score. The r-values are shown in a bar plot, sorted from the highest to the lowest value, with a table of the individual genes below it (Figure 6, see also Step 6).

![](_static/images/Genesetsignatures/genesignature_rplot.png "Figure 6: R-value plot")

[**Figure 6: R-value plot**](_static/images/Genesetsignatures/genesignature_rplot.png)

Step 2: Determine the activity of a signature
---------------

Now that we have created a signature score from our 2 lists of genes, we can use it as if it were a gene. For example, we can check how the MYCN pathway activity signature correlates with the mRNA expression of the MYCN gene.

1.  Go back to the main page, select "Correlate Gene with track" in box 3 and click "Next".
2.  On the next page, enter "MYCN" at "Gene / Reporter", select the new track (r2\_imr32mycn\_wm) at "Track" and click "Submit" (Figure 7).

    ![](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_group_vb.png "Figure 7: Gene MYCN vs signature score")

    [**Figure 7: Gene MYCN vs signature score**](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_group_vb.png)

3.  R2 now draws a YY-plot of the signature score and the MYCN mRNA expression of every patient. A YY-plot is not very informative here, so switch to an XY-plot: click the gear icon to open the plot options and select "XY" at "Graph type" (Figure 8).
4.  To make the plot more informative, color the patients by, for example, their MYCN amplification status: in the plot options, select "Color by a Track" at "Color mode" and "mycn\_amp" at "Color by Track". You can also change other settings, such as the dot size. Click "redraw plot" to redraw the plot.
5.  The plot clearly shows that MYCN amplified patients have a higher MYCN pathway activity score (Figure 8). A numerical track like this signature score can be used in many other analyses as well.

    ![](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_group_vd.png "Figure 8: Add group coloring")

    [**Figure 8: Add group coloring**](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_group_vd.png)

Step 3: Using signature scores
---------------

Instead of relating a signature to a single gene, you can also relate it to many other signatures at once. Many signature gene lists have been published over the past years. R2 can convert each of them into a signature score and search for correlations between these scores and your signature of interest. In this example we correlate the MES and ADRN signatures (van Groningen et al. 2017 [2]) with a selection of KEGG pathways in the same dataset.

1.  Go back to the main page, keep the dataset "Tumor Neuroblastoma public - Versteeg - 88 - MAS5.0 - u133p2", select "Geneset vs Genesets Correlations" in box 3 and click "Next" (Figure 9, left).

    ![](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_vb.png "Figure 9: Geneset vs Genesets Correlations")

    [**Figure 9: Geneset vs Genesets Correlations**](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_vb.png)

2.  On the next page, click **Select gene set** at "Gene set (source)" (Figure 9, right). In the pop-up, select r2 provided gene lists > oncogenomics\_groningen\_NatGen\_2017 > functional\_genesignature and click the green "Confirm selection" button.
3.  Do the same for "Gene set (target)" and select the gene sets you want to compare with, for example KEGG pathways > Cellular\_Processes > Cell\_growth\_and\_death. Click the green "Confirm selection" button (Figure 10). Leave the other settings as they are and click "next".

    ![](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_vb2.png "Figure 10: Choose the gene sets")

    [**Figure 10: Choose the gene sets**](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_vb2.png)

4.  R2 now correlates the MES and ADRN signatures with every gene set in the selected KEGG category. The result is a table of gene set versus gene set correlations, sorted by p-value (Figure 11). The "venn source / same / target" column shows how many genes the two gene sets have in common (same). The last column, "Range (source / target)", shows the range of the signature scores of the source and the target gene set.

    ![](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_vbc.png "Figure 11: Correlations and overlap between gene sets")

    [**Figure 11: Correlations and overlap between gene sets**](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_vbc.png)

5.  To inspect a correlation in more detail, click its "xy-plot" link.
6.  R2 now draws an XY-plot of all samples in the dataset, with the scores of the 2 signatures on the axes. The genes that the 2 signatures have in common are listed below the plot (Figure 12, left).
7.  To see the gene-by-gene expression, click the "View heatmap of" link, which shows the signatures as heatmaps (Figure 12, right).

    ![](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_c.png "Figure 12: XY signature score plot and heatmap of correlated gene sets")

    [**Figure 12: XY signature score plot and heatmap of correlated gene sets**](_static/images/Genesetsignatures/Genesetcorrelation_mycn_signature_vs_sign_c.png)

Step 4: Plot signature scores with "Relate two tracks"
---------------

In Step 3 we plotted signature scores directly from the table of gene set correlations. You can also plot signature scores that are stored as tracks against each other with the "Relate two tracks" module. In this example we use the MES (mesenchymal) and ADRN (adrenergic) signature scores in a combined dataset of neuroblastoma cell lines and 5 neural crest-derived cell lines (van Groningen et al. 2017 [2]).

1.  Go back to the main page and select the dataset "Mixed Neuroblastoma (MES-ADRN-Crest-Exp) - Versteeg - 52 - MAS5.0 - u133p2" in box 2.
2.  In box 3, select "Relate two tracks" and click "Next".
3.  On the next page, select adrn\_score (#) at "X track" and mes\_score (#) at "Y track", select "XY" at "Graph type" and click "Submit" (Figure 13). The plot shows a clear, significant negative correlation between the two signature scores, but not yet its biological meaning.

    ![](_static/images/Genesetsignatures/genesignature_mixed52_v2.png "Figure 13: Relate 2 tracks using gene signatures")

    [**Figure 13: Relate 2 tracks using gene signatures**](_static/images/Genesetsignatures/genesignature_mixed52_v2.png)

4.  To show the biological meaning, open the plot options (gear icon), select "Color by a Track" at "Color mode" and the "mes\_adrn\_time" track at "Color by Track". If the plot does not update by itself, click "redraw plot" (Figure 14).

    ![](_static/images/Genesetsignatures/genesignature_mixed52_trackcolor1a.png "Figure 14: Color by a biologically meaningful track")

    [**Figure 14: Color by a biologically meaningful track**](_static/images/Genesetsignatures/genesignature_mixed52_trackcolor1a.png)

5.  In the colored plot, the MES cell lines (orange) cluster with the neural crest-derived cell lines (green) in the upper left part, and the ADRN cell lines (blue) are in the lower right part. The purple dots are a time-series experiment in which overexpression of PRRX1 gradually shifts cells towards a MES state. The dark purple dots are the later time points, which have moved towards the MES cell lines; the light purple dots are controls or early time points.

Step 5: Drawing lines between samples in an XY plot
---------------

Sometimes it helps to show how samples in a dataset are related, for example by connecting the samples of a time series with a line. Let's connect the samples of the PRRX1 time series in this dataset.

1.  You can connect samples in two ways. Hold the Ctrl key and click the sample dots one by one; the dots are connected when you release the Ctrl key. Alternatively, enter the sample ids in the "Sample paths" box, using the format `sample1,sample2:colorcode:width`, where the color code is a hex code and the width is the line width. For this example, enter `gsm2413257, gsm2413247, gsm2413248, gsm2413249, gsm2413250, gsm2413251, gsm2413252, gsm2413253, gsm2413254, gsm2413255, gsm2413256:#222222` in the "Sample paths" box and click "redraw plot".

    ![](_static/images/Genesetsignatures/Genesignatures_time.gif "Figure 15: Connecting samples")

    [**Figure 15: Connecting samples**](_static/images/Genesetsignatures/Genesignatures_time.gif)

2.  The line connects the samples of the time series and follows their transition from the ADRN state to the MES state (Figure 15).

------------------------

![](_static/images/R2d2_logo.png)**Did you know box**

>*R2 offers several markers to highlight samples in a graph. You can enable them in the advanced prescriptions:*
> - *'dot': places a thick border around the sample*
> - *'circle': places a ring around the sample*
> - *'circle_2': places a ring closer around the sample*
> - *'circle_3': places a thin ring directly around the sample, effectively a thin border*
> - *'epicenter': places 3 rings of decreasing line width around the sample*
> - *'arrow': places a block arrow pointing to the sample*
> - *'triangle': places a filled triangle under the sample*
>
>*Note: 'arrow' and 'triangle' do not scale with the dot size.*

------------------------

Step 6: Signature gene correlations
---------------

The gene signature correlation option shows which genes of a gene set correlate best with the signature score.

1.  In the gene set table below the heatmap of Step 1 (Figure 4), where you stored the signature score, click the "Corr" link this time (Figure 16).

    ![](_static/images/Genesetsignatures/genesignature_selectCorrva.png "Figure 16: Select gene correlations")

    [**Figure 16: Select gene correlations**](_static/images/Genesetsignatures/genesignature_selectCorrva.png)

2.  R2 draws a bar plot of the r-values of all genes in the gene set(s) used for the signature score, sorted from the highest to the lowest correlation. Click a row in the table below the plot to draw an XY-plot of the expression of that gene (Y-axis) against the signature score (X-axis) for each sample (Figure 17).

    ![](_static/images/Genesetsignatures/genesignature_graphtableva.png "Figure 17: Ordered R-values + XY-plot")

    [**Figure 17: Ordered R-values + XY-plot**](_static/images/Genesetsignatures/genesignature_graphtableva.png)

When the signature score is based on more than one gene set, this plot shows the contribution of each gene to the score. R2 keeps the colors of the separate gene sets in the plot.

Alternative signature scores: GSVA and ssGSEA
---------------

The R2 signature score gives a fast and intuitive summary of the behavior of a gene set in your dataset. Every gene in the set counts equally, and because the score is an average of z-scores, it describes each sample relative to the other samples in the dataset. R2 also offers two methods from the literature that calculate unsupervised, single-sample enrichment scores: Gene Set Variation Analysis (GSVA) [3] and single-sample GSEA (ssGSEA) [4]. R2 calculates both with the GSVA package from Bioconductor.

-   **GSVA** first brings the expression of each gene to a common scale by estimating its distribution over all samples in the dataset. It then ranks the genes within each sample and compares the ranks of the genes inside the gene set with those outside it. Like the R2 signature score, a GSVA score describes a sample relative to the other samples in the dataset, and no predefined sample groups are needed.
-   **ssGSEA** ranks the genes within each sample and calculates an enrichment score from the ranks of the genes inside the gene set versus those outside it. The scores are then normalized by the range of all calculated values.

As before, the input is a gene expression dataset and one or more gene sets. The output is a heatmap with one gene set per row and one sample per column, plus a text file with all scores.

1.  Log in, open "Small Tools" in the top menu and select "GeneSetScores GSVA".
2.  Select a dataset, for example "Tumor Neuroblastoma public - Versteeg - 88 - MAS5.0 - u133p2".
3.  Click "Select gene set" and select one or more gene sets, for example r2 provided gene lists > oncogenomics\_groningen\_NatGen\_2017 > functional\_genesignature.
4.  Choose the transformation and, optionally, a subset of samples. GSVA expects normalized data; where applicable, log2 transformed data is recommended.
5.  At "Method", choose "GSVA" or "ssGSEA", and leave "plot heatmap" at "yes". By default the scores in the heatmap are scaled per row (z-score), which makes the gene sets easier to compare. Click "next".
6.  R2 shows the heatmap of the scores and a "Download" link to a tab-delimited text file with the scores of all samples.

The main differences with the R2 signature score are:

-   All genes in the dataset are used as background, so the gene filter of the dataset does not affect the score.
-   A gene set is only scored when its size is within a set range: 5 to 1500 genes for GSVA, and 15 to 500 genes for ssGSEA.
-   \_up and \_down gene set couples are not combined: every gene set gets its own score.

<!-- TODO Lieke: add a screenshot of the GSVA form (Figure 18) and of the resulting heatmap (Figure 19) here.   -->

Final remarks / future directions
---------------------------------

Everything described in this chapter can be done in R2: genomics analysis and visualization platform (http://r2platform.com / http://r2.amc.nl).

We hope that this tutorial has been helpful.

The R2 support team

References
----------

1.  Valentijn LJ, Koster J, Haneveld F, et al. Functional MYCN signature predicts outcome of neuroblastoma irrespective of MYCN amplification. *Proc Natl Acad Sci USA*. 2012;109(47):19190-19195. doi:10.1073/pnas.1208215109
2.  van Groningen T, Koster J, Valentijn LJ, et al. Neuroblastoma is composed of two super-enhancer-associated differentiation states. *Nat Genet*. 2017;49(8):1261-1266. doi:10.1038/ng.3899
3.  Hänzelmann S, Castelo R, Guinney J. GSVA: gene set variation analysis for microarray and RNA-seq data. *BMC Bioinformatics*. 2013;14:7. doi:10.1186/1471-2105-14-7
4.  Barbie DA, Tamayo P, Boehm JS, et al. Systematic RNA interference reveals that oncogenic KRAS-driven cancers require TBK1. *Nature*. 2009;462(7269):108-112. doi:10.1038/nature08460
