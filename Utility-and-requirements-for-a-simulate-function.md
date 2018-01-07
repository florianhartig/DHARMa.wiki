Florian Hartig

_**Synopsis:** this short text explains properties and benefits of implementing a simulate function for regression packages_

## What is a simulate function

A simulate function allows creating new data based on the assumptions and parameters of a fitted statistical model

## What are the benefits of providing a simulate functions 

In my view, a simulate function is a very useful extension of any advanced regression package, as it allows to perform a number of essential tasks for technical validation, statistical validation, and non-parametric methods such as, among others,

* Technical validation / unit tests
* Power analysis
* Analysis of bias or coverage
* Calculations of CIs via parametric bootstrap
* Simulated residuals implemented in DHARMa

## What are the technical requirements of a simulate function

The following is what I think would be sensible implementation guidelines

* Signature and output format should conform to the existing implementations in glm and lme4, which is simulate(fittedModel, nsim, ...)
* ... should ideally allow changing the conditioning of the data creation on all hierarchical levels of the model, which includes being able to condition on the REs, as well as possibly on things like zero-inflation etc.

## How and where to implement the function 

I think ideally simulate should be implemented in the regression packages, as only this ensures that it will be up to date with any changes to the regression models. 

Nevertheless, in the absence of a simulate option for many packages, it may be useful to have an interim solution. We have started such a solution in https://github.com/TheoreticalEcology/simulate



