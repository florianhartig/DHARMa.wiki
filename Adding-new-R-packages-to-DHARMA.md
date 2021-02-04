I receive a lot of [request for supporting further R packages with DHARMa](https://github.com/florianhartig/DHARMa/labels/packageSupport), so here a few general technical comments regarding this topic:

First of all, if you have an unsupported model, there are two options to create DHARMa residuals

1. Simulate new data from a fitted model by hand, and use the createDHARMa function to read those simulations into DHARMa 
2. Making your package compatible with DHARMa

Option 2 obviously is more complicated, so I would encourage first trying out 1, which only requires the ability to simulate from a fitted model. I give mode details below. Either way, a minimum requirement is that you can simulate from your fitted model. 

# Simulating new data and reading this into DHARMa

A simulate function allows creating new data based on the assumptions and parameters of a fitted statistical model, as in:

```
fit <- glm(...)
newData <- simulate(fit)
```
A simulate function is a very useful extension of any advanced regression package, as it allows to perform a number of essential tasks for technical validation, statistical validation, and non-parametric methods such as, among others,

* Technical validation / unit tests
* Power analysis
* Analysis of bias or coverage
* Calculations of CIs via parametric bootstrap
* Simulated residuals implemented in DHARMa

If your model / package already implements a simulate function, you can skip the rest of this section, and go on to the next sections. If a simulate function is not available, the best option would be to **Ask the maintainers** of the respective regression package to create a simulate function, or create one yourself and make a pull request. 

Note for developers: 

* I recommend thats signature and output format should conform to the existing implementations in glm and lme4, which is simulate(fittedModel, nsim, ...)
* ... should ideally allow changing the conditioning of the data creation on all hierarchical levels of the model, which includes being able to condition on the REs, as well as possibly on things like zero-inflation etc.

If a simulate function is not available, you could still take out the parameters of the fitted model, and simulate new data according to these parameters. Here an example for a poisson glm:

```
testData = createData(sampleSize = 50, randomEffectVariance = 0)
fittedModel <- glm(observedResponse ~ Environment1, data = testData, family = "poisson")

# in DHARMA, using the simulate.glm function of glm 
sims = simulateResiduals(fittedModel)
plot(sims, quantreg = FALSE)

# Doing the same with a handcode simulate function. 
# of course this code will only work with a 1-par glm model
simulateMyfit <- function(n=10, fittedModel){
  int = coef(fittedModel)[1]
  slo = coef(fittedModel)[2]
  pred = exp(int + slo * testData$Environment1)
  predSim = replicate(n, rpois(length(pred), pred))
  return(predSim)
}

sims = simulateMyfit(250, fittedModel)

dharmaRes <- createDHARMa(simulatedResponse = sims, observedResponse = testData$observedResponse, fittedPredictedResponse = predict(fittedModel, type = "response"), integer = T)
plot(dharmaRes)
```
Another example [here](https://aosmith.rbind.io/2017/12/21/using-dharma-for-residual-checks-of-unsupported-models/#disqus_thread) 

Once you have an option to simulate, you can always read in the simulations via createDHARMa, which allows using most options of the DHARMa package. 

# Integrating a package with DHARMa

Creating simulations by hand is somewhat inconvenient, and doesn't allow using all the options of the DHARMa package. An even better solution would be to add support for the respective package in DHARMa, which allows using the simulateResiduals() function. 

To allow this, note that DHARMa interacts with packages through a number of wrapper functions which are in the file [compatibility.R](https://github.com/florianhartig/DHARMa/blob/master/DHARMa/R/compatibility.R). You can see in this files which functions have to be defined. For each wrapper, there is a default function, which essentially assumes that S3 model functions work as for glm / lme4. If your model is currently unsupported, DHARMa will fall back on this functions, which may or may not work. 

For developers: the ideal workflow for me would be that you create a (tested) pull request with all the necessary wrapper functions, which would allow me to integrate your package seamlessly into DHARMa. 











