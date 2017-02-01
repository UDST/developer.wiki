# Questions to answer
* Backward compatibility: 
    * No particular need for old models to be able to run identically with the new pro forma API
* How to organize development between 'model-side' code (e.g. `urbansim_defaults`) and core code?
    * I will create a repo for the core code, and a version of `urbansim_defaults` that works with the new code.

# Approach to the project

* This is a major refactoring project, without the need to keep backward compatibility
* Not quite a *rewrite* because we'll probably keep much of the existing code/logic
* Need to think about what is the most helpful API going forward


