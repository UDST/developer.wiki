# Feedback from the email

Things generally sound good. 
* Development pipeline
    * what drives this pipeline request is that we have a dataset of known developments. They recieve development plans from all cities and digitize the polygon onto parcels and assign to polygon (# units, type of units, if there's a known start date). 
    * everything from projects that are guaranteed to start this year, to projects that might never happen
    * for us, this provides us a set of developments that we can choose from that are likely candidates
    * we also do general planned development, that go according to zoning or general planned densities. 
    * we use this to inform or prioritize projects that can absorb some demand

* We have implemented this in a hacky way. We're definitely not looking to follow that path exactly. We want to coordinate in innovation on this.
* Massive projects (30K units); don't want to develop this in one year. But also don't want development to be so spotty.
* **they'll share development projects database**. The planners know what's going on in local cities with developments, so they'll point at a specific project and see results in the model. Helps us interact and frame with local planners. We're not necessarily wanting to do what we've done in the past. 
* Looking for some sort of cap on the number of units that can be built in a single year in an area. (**we'll need to add to configuration options**)
* Part of the problem with the code right now, is that it became an approach to controlled development, so we can say your capacity in certain years in 50% or 0%, so it's very specific hardcoded switches. That's part of the reason why we're hesitant to give the code out. 

* Engineering
   * Separation of pro forma and development will stay the same
   * We wrote our own developer model - mimicked that structure. It's something we're comfortable with. 
   * Impact costs and distance to infrastructure

* Is monte carlo simulation something we'd add to an exploratory step? (**yes probably...that's something we'll need to consider**)
* Need to run pro forma model many times for each form to get price model? Dependent variable would be rent/sqft for whatever type we're talking about. 
* would like to see price per unit option. We have standard assessed prices on improvements, and separate set of data that represent real estate transactions, that we would like to be using. These are unit sales as opposed to rent. It sounds like we would need to convert to prices? (Yes - other implementations do that).

* Price model - either you guys do it for us, or collaboration. Up to us. 

* tradeoffs - we're happy to test, or provide data/input. Happy to be a resource for you guys. We don't get a ton of calls for affordable housing at the moment. there's not a lot of that kind of talk happening, really. 

* Multipliers on price function - is this something that will be available?

* **conor to send zoning table schema**

# Questions for MAG
What do they mean by price/rent models?



# Question for Conor

What is the AZ smart part of the contract? Who's working on that and when?

# Agenda
* Give an overview of our plan for developing pro forma model
* Hear any feedback from you

# Overview of pro forma development
* Rewrite of the pro forma and developer models in urbansim
* Planning to generate a new interface (not compatible with previous models); should be more consistent with other models
* We will also develop modified `urbansim_defaults` to be compatible with new pro forma model
* Key features include the development pipeline (as requested), also other improvements
* Will release publicly in phases (*is this true?*)
* What's your preferred method for regular communication around new releases?
* Plan to be wrapped up by end of April

# Questions to ask
* In their [request](https://github.com/urbansim/developer/issues/4) for pipeline feature, what kinds of controls would be most useful?
* Can we get your data/model?