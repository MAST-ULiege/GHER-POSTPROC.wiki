First, you may want to install a Python virtual environment, see [Python setup](https://github.com/MAST-ULiege/GHER-POSTPROC/wiki/Python-setup). On nic4 / Zenobe, this allows you to use a different Python than the system-wide version, to easily install your own packages without using the "--user" option, etc. It *will* simplify your life !

Next, install the required python packages for GHER-POSTPROC:
> pip install matplotlib numpy

Finally, install the GHER-POSTPROC from github :
>git clone https://github.com/MAST-ULiege/GHER-POSTPROC

On the Zenobe HPC, to process NEMO Black Sea Forecasting System (BSFS) files in a job, you could then use:
> mkdir MyDir

> cd MyDir

> ln -s ../GHER-POSTPROC/G3D_class.py .

> ln -s ../GHER-POSTPROC/N3D_class.py .

> cp -r /home/acad/ulg-mast/acapet/NEMO_ANALYSIS/config_files_004 ./config_files_004

> cp ../GHER-POSTPROC/Examples/{OSR4_JRC.py,submit_zenobe.sh,local_NEMO_JRC1.yml} .

> sed s:NEMO_ANALYSIS:MyDir: <submit_zenobe.sh >tmp.sh

> mv tmp.sh submit_zenobe.sh

> qsub -v scr=OSR4_JRC.py submit_zenobe.sh











