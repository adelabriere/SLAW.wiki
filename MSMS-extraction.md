## MS-MS spectra extraction

SLAW extract representative MS-MS spectra of the aligned features when available in any samples. However, for some samples notably in DDA with a lot of fragmentation events, the numbers of points on each chromatographic peak across MS1 scans can be way lower, making peakpicking performs poorly on these samples. In this case, SLAW allows the extraction of MS-MS spectra without peakpicking.  MS2 only files need to be placed into an MS2 folder in the input directory, or tagged as MS2 into the summary.txt, by putting their 'type' label as 'MS2'

### Differences in MS-MS spectrum extraction
MS-MS spectrum is extracted in two different manner, using the RMassBank package if the selected pekapicking is CENTWAVE or OPENMS, or using MZmine if ADAP is selected.

As the MS-MS spectra extraction is performed at the same time than peakpicking, the related parameters are stored in the peakpicking step parameters:

* __peakpicking/peaks_deconvolution/ms2_mz_tol__: (_Float_). The tolerance in Dalton to map a an MS2 precursor to a peak.
* __peakpicking/peaks_deconvolution/ms2_rt_tol__: (_Float_). The tolerance in minutes to map an MS2 precursor to a peak.
* __peakpicking/noise_level_ms2:__: (_Float_). A cut-off threshold in intensity. All points below this threshold will be discarded.



