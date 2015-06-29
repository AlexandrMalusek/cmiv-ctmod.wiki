The cmiv-ctmod toolkit is a C++ class library based on the CERN’s application development framework ROOT. It uses the Monte Carlo method to simulate energy imparted to a CT-scanner detector array. The algorithm is developed by students and researchers associated with the [Center for Medical Image Science and Visualization](http://www.liu.se/cmiv?l=en) (CMIV) of the [Linköping University](http://www.liu.se/?l=en).

**Aim:** The toolkit is used to estimate the amount of scatter in cone beam computed tomography and planar radiography.

**Methods:** Photons with a given angle-energy distribution are emitted from the x-ray tube approximated by a point source, transported through a phantom, and their contribution to the energy imparted per unit surface area of each detector element is scored. Alternatively, the scored quantity may be the fluence, energy fluence, plane fluence, plane energy fluence, or air kerma in the center of each detector element. Phantoms are constructed from homogeneous solids or voxel arrays via overlapping. Implemented photon interactions (photoelectric effect, coherent scattering, and incoherent scattering) are restricted to the energy range from 10 to 200 keV. Variance reduction techniques include the collision density estimator and survival biasing combined with the Russian roulette.

**Status:** Initial import to Google Code. The code is unusable at this stage.

**Documentation:**
  * [User Guide](https://docs.google.com/document/d/1VOVA_s7RSAy7dxFca0yXNOhSM1obJ1-xx5BcIloM8Gk/edit)