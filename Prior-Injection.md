HyperMapper allows users to inject their knowledge about the black-box into optimization in order to improve HyperMapper's performance. This information is encoded in HyperMapper in the form of a prior probability distributions on which parameter values the user expects to be good. During optimization, HyperMapper will combine this information with its internal model in order to decide which configurations to explore. The prior will encourage HyperMapper to explore configurations with values that the user expects to be good and to avoid configurations with values that the user expect to be bad. As optimizations progress, HyperMapper will refine the knowledge injected by the user, converging towards the optimum even if the injected prior is not accurate.

For more details on how HyperMapper leverages the prior knowledge during optimization, we refer to our Prior-guided Bayesian Optimization work:
```
@article{prbo2020,
title = {Prior-guided Bayesian Optimization},
author = {Artur Souza and Luigi Nardi and Leonardo B. Oliveira and Kunle Olukotun and Marius Lindauer and Frank Hutter},
journal = {arXiv preprint arXiv:TBD},
year = {2020}
} 
```

### Usage example

To use HyperMapper's prior injection, users must provide priors for each input parameter and activate the "Prior-guided Optimization" optimization method in the json. For example, we can define priors for the [CurrinExp](https://www.sfu.ca/~ssurjano/curretal88exp.html) function with:
```
{
    "application_name": "currinexp",
    "optimization_objectives": ["Value"],
    "optimization_iterations": 20,
    "optimization_method": "prior_guided_optimization",
    "input_parameters" : {
        "x1": {
            "parameter_type" : "ordinal",
            "values" : [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1],
            "prior" : [0.3, 0.15, 0.15, 0.1, 0.075, 0.075, 0.05, 0.025, 0.025, 0.025, 0.025]
        },
        "x2": {
            "parameter_type" : "ordinal",
            "values" : [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1],
            "prior" : [0.025, 0.025, 0.025, 0.025, 0.05, 0.075, 0.075, 0.1, 0.15, 0.15, 0.3]
        }
    }
}
```

Here, we give HyperMapper a list of probabilities with the probability of each ordinal value being good. Since we know the CurrinExp function has its optimum at _X = [0, 1]_, we give these values higher probabilities. 

### Prior types

HyperMapper allows users to define their priors in multiple ways. Below, we present the possible prior interfaces for each parameter type.

#### Real

For real parameters, the prior can be:
- A list with the probability density for different points in the space. Users need only provide the probability densities and HyperMapper will automatically determine the corresponding point for each probability density. HyperMapper will interpolate the values provided to approximate the underlying continuous probability distribution. For example:
```
"x1": {
    "parameter_type" : "real",
    "values" : [-5, 10],
    "prior" : [0.03, 0.035, 0.04, 0.045, 0.05, 0.055, 0.05, 0.045, 0.04, 0.035, 0.03]
}
```
- A named distribution over the parameter interval. Supported distributions are: ```gaussian```, ```decay```, ```exponential```, and ```uniform```.  For example:
```
"x1": {
    "parameter_type" : "real",
    "values" : [-5, 10],
    "prior" : "gaussian"
}
```
- A file containing previously explored configurations. HyperMapper will use these configurations to estimate a prior distribution using a quantile of the best configurations and a Gaussian Kernel Density Estimator. In this case, the user must provide the file as an additional field in the json. The file must be in a .csv format, with the input parameters and objective values, identical to HyperMapper's output file. Optionally, the user can define the quantile to use to choose the best configurations. For example:
```
"prior_estimation_file": "prior_data.csv",
"prior_estimation_quantile": 0.1,
"x1": {
    "parameter_type" : "real",
    "values" : [-5, 10],
    "prior" : "estimate"
}
```


#### Integer

For integer parameters, the prior can be:
- An ordered list of probabilities, with the probability of each integer in the interval being good. For example:
```
"P1": {
    "parameter_type" : "integer",
    "values": [1, 2, 3, 4],
    "prior": [0.4,0.3,0.2,0.1]
},
```
- A named distribution over the parameter interval. Supported distributions are: ```gaussian```, ```decay```, ```exponential```, and ```uniform```.  For example:
```
"x1": {
    "parameter_type" : "integer",
    "values" : [-5, 10],
    "prior" : "gaussian"
}
```

#### Ordinal/Categorical

For ordinal and categorical parameters, the prior has to be a list of probabilities, with the probability of each ordinal/categorical value being good. For example:
```
"x1": {
    "parameter_type" : "ordinal",
    "values" : [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1],
    "prior" : [0.3, 0.15, 0.15, 0.1, 0.075, 0.075, 0.05, 0.025, 0.025, 0.025, 0.025]
},
```
