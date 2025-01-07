**Queue Commands:**

* give job to queue: `sbatch folder/job.sh`
* watch job queue: `squeue -l`
* continuously monitor the command `squeue -l` every `-n` second(s): `watch --differences -n 60 squeue -l`
* cancel job: `scancel <job_id>`
* cancel all queued jobs: `scancel -u <username>`

**general commands:**
* moving into directory dir_name: `cd dir_name`
* listing files and folders: `ls`
* listing all files and folders (including hidden ones): `ls -a`
* List all files and directories with detailed information (permissions, size, timestamps): `ls -l`