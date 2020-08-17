#### Inputs

SLAW recommended inputs format is mzML, while mzXML can be processed if the selected peakpicking is _ADAP_ mzXML can also be provided. SLAW input files needs to be input in 4 differents classes:

* __QC__: QC samples scattered in your experiment, these samples are __theoritically identical__ the QC sample are used at different steps of the processing, to extract reference peaks for alignment and to detect isotopes and adducts. THey can also be used to filter QCs.
* __blank__: Blanks are empty samples which only contains solvent and chemical noise, they will be discarded from the final peaktable.
* __MS2__: Samples which includes MS2 spectra but on which MS1 peakpicking should not be performed. These MS2 spectra will be mapped to the feature after alignment.
* __samples__: All the other samples, if they includes MS2 spectra these spectra will also be extracted.

SLAW provide two ways to input these information, the recommended way is to provide a table with 2 columns 