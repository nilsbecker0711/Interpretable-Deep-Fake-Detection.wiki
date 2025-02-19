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