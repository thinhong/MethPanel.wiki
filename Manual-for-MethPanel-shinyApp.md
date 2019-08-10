# Login
You need an username and password in order to login the _MethPanel_ shinyApp.
![](https://github.com/thinhong/MethPanel/blob/master/figures/1_login.PNG)
After login, you can choose which project to work on, you can also logout here.
![](https://github.com/thinhong/MethPanel/blob/master/figures/2_selectproj_logout.PNG)
# 1. FASTQ QC
The trimmed FASTQ metrics table are displayed on the right-hand side. For further examination, you can select any sample at the sidebar and click the Download button to download details of these metrics.
![](https://github.com/thinhong/MethPanel/blob/master/figures/3_trim.PNG)

# 2. Alignment
You can select any metric to visualize here, the rest of metrics that cannot be plotted are also shown in table.
![](https://github.com/thinhong/MethPanel/blob/master/figures/4_alignment.PNG)

# 3. DNA methylation
The DNA methylation tab including 3 pages as follow:
## Overview
You can visualize heatmaps for coverage and DNA methylation ratio here, simply choose which option to display on the left-hand sidebar
![](https://github.com/thinhong/MethPanel/blob/master/figures/5_dnameth_overview.PNG)

## Amplicon DNA methylation
boxplots for all amplicons and single amplicon
![](https://github.com/thinhong/MethPanel/blob/master/figures/6_dnameth_allamps.PNG)

## DNA methylation for group
After downloading the template, the Group column need to be filled in.

<img src="https://github.com/thinhong/MethPanel/blob/master/figures/meth_template_guide.png" width="400">

where users can visualise amplicon in group for comparison
![](https://github.com/thinhong/MethPanel/blob/master/figures/7_8_dnameth_group_full.png)

# 4. Pattern
Pattern of DNA methylation can be shown in the heatmaps.
![](https://github.com/thinhong/MethPanel/blob/master/figures/9_pattern.PNG)

# 5. Polymorphism 
Polymorphism scores can be plotted for all amplicons and single amplicon.
![](https://github.com/thinhong/MethPanel/blob/master/figures/10_polymorphism.PNG)

# 6. PCR bias correction
After downloading the template, the Expectation column (of DNA methylation from spike-in samples) need to be filled in.

<img src="https://github.com/thinhong/MethPanel/blob/master/figures/pcr_bias_guide.png" width="400">

_MethPanel_ allows users to correct PCR bias by amplicon and CpG site. The full table of before and after DNA methylation can be downloaded.
![](https://github.com/thinhong/MethPanel/blob/master/figures/11_pcr_bias.png)

