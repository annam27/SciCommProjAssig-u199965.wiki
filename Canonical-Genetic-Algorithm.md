Finally, define a function that runs the canonical genetic algorithm using the individual class to define the individuals and the assign_fitness, select, mate, mutate functions. It aims to pass the best individual of each generation always to the next.
This final function also plots the average and maximum fitness at each generation, you can see the Figure Results at [Figure Results] ()
Here is an example of how the function must be called, considering all the hyperparameters needed: 
```
result=algoritmo_genetico(x,yi, p_mut=0.4, sigma=0.3,ngenes =2, genotype = [], boundslow = [-5,-5], boundshigh = [5,5], fitness = 0, n=0.6)

```
* What does it return?

It returns the last generation, which contains all the solutions that have been through the mating, mutating,... Therefore, we should observe that from the last generation, the best individual should have the parameters a and b that more ressemble the original ones, minimizing the error. 