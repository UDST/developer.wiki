# Background Reading

* [Official Documentation](http://udst.github.io/urbansim/developer/index.html)
* [Adventures in CRE](https://www.adventuresincre.com/)
* Other resources on #proforma Slack channel

# Code exploration

The easiest way to run a full parcel urbansim model is to clone the [sanfran_urbansim](https://github.com/UDST/sanfran_urbansim) repository, since it includes all of the data in the repo. This is a simplified, working-out-of-the-box implementation of an Urbansim parcel model. It may be a little outdated at this point, but is an easy way to get up and running. 

## Workflow

* To get use out of an urbansim model, you would typically want to estimate coefficients using the steps in `Estimation.ipynb`, then run a simulation using those settings, using steps in `Simulation.ipynb`. 
* The Orca steps in the [simulation notebook](https://github.com/UDST/sanfran_urbansim/blob/master/Simulation.ipynb) that you want to pay attention to are "feasibility", "residential_developer", and "nonresidential_developer".
* These steps are defined in [`models.py`](https://github.com/UDST/sanfran_urbansim/blob/master/models.py), which calls functions in [`utils.py`](https://github.com/UDST/sanfran_urbansim/blob/master/utils.py). 
* The [`run_feasibility`](https://github.com/UDST/sanfran_urbansim/blob/master/utils.py#L239) function is the interface to the core SqftProForma code, and [`run_developer`](https://github.com/UDST/sanfran_urbansim/blob/master/utils.py#L288) is similarly the interface to the Developer model. 
