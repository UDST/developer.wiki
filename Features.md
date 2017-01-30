Planning for features. Iterative document. Currently in brainstorming phase.

# General refactoring

### Backward compatibility
* With existing `SqftProFormaConfig` inputs?  
* With existing interface with the `developer` module? (Output table of `SqftProForma.lookup()`, often referred to as "feasibility", is input for `developer.pick()`)

We need to make a decision about backward compatibility in general; I think it is strongly preferable to make new versions of the pro forma and developer modules compatible with previous setups so as to allow old models to work in the same way. 

* **Story**: UrbanSim models using the previous version of the developer and pro forma models should continue to run successfully.

# Multi-period analysis

From [Discourse](http://discussion.urbansim.com/t/real-estate-pro-forma-model/18):

> Unlike the current spot pro forma, it will be multi-period in its design, enabling larger projects to be scheduled over multiple periods, and incorporating time-dependent costs and revenue expectations to be reflected in the ROI calculations, which will more appropriately reflect the risk - reward profile of large projects.

There are a few separate features here:

### Development of sub-projects
The current implementation makes developments happen instantaneously, regardless of whether it's a single family house or a huge development. We'll need to figure out a way to allow for larger projects to be built in phases and re-evaluated over time. I think this feature can be added more or less on top of the `developer` module; we can create a new process to that manage these events over time in the simulation. 

* **Story**: It should be possible for development projects to be split into sub-projects that are developed on distinct timetables.
* **Story**: It should be possible for development projects to be developed across multiple years.
* **Story**: It should be possible to evaluate development projects with timetables longer than one year with a new pro forma analysis in each year. 

### Discounted cash flow analysis
The current implementation ("spot" pro forma) doesn't take cash flow over time into account. It calculates cost, revenue, profit for various possible configurations at a certain moment in time. Changing this involves changes/additions to the numpy code in the SqFtProForma methods. I'm not sure if this kind of "multi-periodicity" is what we had in mind. If we want to move in the direction of a more stand-alone pro forma API, this is probably a must-have feature as the current calculations are heavily simplified with regards to time.

* **Story**: Feasibility table from pro forma model should, given certain assumptions/parameters (e.g. holding period), return an internal rate of return (IRR), or net present value (NPV) given a certain discount rate.




