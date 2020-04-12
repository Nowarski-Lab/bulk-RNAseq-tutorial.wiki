**How do I access the cluster?**

See page 1 step 0. 

**Is there a lab/user allocation? Space limitations?**

Currently figuring that out with O2.

**How do I get into the command line (Linux)?**
When you login via ssh using your client (e.g. Mobaxterm), the default language that the cluster uses is Linux. So, whatever you type in is in the command line! Press "enter" to execute your commands.

**Where is my home directory?**
It's the folder that you are in immediately after logging in. It's commonly referred to as `~/` which is an abbreviation for `/home/{HMS Email ID}/`.

How do I manage files and folders?

You can create folders using the `mkdir {folder_name}` command. You can change into it using the `cd` command (`cd {folder_name}`. You can create new files using the nano text editor by typing in `nano {file_name}`. More commands are here: https://www.linuxtrainingacademy.com/linux-commands-cheat-sheet/

How do I schedule/track a job?

More information is found here: https://wiki.rc.hms.harvard.edu/display/O2/Using+Slurm+Basic#UsingSlurmBasic-SubmittingJobs . In short, you can use the `sbatch {bash_script_name}` to submit jobs and the `squeue -u {HMS_username}` to check in on the jobs you're running.

How do I access/edit python scripts? 
Use the nano text editor to edit your scripts using `nano {script_file_name}`