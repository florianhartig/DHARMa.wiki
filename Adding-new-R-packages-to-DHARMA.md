Adding packages is easy when they have a simulate function that allows simulating new data from a fitted model (see more on that [here](https://github.com/florianhartig/DHARMa/wiki/Utility-and-requirements-for-a-simulate-function))

If such a function is not available, I might code one in exceptional cases, but for maintenance and compatibility reasons I have decided to keep this type of activity to a minimum within DHARMa. Thus, to add new packages, there are two ways / ideas 

1. **Ask the maintainers** of the respective regression package to create a simulate function - once this is available, I can immediately add the package to DHARMa

2. **Code an external simulate function:** as an interim solution, you can write the simulate function yourself. For a special case, this shouldn't be particularly difficult - it will probably involve using the predict function and adding the random distribution, plus potentially drawing new data for the random effects. Once you have this function, you can either simulate data by hand and then use the createDHARMa function to read in simulations from your function into DHARMa, or, even better, if you add the function as an S3 function locally (by coding it as myClass.simulate(), you should be able to use it directly in DHARMa). Also, in the recent BES hackathon, we have started a [simulate package](https://github.com/TheoreticalEcology/simulate) with the goal to provide a general simulate function, together with interfaces to the various regression packages that don't provide such a function. If you're interested to contribute to this project, get in touch. 



