The most popular tools include XCMS, Mzmine 2.

MzMine 2 has a nice GUI, but difficult to scale up for large projects.

OpenMS has a nice ecosystem. The origin in proteomics however shows in the algorithms for metabolomics data processing:
https://abibuilder.informatik.uni-tuebingen.de/archive/openms/Documentation/release/latest/html/classOpenMS_1_1ElutionPeakDetection.html
For ultrahigh-resolution data, IMHO, the "Mass trace" is adequate but the local maxima method of peak detection is probably limited. Peaks are more complex for metabolites than peptides. 
More options of peak detection may be desired but need further evaluation.


More general discussions of concepts and steps are at
https://github.com/shuzhao-li/Notebooks-computational-metabolomics/wiki/Steps-in-LC-MS-metabolomics-data-processing-and-analysis 