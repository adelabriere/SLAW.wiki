## Retention time correction

The retention time correction used in SLAW was developped to be applied online, potentially to thousands of samples. To do so the algorithm correct retentoin time on two passes, first it tried to detect references features and then using, the maximum deviation of these references features in each file is evaluated, and the retention time are then corrected using a LoRANSAC algorithm, using these parameters. The parameters related to the retention time correction are the following : 

* __grouping/num_references__: (_Integer_) The number of references features which will be extracted. These features ar eonly used to estimate the parameters of the LoRANSAC algorithm, the RT correction take into account all the feature anyway.
* __grouping/ppm__: (_Float_) The expected maximum mass deviation in ppm.
* __grouping/dmz__: (_Float_) The expected maximum mass deviation in m/z in Dalton. The considered mass deviation will be 
* __grouping/drt__: (_Float_) The expected maximum retention time deviation in minutes.
* __grouping/alpha__: (_Float_) A regularization term, it penalize higher RT deviation at the beginning of the gradients. 

After this step the peaks are mached together using binning along the mass axis. A kernel density estimation using is then used along the retention time dimension and peak are clustered together if they fall under the same density peak. The kernel of the gaussian is taken as a __grouping/drt__/3 and __grouping/dmz__ is used as the bin size.
