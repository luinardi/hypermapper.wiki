HyperMapper currently supports two different optimization methods: **Bayesian Optimization with Random Scalarizations** and **Local Search**. The optimization method used is defined by the ```optimization_method``` field in the [json file](https://github.com/luinardi/hypermapper/wiki/HyperMapper-Json-Parameters-File). By default, HyperMapper will use Bayesian Optimization (internally called "random scalarizations"):

  ```bash
  "optimization_method": "random_scalarizations"
  ```

To use local search instead, add to the json scenario file:
  ```bash
  "optimization_method": "local_search"
  ```

The interface for both optimization methods is identical, simply change the ```optimization_method``` field to change the optimization method used by HyperMapper. However, each method has additional optional hyperparameters that can be tuned using the json scenario file. The key hyperparameters of each optimization method are outlined below, a full description of all hyperparameters can be found [here](https://github.com/luinardi/hypermapper/wiki/HyperMapper-Json-Parameters-File).

## Bayesian Optimization with Random Scalarizations

Bayesian Optimization is the default optimization method of HyperMapper. It is recommended when the goal is to minimize the black-box function with the least number of function evaluations. HyperMapper's Bayesian Optimization algorithm uses random scalarizations to handle any number of optimization objectives simultaneously, similar to the work of [Paria _et al._](https://arxiv.org/abs/1805.12168). The acquisition function and scalarization method used by HyperMapper during optimization can be controlled with the json file:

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

Local search is a lightweight optimization method, recommended when the black-box function is cheap to evaluate. HyperMapper implements a best-improvement multi-start local search algorithm. The algorithm randomly samples 10,000  points and starts best-improvement local searches on the best 10 points found. The initial number of random samples and the number of local searches started can be controlled in the json file:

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

It is possible to specify a budget for the local searches, in order to limit the number of black-box function evaluations performed. If the budget is not specified, HyperMapper will continue the local searches until all searches reach a minimum:

* **local_search_evaluation_limit**: [integer][-1][][-1].   
the maximum number of function evaluations the local search can perform. If -1, the number of function evaluations will not be limited.
  Example: 
  ```bash
  "local_search_evaluation_limit": 5000
  ```

**Note:** HyperMapper uses local search internally to optimize the acquisition function of the bayesian optimization method. Changing the values for these hyperparameters will also impact the bayesian optimization method. Higher values for these hyperparameters will lead to better results, but longer optimization time.

HyperMapper's local search optimization also supports multi-objective optimization. In order to optimize multiple objectives, the user must manually specify the weight given to each objective. The scalarization method used can also be selected.

* **local_search_scalarization_weights**: [array][float][1].   
weights to use in the scalarization of the optimization objectives. Must match the number of objectives. The sum of the weights should be 1, if it is not, HyperMapper will normalize them to 1.
  Example: 
  ```bash
  "local_search_evaluation_limit": [0.3, 0.7]
  ```

* **scalarization_method**: ["linear", "tchebyshev", "modified_tchebyshev"]["tchebyshev"].   
The scalarization method used for scalarizing objectives in a multi-objective setting. Linear and modified_tchebyshev are implemented as presented by [Paria et al.](https://arxiv.org/pdf/1805.12168.pdf), while tchebyshev is implemented as presented by [Knowles](https://www.cs.bham.ac.uk/~jdk/parego/ParEGO-TR3.pdf).
  Example: 
  ```bash
  "scalarization_method": "tchebyshev"
  ```
