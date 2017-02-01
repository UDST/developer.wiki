# Questions to answer
* Backward compatibility: 
    * No particular need for old models to be able to run identically with the new pro forma API
* How to organize development between 'model-side' code (e.g. `urbansim_defaults`) and core code?
    * I will create a repo for the core code, and a version of `urbansim_defaults` that works with the new code.

# Debrief

* It's too difficult at this point to get into the code details and talk about what needs to change
* At this point we just need to:
    * Make some high level decisions about what we want to accomplish, such as:
        * Are we open to changing the API?
        * Are we rewriting or just refactoring the code?
    * Try to sequence the work in a way that will lead to the best outcomes (avoid development that precludes addition of later features, start with most important features, try to get major core functionalities back up-and-running quickly

# Conclusions

* We should start at a more usable API and go from there
* We should create two repositories: one for the core code, one as a modified version of `urbansim_defaults` that uses the new pro forma model
* We should make the API consistent with other urbansim models (regressions and LCMs)
* We should write specific user stories to clarify exactly what we want to improve over the last version


