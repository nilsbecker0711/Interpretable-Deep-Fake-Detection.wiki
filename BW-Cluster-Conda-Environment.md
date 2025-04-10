This page is dedicated to explain which conda environment to use and how to use it.

GENERAL ENVIRONMENT:  
To start the conda environment for our team project do the following steps:

1. `module load devel/miniconda`
2. `conda activate /pfs/work9/workspace/scratch/ma_tischuet-team_project_explainable_deepfakes/envs/TP_main_2`

!! This environment might not include all necessary packages for your task. If so please install the required packages, but be careful not to break the environment as is it is also used by other members of the team.

BACKUP ENVIRONMENT:  
!!! DO NOT CHANGE ANYTHING IN THIS ENVIRONMENT !!!

1. `module load devel/miniconda`
2. `conda activate /pfs/work7/workspace/scratch/ma_tischuet-team_project_explainable_deepfakes/envs/TP_backup`

Further commands:

- `conda info --envs` to see your conda environments
- `conda list` to see all installed packages of your active environment

Register kernel:
`python -m ipykernel install --user --name=TP_main_new`

If having trouble with BW-Cluster preinstalled tensorflow conflicts:

`echo $PYTHONPATH` to see your current python paths
`unset PYTHONPATH` to remove both but if conda env is active the interpreter will find only your env now
