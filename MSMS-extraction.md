## MS-MS spectra extraction

SLAW extract representative MS-MS spectra of aligned feature when available in any samples. However, for some samples notably in DDA with a lot of fragmentation event, the numbers of points on each chromatographic peak across MS1 scans can be way lower, making peakpicking performs poorly on these samples. In this case SLAW allows the extraction of MS-MS spectra without peakpicking.  MS2 only files need to be placed into an MS2 folder in the input directory, or tagged as MS2 into the summary.txt.



