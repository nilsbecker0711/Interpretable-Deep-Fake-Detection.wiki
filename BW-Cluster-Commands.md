**Queue Commands:**

* give job to queue: `sbatch folder/job.sh`
* watch job queue: `squeue -l`
* continuously monitor the command `squeue -l` every `-n` second(s): `watch --differences -n 60 squeue -l`
* cancel job: `scancel <job_id>`
* cancel all queued jobs: `scancel -u <username>`
* allocate resources on the cluster for certain partition and resources: `salloc -p gpu_8 -n 1 -t 120 --mem=50000 --gres=gpu:1`
* Show ressource usage of a completed job `seff <jobid>`

**general commands:**
* moving into directory dir_name: `cd dir_name`
* listing files and folders: `ls`
* listing all files and folders (including hidden ones): `ls -a`
* List all files and directories with detailed information (permissions, size, timestamps): `ls -l`
* Check home directory usage and show quota: `lfs quota -uh $(whoami) $HOME`

**nice-to-have**
* quick link to workspace: go to the .bashrc folder in your BW Cluster home directory and add the following to the document: `alias wtp="cd /pfs/work7/workspace/scratch/ma_tischuet-team_project_explainable_deepfakes"`. When typing `wtp` into the command line you will be forwarded to the workspace

**ACL rights:**
* example of giving rwx rights: `setfacl -Rm u:ma_stjung:rwX,u:ma_tofuchs:rwX,u:ma_robbraun:rwX,d:u:ma_stjung:rwX,d:u:ma_tofuchs:rwX,d:u:ma_robbraun:rwX /pfs/work7/workspace/scratch/ma_tischuet-team_project_explainable_deepfakes/envs`

**Jupyter envicronment**
```
echo $PYTHONPATH
unset PYTHONPATH
pip install ipykernel ipython jupyter_client notebook
python -m ipykernel install --user --name TP_kernel --display-name "TP_kernel"
```


**BW 3.0 env for JupyterHub**
1. Log in to jupyterhub
2. open terminal
3. navigate to home directory
4. write the commands 
```
unset PYTHONPATH
python -m venv <myEnv>
source <myEnv>/bin/activate
cd Interpretable-Deep-Fake-Detection/BWCluster/
bash install.sh
pip install ipykernel ipython jupyter_client notebook
python -m ipykernel install --user --name <myEnv> --display-name "<myEnv> name"
```


