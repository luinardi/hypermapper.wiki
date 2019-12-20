Here, we will show how to use HyperMapper to optimize a multi-objective [Branin](https://www.sfu.ca/~ssurjano/branin.html) function. We look for minimizing the value of this function and a fake energy estimation given two parameters x1, x2.

### The Objective Function

In this example, we want to simultaneously minimize the Branin function and energy estimation. We define our black-box function as:

```python
def Branin(X):
    x1 = X['x1']
    x2 = X['x2']
    a = 1.0
    b = 5.1 / (4.0 * math.pi * math.pi)
    c = 5.0 / math.pi
    r = 6.0
    s = 10.0
    t = 1.0 / (8.0 * math.pi)
    y_value = a * (x2 - b * x1 * x1 + c * x1 - r) ** 2 + s * (1 - t) * math.cos(x1) + s
    y_energy = x1 + x2

    optimization_metrics = {}
    optimization_metrics["Value"] = y_value
    optimization_metrics["Energy"] = y_energy

    return optimization_metrics
```

Recall that when we want to simultaneously optimize multiple objectives, the black-box function must return a dictionary containing all optimization metrics.

An example of this code can be found in [multiobjective_branin.py](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/multiobjective_branin/multiobjective_branin.py). 

### The JSON Configuration File

The following is what needs to be specified as a json syntax:

```bash
{
    "application_name": "multiobjective_branin",
    "optimization_objectives": ["Value", "Energy"],
    "optimization_iterations": 50,
    "input_parameters" : {
        "x1": {
            "parameter_type" : "real",
            "values" : [-5, 10],
            "parameter_default" : 0
        },
        "x2": {
            "parameter_type" : "real",
            "values" : [0, 15],
            "parameter_default" : 0
        }
    }
}
```
Note that "optimization_objectives" informs HyperMapper about the number and name of the quality metrics (objectives) we aim to minimize, in our case we have two objectives: the value and energy of the Branin. The name has to match exactly the name of the keys in the dictionary returned by the black-box function providing the evaluation. 

You can find this json in [multiobjective_branin_scenario.json](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/multiobjective_branin/multiobjective_branin_scenario.json).
### Run HyperMapper

Remember to add the scripts folder to your $PYTHONPATH. In order to run this example, we use:

```bash
cd $HYPERMAPPER_HOME
python3 example_scenarios/synthetic/multiobjective_branin/multiobjective_branin.py
```

An example of stdout output can be found [here](https://github.com/luinardi/hypermapper/blob/master/example_scenarios/synthetic/multiobjective_branin/multiobjective_branin_scenario.json). 

The result of this script is a csv file called [multiobjective_branin_output_dse_samples.csv](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/multiobjective_branin/multiobjective_branin_output_pareto.csv). 

### Compute Pareto

After running HyperMapper, we can compute the Pareto front of the DSE using the [compute_pareto.py](https://github.com/luinardi/hypermapper/blob/master/scripts/compute_pareto.py) script: 

```bash
python3 scripts/compute_pareto.py example_scenarios/synthetic/multiobjective_branin/multiobjective_branin_scenario.json
```
The result of this script is a csv file called [multiobjective_branin_output_pareto.csv](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/multiobjective_branin/multiobjective_branin_output_pareto.csv). Currently, the [compute_pareto.py](https://github.com/luinardi/hypermapper/blob/master/scripts/compute_pareto.py) script only works for applications with two objectives.

More information on the [compute_pareto.py](https://github.com/luinardi/hypermapper/blob/master/scripts/compute_pareto.py) script can be found [here](https://github.com/luinardi/hypermapper/wiki/Compute-Pareto).

### Visualize Pareto
We can also visualize the Pareto front using the [plot_dse.py](https://github.com/luinardi/hypermapper/blob/master/scripts/plot_dse.py) script:

```bash
python3 scripts/plot_dse.py example_scenarios/synthetic/multiobjective_branin/multiobjective_branin_scenario.json
```
The result of this script is a pdf image [multiobjective_branin_output_pareto.pdf](https://github.com/luinardi/hypermapper/blob/master/example_outputs/synthetic_functions/multiobjective_branin/multiobjective_branin_output_pareto.pdf) that represents the Pareto front and the samples drawn by the DSE. More information on the [plot_dse.py](https://github.com/luinardi/hypermapper/blob/master/scripts/plot_dse.py) script can be found [here](https://github.com/luinardi/hypermapper/wiki/Plot-Pareto).

Other data visualizations and statistics are available out-of-the-box in HyperMapper. To have an idea look at the [example_outputs](https://github.com/luinardi/hypermapper/tree/master/example_outputs) folder. 


### Other examples

See the [Ordinal Branin](https://github.com/luinardi/hypermapper/wiki/Ordinal-Multi‐objective-Branin) and [DTLZ1](https://github.com/luinardi/hypermapper/wiki/DTLZ1) examples provided to see other examples of multi-objective optimization with HyperMapper.