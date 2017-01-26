This is the draft plan for developing a revised version of the current UrbanSim pro forma and developer modules. 

# Running List of Questions
- What's our relationship to Fletcher and his PyForma work on this? Can I ask him questions and/or ask for advice on refactoring? Is PyForma something we can borrow ideas from? 
- Who else will be involved in this project? Specifically, I could use help on:
    - Urbansim integration/data side support (one of Conor, Sam, Eddie)
    - Client coordination (I think Conor is on this)
    - General engineering support (for code review and help with design, possibly Argentina team)
- Need to discuss:
    - Releases and versioning scheme
    - Proper setup for an open source python package

# Features
Paul's [writeup of desired features](http://discussion.urbansim.com/t/real-estate-pro-forma-model/18) in the Discourse forum is a good starting place. Key features, in rough order of priority:

- Refactoring/reengineering
- Multi-period analysis
- Reevaluation in subsequent years (enabling projects to be put on hold or cancelled if the market conditions for a project have deteriorated)
- Methods to speed up the search over feasible project configurations, and make this search 'smarter'
- Uncertainty analysis using Monte Carlo Simulation to provide a distribution of results
- Market analysis to reflect initial phases of assessment of market feasibility within local market areas 
- Capacity to evaluate trade-offs such as increasing density bonuses to offset inclusionary zoning requirements and their effect on project feasibility.
- Different levels of detail for site-level detailed analysis, to master-planning scale, to full citywide and regional scale analysis.
- 3D design and visualization of site-level projects, once the regional and citywide scale version is completed.
- Make the improved pro forma model usable in a more simplified way in the block and zone versions of UrbanSim for users who are not using a parcel version

# Key Clients
- We have a consulting contract with MAG (Phoenix) to complete this work.
- SEMCOG (Detroit) is also interested in improvements to this functionality. 

# Initial thoughts
- It will be much easier to refactor and reorganize the existing code than to rewrite it. Thus, early steps will be to see whether planned features, particularly multiperiod evaluation and development, are compatible with the current functionality, now or after refactoring. 
- Need to decide what is/is not in the scope of this initial project (what we're releasing by the end of April). 3D visualization at the site level, for instance, is probably not in this scope. 

# Roadmap

## Week 1 (beginning January 30)
#### Activities
* Internal discussions: refactoring vs. rewriting, architectural decisions
* Get or create test data for new features (e.g. a multi-period development)
* Contact interested clients (MAG and SEMCOG) and ask for:
    * Desired features and prioritization
    * Their implementation, if applicable
    * Test data, if applicable

#### Features
* No new features

#### Deliverables
* Decision on extent of refactoring vs. rewriting
* High-level architectural decisions
* Prioritization of features
* Revised roadmap

## Week 2 (beginning February 6)
#### Activities
* Set up UDST repo, versioning/release scheme
* General refactoring
* Review test coverage and add tests as needed
* Ensure backward compatibility

#### Features
* No new features

#### Deliverables
* No deliverables

## Week 3 (beginning February 13)
*Paul Sohn on vacation*

## Week 4 (beginning February 20)
*Paul Sohn on vacation*

## Week 5 (beginning February 27)
#### Activities
* General refactoring

#### Features
* No new features

#### Deliverables
* Release: refactored modules with no added features

## Week 6 (beginning March 6)
#### Features
* Multiperiod development
* Multiperiod evaluation

## Week 7 (beginning March 13)
#### Features
* Multiperiod development
* Multiperiod evaluation

#### Deliverables
* Release: Multiperiod development and evaluation

## Week 8 (beginning March 20)
#### Features
* Improved search over feasible project configurations
* Uncertainty analysis

## Week 9 (beginning March 27)
#### Features
* Market analysis
* Trade-off analysis

#### Deliverables
* Release

## Week 10 (beginning April 3)
#### Features
* Other features! (To discuss)

## Week 11 (beginning April 10)

## Week 12 (beginning April 17)

## Week 13 (beginning April 24)
#### Deliverables
* Final release