## Parameters optimization

Parameters optimization in SLAW can be performed using the three peakpicking methods is performed using a response surface optimization method similar to IPO. It uses a derivative-free optimization methods. To allows parameters optimization the __optimization/need_optimization__ following parameters need to be switched from _false_ to _true_.

The optimization procedure optionally include an initial parameters estimation which will provide reasonable parameters range before the actual optimization procedure. To perform  this initial parameters estimation  the argument __optimization/initial_estimation__ should be set to _true_.

Optimization is then performed for on a subset of files taken from the QC files if provided, the number of files used can be tuned using the __optimization/files_used__ arguments. At most __optimization/num_iterations__ sampling steps are performed.  __optimization/number_of_points__  points  (This number will always be at least _20_ ) are sampled randomly in the current parameter bounds. Peakpicking is performed and a metric is evaluated in the data. These sampled points are then used to estimates a polynomial surface using a LASSO regression. The maximum of the surface is then estimated using the 'L-BFGS-B' algorithm as implemented in python. The variables corresponding to non zero coeficient are extracted (At most 3) and the range of these parameters is reduced, the estimated maximum position on the polynomial surface is also added to the next iteration. 

Some parameters notably related to alignment are very hard to optimize as they depend of all your samples, or they depend of your preprocessing of the data and are very hard to estimate correctly, these notably includes the __grouping/drt__ tolerances, and the raw data noise (__noise_level_ms1__ and __noise_level_ms2__) and features levels noise (__peaks_deconvolution/noise_level__). While the initial estimation will try to provide estimates, it is better to tune these complex parameters yourselves before any real optimization is performed.


It is important to understand the metrics optimized by SLAW, SLAW try to make a compromise between sensitivity and reproducibility of the peak-picking process. To do so SLAW compute the harmonic mean between two different optimization metrics :

* _S<sub>iso</sub>_: Which is similar to the IPO score, which count the number of isotopic peaks
* _S<sub>integ</sub>_: Which count the number of peaks integrated reliably, ie with a constant peakwidth. To do so the peaks are aligned, and for each feature detected in every file the CV of all the peakwidths are calculated. If this CV is inferior to 10% the peak is considered to be integrated reliably.

The optimization process used by SLAW include the following parameters:

* __optimization/need_optimization__: (_Boolean_) Shall the parameters be optimized at all. If it is set to true, only the parameters which have a _range_ will be optimized.
* __optimization/initial_estimation__: (_Boolean_) Shall an initial parameters estimation be done.
* __optimization/files_used__: (_Integer_) The number of QC files which will be used during optimization. 
* __optimization/num_iterations__: _(Integer)_ The maximum number of sampling steps. If there is no improvement after a sampling step the optimization stops. Typically 10 iterations should be enough.
* __optimization/number_of_points__: _(Integer)_ The number of points sampled at each step. It should be superior to 20. If it is not it will be set to 20. A higher number of points will give you better results. 

The results of the optimization are stored in the _temp_optim_ subfolder of the output directory. Two important files are notably __summary_par_peakpicking.csv__ and __summary_par_alignment.csv__ which store the rvaluation of the different criteria aswell as the parameters.

