From email January 30, 2017:

### Static housing market and insufficient housing supply

Real estate market in Southeast Michigan is still recovering from the economic downturn years ago. Housing prices per square foot in certain communities are lower than sqft construction costs. That means no development potential in those places. And this situation goes on during the entire forecast simulation since proforma takes existing housing prices without future projection of market changes. According to our simulation based on existing data, at the end of forecast, the whole region will be short of 2/3 of new housing supply. However, from the observation of current housing market and building permits, we could see the development activities in the region actually go up. And very likely some communities underwater today will gain their feet in housing development in the future. Therefore, it would be much better to allow future update/projection of housing market conditions. One solution we are considering right now is to tie housing prices to REMI projected per capita income so the future housing prices are dynamically updated with income growth. As previous real estate researches shows, income level and housing prices goes hand-in-hand.

### Random building type assignment

Exiting proforma model assigns new development with random building types. For example, for residential development, SF, MF and Condo buildings are randomly assigned to the new constructed buildings. This could cause some problem in later stage of model run if building types are used in the household allocation or other process. Therefore, it would be preferable to have some logical way to assign building types instead of random. At this stage we are not quite sure what the best practice to assign building types and if it is a problem to assign building types based purely on new building characteristics.

### Large project development in single year

Right now, proforma model finishes all development projects, regardless project size, in single year. For large real estate projects, single year development is unlikely and in the model, dramatic change in supply will lead to volatility changes of local households counts. In Urbansim 1, we have velocity function to allow development spread over several years. We could use similar process in UrbanSim 2. We do realize some complicated issues have to be addressed in this process, such as how to properly evaluate the profits in multiple-year projects and how to balance the vacancy rates in particular year, etc.

### Mixed-used zoning for single use project

What are expected mixed-use projects in mixed-use zoning? Our tests shows single use building could go into mix-use parcel if its types matches one of the  allowable mixed-use types. Shouldn’t only matching mixed-use buildings be developed in this case? Or there are other logic for mixed-use development? It is worth examining the code and thinking through the logic so the development happens according to master plan.