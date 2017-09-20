Adding packages is easy when they have a simulate function that allows simulating new data from a fitted model, see e.g. https://www.rdocumentation.org/packages/lme4/versions/1.1-13/topics/simulate.merMod

If such a function is not available, I'm happy to code it if time permits, but for maintenance and compatibility reasons it makes much more sense to have it with the package of origin and not in DHARMa. I might host the function temporarily until the package provider has added it. 

In the meantime: if you are confident that you can write the simulate function yourself (this probably involves using the predict function and adding the random distribution, plus potentially drawing new data for the random effects), you can use the createDHARMa function to read in simulations from your function into DHARMa

