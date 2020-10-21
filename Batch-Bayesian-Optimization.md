HyperMapper's Bayesian Optimization supports batch function evaluations. This means users can have HyperMapper explore more than one configuration at each iteration. This useful if users want to perform multiple evaluations in parallel at each iteration, especially for expensive functions. The number of evaluations requested at each iteration is controlled by the ```evaluations_per_optimization_iteration``` field in the json. For example:

<pre>
{
    "application_name": "batch_branin",
    "optimization_objectives": ["Value"],
    "optimization_iterations": 10,
    <b>"evaluations_per_optimization_iteration": 2,</b>
    "input_parameters" : {
        "x1": {
            "parameter_type" : "real",
            "values" : [-5, 10]
        },
        "x2": {
            "parameter_type" : "real",
            "values" : [0, 15]
        }
    }
}
</pre>

Additionally, users must implement the function that HyperMapper will optimize following HyperMapper's interface. The exact interface for batch evaluations depends on whether HyperMapper is running on [Default](https://github.com/luinardi/hypermapper/wiki/Quick-Start-Guide) or [Client-Server](https://github.com/luinardi/hypermapper/wiki/Client%E2%80%90Server-Mode) mode.

### Default mode

To run batch optimization in default mode, users must provide a Python method to HyperMapper with the following interface:
* **Input.** A single dictionary. The keys of the dictionary will be the names of the input parameters defined in the json. The value for each key will be a list of values containing the value of that parameter for each configuration. E.g. if ```evaluations_per_optimization_iteration: 5```, each key will hold a list of five values.
* **Output.** A dictionary with the names of the optimization objectives as keys. The value at each key is a list of values containing the value of that objective for each configuration. If the application has [feasibility constraints](https://github.com/luinardi/hypermapper/wiki/Chakong%E2%80%90Haimes), the output dictionary should also contain a key and list of values for the feasibility indicator.

See [this page](https://github.com/luinardi/hypermapper/wiki/Batch-Branin) for an example using the Branin function.

### Client-Server mode

The protocol for batch optimization in the Client-Server mode is the same. At each iteration, HyperMapper will send back a message with how many evaluations it is requesting (the same as ```evaluations_per_optimization_iteration```), followed by one configuration per line. For example:

```
Request 3
x1,x2
-10,12
1,6
-8,20
```

Note that this is identical to how HyperMapper requests evaluations during the initialization (Design of Experiment) phase. Likewise, the client replies with the configurations and value of the function for each configuration:

```
x1,x2,Value
-10,12,267
1,6,28,-16
-8,20,463
```

See [this page](https://github.com/luinardi/hypermapper/wiki/Client%E2%80%90Server-Mode) for details on the client-server mode and implementation examples. All of the client examples support batch optimization.