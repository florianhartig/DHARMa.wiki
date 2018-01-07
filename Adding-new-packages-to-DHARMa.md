Adding packages is easy when they have a function that allows simulating new data from a fitted model, see e.g. simulate for https://www.rdocumentation.org/packages/lme4/versions/1.1-13/topics/simulate.merMod

If such a function is not available, I'm happy to code it if time permits, but overall, I have decided for maintenance and compatibility reasons to keep this type of activity to a minimum within DHARMa. Thus, to add new packages, there are two ways / ideas 

1. As the maintainers of the respective regression package to create a simulate function

2. In the recent BES hackathon, we have started a simulate package https://github.com/TheoreticalEcology/simulate with the goal to provide a general simulate function, together with interfaces to the various regression packages that don't provide this option yet. If you're interested to contribute to this project, get in touch. 

As an interim solution, you can write the simulate function yourself. For a special case, this shouldn't be particularly difficult - it will probably involve using the predict function and adding the random distribution, plus potentially drawing new data for the random effects. If you have written a function, you can use the createDHARMa function to read in simulations from your function into DHARMa. 

