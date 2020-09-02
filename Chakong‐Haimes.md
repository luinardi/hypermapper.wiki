Here, we will show how to use HyperMapper to optimize the constrained [Chakong-Haimes](https://en.wikipedia.org/wiki/Test_functions_for_optimization) multi-objective function. We look for minimizing the values of this function given two parameters x1 and x2, where some combinations of x1 and x2 are unfeasible.

### The Objective Function

In this example, we want to minimize the Chakong-Haimes function subject to constraints on x1 and x2. This is defined as:

```python
def chakong_haimes(X):
    x1 = X['x1']
    x2 = X['x2']
    f1_value = 2 + (x1 - 2)*(x1 - 2) + (x2 - 1)*(x2 - 1)
    f2_value = 9*x1 - (x2 - 1)*(x2 - 1)

    # check constraints
    g1 = x1*x1 + x2*x2 <= 225
    g2 = x1 - 3*x2 + 10 <= 0
    valid = g1 and g2

    output = {}
    output['f1_value'] = f1_value
    output['f2_value'] = f2_value
    output['Valid'] = valid

    return output
```

Note that we return both values of the function and a feasibility indicator for x1 and x2. These three values must be returned to HyperMapper. An example of this code can be found in [chakong_haimes.py](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/chakong_haimes/chakong_haimes.py). 

### The JSON Configuration File

The following is what needs to be specified as a json syntax to run Chakong-Haimes: 
```bash
{
    "application_name": "chakong_haimes",
    "optimization_objectives": ["f1_value", "f2_value"],
    "feasible_output": {
        "enable_feasible_predictor": true
    },
    "optimization_iterations": 50,
    "input_parameters" : {
        "x1": {
            "parameter_type" : "real",
            "values" : [-20, 20],
            "parameter_default" : 0
        },
        "x2": {
            "parameter_type" : "real",
            "values" : [-20, 20],
            "parameter_default" : 0
        }
    }
}
```
Note that we include a "feasible_output" field. This field enables a probabilistic model that will predict which samples of the space are feasible. This helps guide the search towards feasible parts of the search space. The feasibility probabilistic model is used only during the optimization iterations, it does not affect the design of experiment samples.

You can find this json in [chakong_haimes_scenario.json](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/chakong_haimes/chakong_haimes_scenariojson). 

### Run HyperMapper

Remember to add the scripts folder to your $PYTHONPATH. In order to run this example, we use:
```bash
cd $HYPERMAPPER_HOME
python3 example_scenarios/synthetic/chakong_haimes/chakong_haimes.py
```

An example of stdout output can be found [here](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/chakong_haimes/output_chakong_haimes.txt).

The result of this script is a csv file called [chakong_haimes_output_dse_samples.csv](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/chakong_haimes/chakong_haimes_output_dse_samples.csv).

### Compute Pareto
After running HyperMapper, we can compute the Pareto front of the DSE using the [compute_pareto.py](https://github.com/luinardi/hypermapper/blob/master/scripts/compute_pareto.py) script: 

```bash
python3 scripts/compute_pareto.py example_scenarios/synthetic/chakong_haimes/chakong_haimes_scenario.json
```
The result of this script is a csv file called [chakong_haimes_output_pareto.csv](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/chakong_haimes/chakong_haimes_output_pareto.csv). Note that the pareto front contains only feasible points.

### Visualize Pareto
We can also visualize the Pareto front using the [plot_dse.py](https://github.com/luinardi/hypermapper/blob/master/scripts/plot_dse.py) script:

```bash
python3 scripts/plot_dse.py example_scenarios/synthetic/chakong_haimes/chakong_haimes_scenario.json
```
The result of this script is a pdf image [chakong_haimes_output_pareto.pdf](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/chakong_haimes/chakong_haimes_output_pareto.pdf).