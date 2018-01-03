# SLURM cheatsheet
Simple Linux Utility for Resource Management

[Getting started](http://cfdlab.unsw.wikispaces.net/Getting+Started)


Job submission

    sbatch script

Start interactive job

    srun --pty -p partition -t d-h:m:s --mem 1000 /bin/bash /bin/hostname

Job deletion

    scancel jobid

Queue list

    squeue

Job status

    squeue jobid

Jobs belonging to you

    squeue -u $USER

Job hold

    scontrol hold jobid

Job release

    scontrol release jobid

To rerun a job (kill it and then restart it)

    scontrol requeue jobid

Node list

    sinfo -N

Cluster status

    sinfo

GUI version

    sview

To see which nodes exist on the cluster: `rocks list host or sinfo -N`

To see when a job will start: `squeue --start [-j jobid]`

For more detailed information: `scontrol show job jobid`

To change one or more settings for a job (use with care!): 

    scontrol show job jobnumber
    scontrol update jobid=jobnumber param=value ...



### SLURM Environment variables

`$SLURM_JOBID` Job ID 

`$SLURM_SUBMIT_DIR` Submit directory 

`$SLURM_SUBMIT_HOST` Submit host 

`$SLURM_JOB_NODELIST` Node list

`$SLURM_ARRAY_TASK_ID` Job array index


### Sample job script

    #!/bin/bash
    #SBATCH --job-name=job_name     # Job name
    #SBATCH --time=[days-]hh:mm:ss  # How much time is required
    #SBATCH -t mins                 # 

    #SBATCH --partition=queuename   # Which partition (queue) to submit To

    #SBATCH --ntasks=1              # How many sub-jobs (usually 1)
    #SBATCH -N min[-max]            # Node count
    #SBATCH -n count                # Number of processors per node
    #SBATCH --cpus-per-task=count   # How many processors per task

    #SBATCH --array=arrayspec       # Job arrays
    #SBATCH --mem=2048              # How much memory is required (MB)
    #SBATCH --mem-per-cpu=2048      #

    #SBATCH -o filename             # STDOUT, Combine with STDERR by not using -e
    #SBATCH -e filename             # STDERR

    #SBATCH --mail-user=email       # Send notifications to email address
    #SBATCH --mail-type=ALL         # What notifications to send

    cd $SLURM_SUBMIT_DIR
    mpirun -np count ./exe
