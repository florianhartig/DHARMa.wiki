I receive a lot of [request for supporting further R packages with DHARMa](https://github.com/florianhartig/DHARMa/labels/packageSupport), so here a few general comments regarding this topic:

Adding new packages is easy when those package have a simulate function that allows simulating new data from a fitted model (more explanations on utility and requirements of a simulate function [here](https://github.com/florianhartig/DHARMa/wiki/Utility-and-requirements-for-a-simulate-function))

If such a function is not available, I might code one in exceptional cases, but generally, I have decided to keep this type of activity to a minimum within DHARMa. The reason is that, as explained [here](https://github.com/florianhartig/DHARMa/wiki/Utility-and-requirements-for-a-simulate-function), a simulate has very broad applications, and is tightly connected to model code, so in terms of import, visibility, package development and maintenance, such a function is much better placed in the respective package than in DHARMa. 

Thus, to add new packages to DHARMa, there are currently two ways / ideas 

1. **Ask the maintainers** of the respective regression package to create a general simulate function, or create one yourself and make a pull request - once this is available, I can immediately add the package to DHARMa

2. **Code a custom (non-general) simulate function:** as an interim solution, you can write a custom simulate function for the specific model you are working with. For a specific case, this shouldn't be particularly difficult - it will usually involve using the predict function and adding the random distribution, plus potentially drawing new data for the random effects or other hierarchical levels. Technically, you can either write a function to simulate data by hand and then use the createDHARMa function to read in simulations from your function into DHARMa, or code this as a local S3 function(i.e. as in myClass.simulate()). The latter is more convenient and allows you to use a wider range of options, but maybe requires a bit more testing. I will provide an example of this in the future.  

3. **Create a new simulate package** Generally, I have to say that it makes much more sense to me to add simulate functions to the respective packages. That being said, on an recent R hackathon, we have started toying around with the idea of a [simulate package](https://github.com/TheoreticalEcology/simulate) with the goal to provide a general simulate function, together with interfaces to the various regression packages that don't provide such a function. If you're interested to contribute to this project, get in touch. I can't say when and if this will be operational.  



