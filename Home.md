## How To Use Compute Canada

[Compute Canada](https://www.computecanada.ca/), in partnership with regional organizations WestGrid, Compute Ontario, Calcul Québec and ACENET, leads the acceleration of research innovation by deploying state-of-the-art advanced research computing (ARC) systems, storage and software solutions. Together these partners provide essential ARC services and infrastructure for Canadian researchers and their collaborators in all academic and industrial sectors.

Essentially, Compute Canada is the master organization to organize four different regional organizations — WestGrid, Compute Ontario, Calcul Québec and ACENET. Due to geographical distance, I use Compute Ontario. These regional organizations own different “clusters” that you can connect to via your Compute Canada credentials. Each of these clusters provides different kinds of infrastructure to support different needs. Before, choosing your cluster, you should read about every cluster and what they provide to know the best choice for you. To learn about different clusters, visit their Wiki page from [here](https://docs.alliancecan.ca/wiki/Getting_started#What_resources_are_available.3F).

### Connect To A Cluster

To connect to Graham, SSH into 
```sh
ssh <username>@graham.computecanada.ca
(<username>@graham.computecanada.ca) Password:
```

The username and password will be your own Compute Canada username and password. To connect to any other cluster, SSH into their own SSH server. You will find the link on their wiki page.

### Storage Facility

The storage facility for Graham is essentially 50 GB of home space, 20 TB temporary volume under `/scratch`, and 1 TB storage under `/project`. In Graham, all files older than 60 days in scratch will be purged. Other clusters as well have similar purging strategies. For the exact ruleset, visit [here](https://docs.alliancecan.ca/wiki/Scratch_purging_policy).

> I am not sure if the quota is user-specific or sponsor-specific (i.e. whether I won 64TB of home space or we all own that together). If someone finds the answer, it would be helpful.

> I GUESS, each cluster holds a separate quota for each user, which means we have 50 GB of home storage in Cedar, Graham, Béluga and Narval (200 GB total). Therefore, I would recommend my colleagues to use anything but Narval (as I am using it).

Note that, none of these storages is suitable for repeated I/O operation. If your code contains a large number of file reads, it is recommended to update the code to reduce I/O. For instance, if your dataset consists of thousands of files, they better be merged into the order of tens. However, in case, frequent I/O is mandatory in your work, use node-local storage during computation as described [here](https://docs.alliancecan.ca/wiki/Using_node-local_storage) (not now; first read about SLURM below).

To see the storage quota and usage, run

```sh
[<username>@gra-login2 ~]$ diskusage_report --per_user
                             Description                Space           # of files
                    /home (user <username>)         4412M/53G             41k/500k
                 /scratch (user <username>)           41G/20T            34k/1000k
                /project (group <username>)           0/2048k               0/1025
            /project (group def-mrdal22)            12k/1000G               4/500k
```

However, the former comments provide stats about the group (i.e., the sponsor). To see your own usages and quota, run
```sh
[<username>@gra-login2 ~]$ lfs quota -u $USER /scratch/ -h
Disk quotas for usr <username> (uid <uid>):
     Filesystem    used   quota   limit   grace   files   quota   limit   grace
      /scratch/  39.82G  18.63T  18.63T       -   34806  1000000 1000000       -
```
Note that the `lfs` command will only work on Lustre filesystems. To know which mount points are Lustre-based, see the cluster’s wiki page. 

### Transferring Files

I use git to upload my code and SFTP tunnelling to upload my dataset. The latter one is slow and JetBrains specific. Compute Canada’s recommended way to upload files is to use [Globus](https://docs.alliancecan.ca/wiki/Globus). It supports `rsync`, `scp`, and `sftp`. Someone better study it and update this doc.

### Using Virtual Environment

As Compute Canada clusters are shared among thousands of users, you cannot install any software there. Therefore, it is recommended to use a virtual environment to install your python modules. The Virtualenv is a convenient way to install your python modules inside your project directory without affecting other projects and/or users (just like npm, maven, NuGet or Apt in other languages). To learn detail on creating virtual environments, see [here](https://docs.alliancecan.ca/wiki/Python). As a summary run,

```sh
module load python/3.9 # or any other python version you want
virtualenv --no-download venv
source venv/bin/activate
```

This will create and activate a new virtual python environment. Now you can just run `pip install blah` to install the `blah` package. This will install the package from the default pip registry and this is what you have been doing forever. However, for most packages, Compute Canada has its own build and they recommend installing their build whenever possible. You will find the list of their custom builds [here](https://docs.alliancecan.ca/wiki/Available_Python_wheels). Say, you want to install `pandas@1.4.1` which is available for Python 3.9. Then run,

```sh
pip install --no-index pandas==1.4.1+computecanada
```

The packages with no custom build, use the regular `pip install`. 

Before, jumping into execution, I will highly recommend looking at all the modules you need to run your code and whether they have a custom build or not. If they do, check the version number(s). Then, run your code on your own machine and make sure your code works fine with that particular version(s). For instance, say you are currently working with pandas 1.4.2 on Python 3.9 but Compute Canada provides a custom build for 1.4.1. Then first locally run your code with pandas 1.4.1 and make sure it runs okay. I will also recommend creating a [requirements.txt](https://pip.pypa.io/en/stable/user_guide/#requirements-files).

### Running A Job

Running a job could be so diverse that it is hard to summarize. Therefore, I would HIGHLY recommend having a look at the actual documentation [here](https://docs.alliancecan.ca/wiki/Running_jobs). Nonetheless, I will surmise the basic concepts and provide the script I am using. 

First of all, your code cannot be interactive. Therefore, you must get rid of iPython notebooks. It must be a script. If you are familiar with cron jobs, then you already know two-thirds of it. Running jobs on the clusters mainly depends on two commands — `sbatch` and `salloc`. Compute Canada does not let you run your code directly. Rather, all you can do is submit your job in a queue and a tool named SLURM will run it when some compute node is available. This SLURM tool provides commands like `sbatch` or `salloc`.

You can submit a job by running
```sh
sbatch --job-name=08.sbt-explain-512 westgrid.sh
```
where `westgrid.sh` is the name of the script. For me, the content of the script is as follows.

```sh
#!/bin/bash

#SBATCH --account=def-mrdal22
#SBATCH --time=03-00
#SBATCH --gpus-per-node=v100:1
#SBATCH --mem=48G
#SBATCH --output=logs/slurm-%x-%j.out
#SBATCH --mail-user=parvezmrobin@dal.ca
#SBATCH --mail-type=ALL

# to run interactively: https://slurm.schedmd.com/salloc.html
# to run in background: https://slurm.schedmd.com/sbatch.html

source ../venv/bin/activate
pip install wheel -q
pip install -r ../requirements-westgrid.txt -q
python run_gen.py --model_name_or_path=pretrained_models/codet5_small \
                  --tokenizer_name=Salesforce/codet5-small \
                  --config_name=pretrained_models/codet5_small \
                  --task=explain \
                  --sub_task=sbt \
                  --lang=py \
                  --desc="$SLURM_JOB_NAME"
```

Pay special attention to the comments starting with `#SBATCH`. `sbatch` parse them specially and treat them as configuration. For instance, here I specified to use the `def-mrdal22` user-group (same for all of us), this code can last at most 3 days, this code needs a compute node with at least one v100 GPU node, it must have at least 48 GB memory (RAM, not GPU; GPU memory depends on GPU arch), the output of my code will go to a file inside the `logs` directory with format `slurm-%x-%j.out`, and I will get a mail when the code actually starts executing and when it ends. In the file name, `%x` will be replaced with the job-name (from the command line) and `%j` will be replaced by the job-id (auto-generated). Note that, I could put the job name in the comments as well. However, as it changes on every run, I rather set it from the command line. The choice of putting a config option in CLI or comment entirely depends on your specific use case. To know all the configuration options, visit [here](https://slurm.schedmd.com/sbatch.html).

If you are an attentive reader, you are already familiar with the three lines starting with `source`. The following lines are mostly specific to my use case except for the last line. In the last line, I used an environment variable name `$SLURM_JOB_NAME` which is set automatically based on the job name. To see other available variables, visit [here](https://slurm.schedmd.com/sbatch.html#SECTION_OUTPUT-ENVIRONMENT-VARIABLES).

> Your script must have executable permission before using with `sbatch` or `salloc`. To make a script executable, run
```sh
chmod +x <script-name.sh>
```

Your submitted job will wait for execution based on your hardware requirements and loads on the particular cluster. For instance, for the configuration mentioned above, I got to wait 2-12 hours. Therefore, you DO NOT want your code to fail. The error could come from two sources — an error in your code or your code is not SLURM compatible. To test the first case, run your code from A to Z on your local machine. To test the latter case, use `salloc`. For instance `salloc westgrid.sh`. This will start executing your code immediately in the terminal so that you can see the errors instantly. However, this will contain limited resources available (in terms of memory or clock speed). When you are confident enough that your code is alright, only then submit the job using `sbatch`. And you will likely face some more errors there 😜.

> I have absolutely no doubt that I have missed a couple of things above and you will likely face some more errors. Therefore, face those errors, solve them, and update this doc.