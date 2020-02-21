HyperMapper currently supports two different optimization methods: **Bayesian Optimization with Random Scalarizations** and **Local Search**. The optimization method used is defined by the ```optimization_method``` field in the [json file](https://github.com/luinardi/hypermapper/wiki/HyperMapper-Json-Parameters-File). By default, HyperMapper will use Bayesian Optimization (internally called "random scalarizations"):

* **optimization_method**: ["random_scalarizations", "local_search"]["random_scalarizations"].   
Which method HyperMapper should use for optimization. For now, "local_search" supports only single-objective optimization. "pareto_based_active_learning" supports two-objective optimization only. "random_scalarizations" support any number of objectives.
  Example: 
  ```bash
  "optimization_method": "random_scalarizations"
  ```

The interface for both optimization methods is identical, simply changing the ```optimization_method``` will change the method used by HyperMapper. However, each method has additional optional hyperparameters that can be tuned using the json scenario file. The key hyperparameters of each optimization method are outlined below, a full description of all hyperparameters can be found [here](https://github.com/luinardi/hypermapper/wiki/HyperMapper-Json-Parameters-File).

## Bayesian Optimization with Random Scalarizations

The default optimization method of HyperMapper. Bayesian Optimization is recommended when the goal is to minimize the black-box function with the least number of function evaluations.

* **acquisition_function**: ["UCB", "TS", "EI"]["EI"].   
The acquisition function that used during the Bayesian Optimization loop.
  Example: 
  ```bash
  "acquisition_function": "EI"
  ```

* **scalarization_method**: ["linear", "tchebyshev", "modified_tchebyshev"]["tchebyshev"].   
The scalarization method used for scalarizing objectives in a multi-objective setting. Linear and modified_tchebyshev are implemented as presented by [Paria et al.](https://arxiv.org/pdf/1805.12168.pdf), while tchebyshev is implemented as presented by [Knowles](https://www.cs.bham.ac.uk/~jdk/parego/ParEGO-TR3.pdf).
  Example: 
  ```bash
  "scalarization_method": "tchebyshev"
  ```

It is also possible to tell HyperMapper to focus its search on a specific portion of the Pareto front when in a multi-objective setting. See [this example](https://github.com/luinardi/hypermapper/wiki/Bounding-the-Multi%E2%80%90objective-Branin-Function) for details. Note that this feature is still under development.

## Local Search

Local search is a lightweight optimization method. Local search is recommended when the black-box function is cheap to evaluate.

* **local_search_starting_points**: [integer][10].   
Number of starting points for the multi-start local search. Used by the "local_search" and "random_scalarizations" optimizers.
  Example: 
  ```bash
  "local_search_starting_points": 10
  ```

* **local_search_random_points**: [integer][10000].   
Number of random points sampled for the multi-start local search.
  Example: 
  ```bash
  "local_search_starting_points": 5000
  ```

* **local_search_evaluation_limit**: [integer][-1][][-1].   
the maximum number of function evaluations the local search can perform. If -1, the number of function evaluations will not be limited.
  Example: 
  ```bash
  "local_search_evaluation_limit": 5000
  ```

* **scalarization_method**: ["linear", "tchebyshev", "modified_tchebyshev"]["tchebyshev"].   
The scalarization method used for scalarizing objectives in a multi-objective setting. Linear and modified_tchebyshev are implemented as presented by [Paria et al.](https://arxiv.org/pdf/1805.12168.pdf), while tchebyshev is implemented as presented by [Knowles](https://www.cs.bham.ac.uk/~jdk/parego/ParEGO-TR3.pdf).
  Example: 
  ```bash
  "scalarization_method": "tchebyshev"
  ```

* **local_search_scalarization_weights**: [array][float][1].   
weights to use in the scalarization of the optimization objectives. Must match the number of objectives. The sum of the weights should be 1, if it is not, HyperMapper will normalize them to 1.
  Example: 
  ```bash
  "local_search_evaluation_limit": [0.3, 0.7]
  ```


**Note:** HyperMapper uses local search internally to optimize the acquisition function of the bayesian optimization method. Changing the values for these hyperparameters will also impact the bayesian optimization method. Higher values for these hyperparameters will lead to better results, but longer optimization time.