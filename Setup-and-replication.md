Install `uv`

This can be done using `conda install conda-forge::uv`. This project uses `uv` for it's rapid dependency resolution.

Run `uv sync`. This creates the python environment with all the necessary dependencies.

`sbatch ./standalone.sh` runs the code as we have it right now in cluster mode

The `visualization_outputs` folder contains the output visuals, including topic visualizations, and intractable html graphs for the hyperparameter sweep visualizations
