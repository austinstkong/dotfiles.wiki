#SLURM cheatsheet
Simple Linux Utility for Resource Management

[Getting started](http://cfdlab.unsw.wikispaces.net/Getting+Started)


Job submission

    sbatch script

Job deletion

    scancel jobid

Job status

    squeue jobid

Job hold

    scontrol hold jobid

Job release

    scontrol release jobid

Queue list

    squeue

Node list

    sinfo -N

Cluster status

    sinfo

GUI

    sview

To see which nodes exist on the cluster: `rocks list host or sinfo -N`

To see jobs belonging to you: `squeue -u $USER`

To see when a job will start: `squeue --start [-j jobnumber]`

For more detailed information: `scontrol show job jobnumber`

To delete a queued job (whether running or not): `scancel jobnumber ...`

To place a job on hold: `scontrol hold jobnumber`

To release a job currently on hold: `scontrol release jobnumber`

To rerun a job (kill it and then restart it): `scontrol requeue jobnumber`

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
