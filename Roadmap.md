## Planning Phase - Week of January 30
1. Contact interested clients (MAG and SEMCOG) and ask for desired features, implementation, and test data (**done**)
2. [Brainstorming]() and [prioritization]() (**done**)
3. Complete draft roadmap (that's this document) (**done**)
6. Get signoff from team, Paul (**Thursday**)
7. Kickoff meeting with MAG to discuss the plan (**Friday**)

## Proposal for high-level design
1. We should not attempt to make the developer model backward compatible
    * Models have been written around the current API, which is not ideal
    * We will need to discuss the best way to roll out the new version (migration help?)
2. We should make the API consistent with other urbansim models (e.g. regression and location choice models)
    * Those models have a nice structure and are well engineered
    * Consistency is helpful to modeling process
3. We will need to build out an `urbansim_parcel` repo as an updated version of `urbansim_defaults` using the new developer model

## Out of scope for April timeline
* "Detailed" pro forma (deeper site-level analysis)
* 3D visualization
* Block and zone model versions

## Development Schedule
Issues are tagged with [milestones](https://github.com/urbansim/developer/milestones) to organize releases.

### Set up new API (*Complete*)
* Deadline: February 10
* Specify new API for pro forma and developer models
* [Issues](https://github.com/urbansim/developer/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3A%22Project%3A%20New%20Interface%22%20)

### New implementation of existing features complete
* Deadline: March 10
* Restore existing functionality in new implementation
* [Issues](https://github.com/urbansim/developer/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3A%22Project%3A%20Existing%20Features%22%20)

### Development pipeline
* Deadline: April 7
* This release includes features related to a development pipeline, phased development, and subdivision of large parcels. 
* [Issues](https://github.com/urbansim/developer/issues?utf8=%E2%9C%93&q=is%3Aissue%20label%3A%22Project%3A%20Development%20Pipeline%22%20)

### Core improvements to pro forma model
* Deadline: April 7
* Includes monte carlo simulation, cash flow implementation, and improved search over feasible configurations.
* [Issues](https://github.com/urbansim/developer/issues?q=is%3Aissue+label%3A%22Project%3A+Core+Pro+Forma%22)

### First UDST release
* *Deadline: April 7*

### Implement remaining features
* Deadline: April 21
* Includes tradeoff analysis and market analysis
* [Issues](https://github.com/urbansim/developer/issues?q=is%3Aopen+is%3Aissue+milestone%3Av0.4.0)

## Some strategic decisions:
* Ok to break backward compatibility with `urbansim` (breaking backward compatibility)
* Develop as a separate, stand-alone package