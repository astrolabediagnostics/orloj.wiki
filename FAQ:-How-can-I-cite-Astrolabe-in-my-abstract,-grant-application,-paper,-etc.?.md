Please cite [Amir et al., Front. Immunol., 11 June 2019](https://www.frontiersin.org/articles/10.3389/fimmu.2019.01315/full).

For your methods section, please use the following:

Single-cell data has been clustered using the _FlowSOM_ R package (Van Gassen et al., Cytometry A. 2015 Jul;87(7):636-45) and labeled using the Ek'Balam algorithm (Amir et al., Front Immunol. 2019 Jun 11;10:1315). Cell subset definitions follow Maecker et al., Nat Rev Immunol. 2012 Feb 17;12(3):191-200, and Finak et al., Sci Rep. 2016 Feb 10;6:20686. Cluster labeling, method implementation, and visualization were done through the Astrolabe Cytometry Platform (Astrolabe Diagnostics, Inc.).

If using the MDS map, please include:

The MDS map was generated using the _cmdscale_ R function (Torgerson, 1958, Theory and Methods of Scaling).

If using Differential Abundance Analysis, please include:

Differential abundance analysis was done using the _edgeR_ R package (Robinson et al., Bioinformatics. 2010 Jan 1;26(1):139-40; McCarthy et al., Nucleic Acids Res. 2012 May;40(10):4288-97) following the method outlined in Lun et al., Nat Methods. 2017 Jul;14(7):707-709.

If using Differential Expression Analysis, please include:

Differential expression analysis was done using the _limma_ R package (Ritche et al., Nucleic Acids Res. 2015 Apr 20;43(7)) following the method outlined in Weber et al., Commun Biol. 2019 May 14;2:183.