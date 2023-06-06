Tutorial EEG data were preprocessed using a custom pipeline, developed with microstate analysis in mind. Since microstate analysis is an analysis of scalp potential topographies, careful caution must be taken when removing or cleaning topographies. As such, this pipeline tries to strike a balance between removing noise and retaining topographic variance. While it was tested with developmental EEG data, it can be used to preprocess EEG data from most human populations with modifications to the parameters. 

**Required Software**
* MATLAB (MathWorks, Natick, MA)
* EEGLAB
> * Delorme, A., & Makeig, S. (2004). EEGLAB: an open source toolbox for analysis of single-trial EEG dynamics including independent component analysis. *Journal of Neuroscience Methods*, 134(1), 9-21. [https://doi.org/10.1016/j.jneumeth.2003.10.009](https://doi.org/10.1016/j.jneumeth.2003.10.009)

You will also need to download the following EEGLAB tools (if they are not already downloaded):
* CleanLine
> * Mullen, T. (2012). NITRC: CleanLine: Tool/Resource Info. [https://www.nitrc.org/projects/cleanline](https://www.nitrc.org/projects/cleanline)
* ICLabel
> * Pion-Tonachini, L., Kreutz-Delgado, K., & Makeig, S. (2019). ICLabel: An automated electroencephalographic independent component classifier, dataset, and website. *NeuroImage*, 198, 181–197. [https://doi.org/10.1016/j.neuroimage.2019.05.026](https://doi.org/10.1016/j.neuroimage.2019.05.026)
* TBT
> * Ben-Shachar, M. S. (2018). TBT: Reject and interpolate channels on a epoch by epoch basis (2.6.1). [https://doi.org/10.5281/zenodo.1241518](https://doi.org/10.5281/zenodo.1241518)