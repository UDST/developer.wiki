# Background Reading

* [Official Documentation](http://udst.github.io/urbansim/developer/index.html): definitely read through this in detail. It'll tell you exactly what the models do.
* [Adventures in CRE](https://www.adventuresincre.com/): skim some of the materials here. Helpful to check out some of the spreadsheets to see how pro forma analysis is typically done. 
* Other resources on #proforma Slack channel

# Code exploration

The easiest way to run a full parcel urbansim model is to clone the [sanfran_urbansim](https://github.com/UDST/sanfran_urbansim) repository, since it includes all of the data in the repo. This is a simplified, working-out-of-the-box implementation of an Urbansim parcel model. It may be a little outdated at this point, but is an easy way to get up and running. 

To avoid some annoying errors, make sure you `pip install orca` and make sure you're on numpy >1.8 and <1.12

## Workflow

* To get use out of an urbansim model, you would typically want to estimate coefficients using the steps in [`Estimation.ipynb`](https://github.com/UDST/sanfran_urbansim/blob/master/Estimation.ipynb), then run a simulation using those settings, using steps in [`Simulation.ipynb`](https://github.com/UDST/sanfran_urbansim/blob/master/Simulation.ipynb). 
* The Orca steps in the [simulation notebook](https://github.com/UDST/sanfran_urbansim/blob/master/Simulation.ipynb) that you want to pay attention to are "feasibility", "residential_developer", and "nonresidential_developer".
* These steps are defined in [`models.py`](https://github.com/UDST/sanfran_urbansim/blob/master/models.py), which calls functions in [`utils.py`](https://github.com/UDST/sanfran_urbansim/blob/master/utils.py). 
* The [`run_feasibility`](https://github.com/UDST/sanfran_urbansim/blob/master/utils.py#L239) function is the interface to the core SqftProForma code, and returns a dataframe that is fed into [`run_developer`](https://github.com/UDST/sanfran_urbansim/blob/master/utils.py#L288), which is similarly the interface to the Developer model. 

## Exploring the code

I recommend following the full workflow above step-by-step in one of two ways:
* Create a new jupyter notebook, run all of the steps from `Simulation.ipynb` until `feasibility`, then copy code from the core `SqftProForma` and `Developer` models. I can send my notebooks for this. 
* Copy the code from the simulation notebook into a Python script, then set a breakpoint on the `feasibility` step and step through using the PyCharm debugger (which allows you to view DataFrames). 

## Latest changes

Now check out recent changes:

* Major updates to how configurations are handled in the Pro Forma module ([PR here](https://github.com/urbansim/developer/pull/23)). 
* Changes to the `urbansim_parcel` model ([PR here](https://github.com/urbansim/urbansim_parcels/pull/1), pay more attention to the second part that has to do with pro forma)
* More updates to the pro forma model, based on the above bullet ([PR](https://github.com/urbansim/developer/pull/24))

## Agenda for February 10

* Intro, initial questions
* Review of roadmap
* Review of GitHub project/issue workflow
* Review of issues
* Questions?