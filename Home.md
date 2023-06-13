# Electroencephalography (EEG) Microstate Analysis Tutorial

| [Getting Started](https://github.com/jamiegonzalez/idk/wiki/Getting-Started) | [Data Preprocessing](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) | [Comprehensive Tutorial](https://github.com/jamiegonzalez/idk/wiki/Tutorial) | [Download Tutorial Files](https://github.com/jamiegonzalez/idk/wiki/Files) |
| :----------------: | :----------------: | :----------------: | :----------------: |
| [<img width="64" height="64" src="https://img.icons8.com/external-wanicon-lineal-wanicon/64/external-brain-online-course-wanicon-lineal-wanicon.png" alt="external-brain-online-course-wanicon-lineal-wanicon"/>](https://github.com/jamiegonzalez/idk/wiki/Getting-Started) | [<img width="80" height="80" src="https://img.icons8.com/dotty/80/data-arrived.png" alt="data-arrived"/>](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) | [<img width="80" height="80" src="https://img.icons8.com/dotty/80/laptop-metrics--v2.png" alt="laptop-metrics--v2"/>](https://github.com/jamiegonzalez/idk/wiki/Tutorial) | [<img width="80" height="80" src="https://img.icons8.com/dotty/80/compare.png" alt="compare"/>](https://github.com/jamiegonzalez/idk/wiki/Files) |

<img align="right" width="300" alt="baby_each"  src="https://github.com/jamiegonzalez/idk/assets/131913466/e62dc001-2883-4108-a8fa-5b12d93e6841">

Hello! This GitHub Wiki provides a comprehensive tutorial for performing microstate analysis of resting-state EEG data in [Cartool](https://sites.google.com/site/cartoolcommunity/) (cartoolcommunity.unige.ch) – a free, easy-to-use software that has been programmed by Denis Brunet from the Functional Brain Mapping Laboratory (FBMLab), Geneva, Switzerland, and is supported by the Center for Biomedical Imaging (CIBM) of Geneva and Lausanne, Switzerland. [Christoph M. Michel, PhD](https://scholar.google.com/citations?user=5pcRx94AAAAJ&hl=en&oi=ao), is the Head of the FBMLab. 

This tutorial was written by [Armen Bagdasarov](https://scholar.google.com/citations?user=6IB0vQMAAAAJ&hl=en), a PhD student in Clinical Psychology at Duke University, and [Michael Gaffrey, PhD](https://scholar.google.com/citations?user=Bv5ejP0AAAAJ&hl=en&oi=ao), the Craig Yabuki Research Chair of Mental & Behavioral Health at Children’s Wisconsin. We thank Jamie Gonzalez for setting up this GitHub Wiki.

This tutorial was created to increase methodological accessibility of EEG microstate analysis.

It uses resting-state EEG data recorded from 5-to-10-month-old infants. However, it is applicable to resting-state EEG data recorded from most human populations. Detailed descriptions of all analysis steps with screenshots and videos are provided, as well as tutorial EEG data that may be downloaded. Before getting started, it is recommended that you have read the following paper. And, if you use any part of this tutorial for your own work, please cite it. Thank you!
* [PREPRINT CITATION COMING SOON!]

It is also recommended that you read the following papers to get acquainted with EEG microstate analysis as a neuroimaging tool:
* Brunet, D., Murray, M. M., & Michel, C. M. (2011). Spatiotemporal analysis of multichannel EEG: CARTOOL. *Computational Intelligence and Neuroscience*, 2011, 1-15. [https://doi.org/10.1155/2011/813870](https://doi.org/10.1155/2011/813870)
* Khanna, A., Pascual-Leone, A., Michel, C. M., & Farzan, F. (2015). Microstates in resting-state EEG: current status and future directions. *Neuroscience & Biobehavioral Reviews*, 49, 105-113. [https://doi.org/10.1016/j.neubiorev.2014.12.010](https://doi.org/10.1016/j.neubiorev.2014.12.010)
* Michel, C. M., & Koenig, T. (2018). EEG microstates as a tool for studying the temporal dynamics of whole-brain neuronal networks: a review. *Neuroimage*, 180, 577-593. [https://doi.org/10.1016/j.neuroimage.2017.11.062](https://doi.org/10.1016/j.neuroimage.2017.11.062)
* Michel, C. M., & Brunet, D. (2019). EEG source imaging: a practical review of the analysis steps. *Frontiers in Neurology*, 10, 325. [https://doi.org/10.3389/fneur.2019.00325](https://doi.org/10.3389/fneur.2019.00325)

If you have issues or questions as you work through this tutorial, please submit them to the [Issues](https://github.com/jamiegonzalez/idk/issues) page of this GitHub. For all other needs, please contact Armen Bagdasarov at armen.bagdasarov@duke.edu.