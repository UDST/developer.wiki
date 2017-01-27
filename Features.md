Brainstorming about new features, their feasibility, possible design ideas.

# General refactoring

### Backward compatibility
* With existing `SqftProFormaConfig` inputs?  
* With existing interface with the `developer` module? (Output table of `SqftProForma.lookup()`, often referred to as "feasibility", is input for `developer.pick()`)


# Multi-period analysis

From [Discourse](http://discussion.urbansim.com/t/real-estate-pro-forma-model/18):

> Unlike the current spot pro forma, it will be multi-period in its design, enabling larger projects to be scheduled over multiple periods, and incorporating time-dependent costs and revenue expectations to be reflected in the ROI calculations, which will more appropriately reflect the risk - reward profile of large projects.

There are a few separate features here:

### Time-sensitive pro forma analysis
The current implementation ("spot" pro forma) doesn't take time into account at all (e.g. NPV calculations, consideration of construction time, etc.). Changing this will take actually changing the numpy code in the SqFtProForma methods.

### Development of sub-projects
The current implementation makes developments happen instantaneously, regardless of whether it's a single family house or a huge development. We'll need to figure out a way to allow for larger projects to be built in phases and re-evaluated over time. I think this feature can be added more or less on top of what we already have; we can create a new process to that manage these events over time in the simulation. 

