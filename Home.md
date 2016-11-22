Welcome to the CESL-STEHM-GP wiki!

This will eventually be used to host a tutorial on CESL-STEHM-GP.

CESL-STEHM-GP is intended to be used to generate Gaussian process-based, spatio-temporal empirical hierarchical models of sea-level data with both vertical and temporal uncertainty. It assumes uncertainties are normally distributed, and uses the noisy-input Gaussian process method of McHutchon and Ramussen (2011) to translate temporal uncertainties into comparable vertical uncertainties.    

This code requires MATLAB with the Statistics, Optimization, and Global Optimization Toolboxes. It is known to run with MATLAB 2015b.

The [MFILES](../tree/master/MFILES) directory contains the core functions of this code. The [scripts-skeleton](../tree/master/scripts-skeleton) directory contains a skeletal set of scripts. (See [scripts-KoppEtAl2016](../tree/master/scripts-KoppEtAl2016) for a real example, as used in Kopp et al., 2016).

The master script for these applications is [runAnalyzeCESL](../tree/master/scripts-skeleton/runAnalyzeCESL.m), which calls various subsidiary scripts. Particular attention should be paid to [runSetupCESLCovariance](../tree/master/scripts-skeleton/runSetupCESLCovariance.m), which defines the covariance functions with characterize the different priors, including the hyperparameter bounds used by the optimization code. [runImportCESLDataSets](../tree/master/scripts-skeleton/runImportCESLDataSets.m), which imports the data file into a data structure, will also require some attention.

## Further reading on underlying methods

* [Rasmussen C, Williams C (2006) Gaussian Processes for Machine Learning (MIT Press, Cambridge, MA).](http://www.gaussianprocess.org/gpml/)
* [McHutchon A, Rasmussen C (2011) Gaussian process training with input noise.
*Advances in Neural Information Processing Systems* (Neural Inf Process Syst Found, La Jolla, CA), Vol 24, pp 1341–1349.](http://papers.nips.cc/paper/4295-gaussian-process-training-with-input-noise)
* [R. E. Kopp, A. C. Kemp, K. Bittermann, B. P. Horton, J. P. Donnelly, W. R. Gehrels, C. C. Hay, J. X. Mitrovica, E. D. Morrow, and S. Rahmstorf (2016). Temperature-driven global sea-level variability in the Common Era. *Proceedings of the National Academy of Sciences* 113, E1434-E1441. doi:10.1073/pnas.1517056113.](http://dx.doi.org/10.1073/pnas.1517056113)
* [Tingley MP, et al. (2012) Piecing together the past: Statistical insights into paleo-
climatic reconstructions. *Quaternary Science Reviews* 35, 1–22. doi:10.1016/j.quascirev.2012.01.012](http://dx.doi.org/10.1016/j.quascirev.2012.01.012)