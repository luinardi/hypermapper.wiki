This script performs a design space exploration following the json file specified in input.

Example 1: using the json "output_data_file" field: 
```bash
python3 scripts/pareto_based_active_learning.py example_scenarios/spatial/BlackScholes_scenario.json
```

Example 2: specifying a relative path to the output file in the command line: 
```bash
python3 scripts/pareto_based_active_learning.py example_scenarios/spatial/BlackScholes_scenario.json relative/path/to/file.csv
```

Example 3: specifying an absolute path to the output file in the command line: 
```bash
python3 scripts/pareto_based_active_learning.py example_scenarios/spatial/BlackScholes_scenario.json /absolute/path/to/file.csv
```

