# Agenda
* Input data - do we need to get back into thinking about RSMeans, cost data. Currently in SqftProFormaConfig object.
* Pro Forma module
* Developer module
* urbansim_default model(s)

# Questions to answer
* Backward compatibility
* How to organize development? There are two existing repositories involved:
    * `urbansim` (contains actual `SqftProForma` and `Developer` classes with methods that do the calculations)
    * `urbansim_defaults` (contains helper functions that iterate through forms and parking configurations, and interface with registered data in Orca)