When using Bayesian Optimization, HyperMapper always starts its optimization with a Design of Experiment (DoE) phase. In the DoE phase, HyperMapper selects a number of samples to evaluate in order to initialize its models, before starting the bayesian optimization loop. How HyperMapper chooses the points to explore during DoE depends on the type of DoE used. Currently, HyperMapper supports four different DoE methods: **Random Sampling**, **Standard Latin Hypercube**, **K Latin Hypercube**, and **Grid Search**. The DoE method used and the number of samples drawn during the DoE phase are controlled by the ```design_of_experiment``` field in the [json file](https://github.com/luinardi/hypermapper/wiki/HyperMapper-Json-Parameters-File):

* **design_of_experiment**: [object].   
Before starting the optimization phase, HyperMapper samples the space using one method between random, standard latin hypercube and [k latin hypercube](https://cfwebprod.sandia.gov/cfdocs/CompResearch/docs/MixedSurrSAND2012-0491.pdf). The type of sampling and how many times it samples the space is declared here. 
  * **doe_type**: ["random sampling"|"standard latin hypercube"|"k latin hypercube"]["grid_search"]. 
Type of warmup sampling.    
  Example: 
    ```bash
    "doe_type": "standard latin hypercube"
    ```
  * **number_of_samples**: [integer][10] 
  Number of samples used to warmup the active learning phase.    
  Example: 
    ```bash
    "number_of_samples": 100
    ```

  Ensemble example: 
  ```bash
  "design_of_experiment": {
      "doe_type": "random sampling",
      "number_of_samples": 1000
    }
  ```

## Grid Search DoE

The grid search DoE has a different behavior compared to the other design of experiment methods. First, the grid search can only be used as a standalone method of exploring the input parameter space. If grid search is used as design of experiment, HyperMapper will automatically set the number of bayesian optimization iterations to 0. Second, grid search always explores all of the possible parameter combinations in the search space, ignoring the ```number_of_samples``` field in the ```design_of_experiment``` object. Note that this can lead to a very large number of function evaluations, depending on the size of the parameter space.

**Note.** For real parameters, grid search will discretize the parameter range into 10 equally spaced values. If a different discretization is preferred, we recommend encoding the real parameter as an ordinal or categorical parameter instead.


