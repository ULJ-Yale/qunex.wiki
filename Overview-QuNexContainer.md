# What is a Container?

A container is a unit of software which packages up all the code, along with its dependencies, so that it can run quickly, independently, and reliably in any computing environment, including local machine, physical data centers, and public and private cloud infrastructures.

Each container has a container image, which is a standalone, lightweight, executable package that includes all the essentials to run the containerized application. This includes the code, runtime, system tools, and system libraries.

## Docker, Singularity/Apptainer

Both Docker and Singularity/Apptainer are software programs used to create containers. While Docker is more widely used it has some safety issues, which is why Singularity/Apptainer is often used to bring containers and reproducibility to scientific computing on high-performance computing (HPC) systems.

Running QuNex using a container significantly simplifies the installation and administration of the environment and enables quick deployment of QuNex. This page presents basic information about how to use a QuNex container. QuNex can be employed both using a [Docker](https://www.docker.com) or a [Singularity](https://www.sylabs.io/docs/) / [Apptainer](https://apptainer.org/) container. Note that although Singularity and Apptainer seem different solution, Apptainer is a fork of Singularity and for practical use they are mainly interchangeable. Although the specifics can differ slightly depending on the container one uses, we have made every effort to simplify and unify the use across container types.

This page provides the following information:

* How to install a Docker container
* How to install a Singularity/Apptainer container
* How to run commands from within a container
* How to run QuNex using `qunex_container` command
* How to run QuNex using shell scripts
* How to schedule QuNex container on a cluster using `qunex_container`
* How to manage QuNex environment within a container

## Container version

We advise you to always use the latest stable container tag. The easiest way to find it is on the releases GitHub page ([https://github.com/ULJ-Yale/qunex/tags](https://github.com/ULJ-Yale/qunex/tags)) or on our official forums ([https://forum.qunex.yale.edu/](https://forum.qunex.yale.edu/)) under release notes.

The default QuNex container includes FreeSurfer 6, which is the version that is the most compatible with HCP Pipelines. However, we also support the latest version, FreeSurfer 8. To get containers with that one just add the `_fs8` suffix to container version. So, for the `_fs8` version of QuNex 1.5.2, use the tag `1.5.2_fs8`, instead of `1.5.2`.

## Deploying the Docker container

To deploy and use the QuNex Docker container, you have to download the container image onto your machine:

``` bash
# -- Pull the latest stable docker image
docker pull qunex/qunex_suite:<VERSION>

# -- If the latest stable tag is 1.3.1 you would execute
docker pull qunex/qunex_suite:1.3.1
```

# Deploying the Singularity/Apptainer container

Many computer environments (e.g. high performance university clusters) do not allow or enable the use of Docker containers due to permission issues. In this case a Singularity/Apptainer container may be used. To use a Singularity/Apptainer container you will need to have a working Singularity/Apptainer environment. Consult official documentation on how to set it up and use it ([Singularity](https://www.sylabs.io/docs/), [Apptainer](https://apptainer.org/)).

To deploy a Singularity/Apptainer container you have two options, you can download a prebuilt container from our servers or you can build the Apptainer image yourself. For both options to work, make sure you have [registered for QuNex](https://qunex.yale.edu/registration/). The instructions for downloading container images can be found at that page.

To download the Singularity/Apptainer container from our storage, run:

``` bash
# -- Pull the latest stable singularity image
wget --show-progress -O qunex_suite-<VERSION>.sif 'https://qunex.mblab.si/qunex_suite-<VERSION>.sif'

# -- If the latest stable tag is 1.3.1 you would execute
wget --show-progress -O qunex_suite-1.3.1.sif 'https://qunex.mblab.si/qunex_suite-1.3.1.sif'
```

When done the  Singularity/Apptainer container image will be in the local file system and the folder's size should be around 20GB.

The second option of deploying a Singularity/Apptainer container is to build it yourself. The instructions for this process are listed below.

``` bash
# build the image
apptainer build --docker-login qunex_suite-<VERSION>.sif docker://qunex/qunex_suite:<VERSION>
```

The Singularity/Apptainer build will take some time to run (it can take up to 5 hours), so if you are building on a HPC system you will most likely have to use a compute node instead of a login node with an interactive terminal session. How to do this depends on the HCP system at your institution. If you do not know what to do your system admins at your institution should be able to help you.

Another issue you might run into is insufficient space for Singularity/Apptainer cache (you need 50GB+ of disk space). This happens because the default location usually does not have enough allocated space by the system administrators. To overcome this, change the location of the apptainer's cache to a location on the disk where you are able to allocate sufficient space (e.g. a scratch space or your home space).

``` bash
# Set apptainer cache to scratch space
export APPTAINER_CACHEDIR=/scratch/<my_username>/apptainer

# Set singularity cache to home dir
export APPTAINER_CACHEDIR=~/apptainer
```

# Running QuNex commands through the container

There are two options to run QuNex commands through the container. The recommended one uses the `qunex_container` script, a special script we prepared to ease the use of container. The alternative is to enter the container and work within it, this is recommended for more advanced users that already have experience with using containers. Both options are described below.

## Running the container by using the qunex_container script

This is the heavily advised and the easiest way to use QuNex and also the most extensively tested and robust. For extensive documentation on this please refer to [this Wiki page](UsageDocs-Running-Containerized-QuNex-with-qunex_container).

## Entering a container interactively

QuNex container can also be used by running commands within the container interactively. This requires starting up the container and entering the system in it. As mentoined before using the `qunex_container` script is advised, however for more advanced users, this approach can also come in handy as you often have better control and visibility of what is happening.

### Entering a Docker container

Here is the terminal commands to enter into the Docker container:

``` bash
docker run -it -v /path/on/local:/path/in/container qunex/qunex_suite:<qunex_version> bash
```

The `-it` flag stands for interactive mode. Please see all flags/options here: [Docker container run options](https://docs.docker.com/engine/reference/commandline/container_run/). Note that to be able to access and process the data, you will need to mount the folder with the data on the container.

The `-v` parameter to mount a folder on your machine to the container and thus give access to data to the system in the container.

### Entering a Singularity/Apptainer container

Below is an example command to enter a Singularity/Apptainer container, here the `--bind` parameter can be used to mount a folder on your machine to the container.

``` bash
apptainer exec --bind /path/on/local:/path/in/container qunexcontainer-<qunex_version>.sif bash
```

# Installed tools and packages

Below is a detailed list of packages that are currently installed within the QuNex container.

``` bash
---
1. Base System & Utilities

OS: Debian 13 Slim
System Tools: ca-certificates, bzip2, unzip, gcc, gfortran, make, vim, tmux,
openssl, libtool, automake, autoconf, git, git-lfs, jq, cmake, wget,
dh-autoreconf, tcsh, units, rsync, bc, curl, time, g++, ninja-build, perl,
locales, dc.
CUDA: Version 12.3 (includes cuda-libraries, libcu++-dev, freeglut3-dev,
libx11-dev, libxmu-dev, libxi-dev, libglu1-mesa-dev, libfreeimage-dev,
libglfw3-dev).

---
2. Neuroimaging Software

AFNI: Latest linux_openmp_64 build (includes libpng-1.2.59).
ANTs: Version 2.5.4.
dcm2niix: Version v1.0.20250506.
dicm2nii: Master branch, pinned to commit cedd53d (2026-10-14).
FreeSurfer: Version 6.0.0.
FSL: Version 6.0.7.24.
Gradunwarp: Version 1.2.2.
HCP Pipelines: Master branch.
HCP ASL Pipelines: Master branch.
MRtrix3: Version 3.0.8.
MSM (MSM_HOCR_v3): v3.0FSL.
PALM: Master branch (latest).
QuNex: Master branch (includes qunex_library and cifti-matlab fork).
Rapidtide: Version 3.0.11.
Workbench: Version 2.2.1.

---
3. Python Environment

Manager: Micromamba (Python 3.12)
Core: pip, libopenblas
Scientific & Analysis Packages:
  - chevron == 0.14.0
  - cython == 3.0.6
  - dipy == 1.12.1
  - ipykernel == 6.29.0
  - matplotlib == 3.8.0
  - nbconvert == 6.5.0
  - nibabel == 5.2.1
  - nose == 1.3.7
  - numpy == 1.26.4
  - onnxruntime == 1.23.1
  - pandas == 2.1.4
  - pydicom == 2.4.4
  - pymatreader == 0.0.32
  - pytest == 8.3.4
  - pyyaml == 6.0.1
  - scikit-learn == 1.3.1
  - scipy == 1.15.3
  - sphinx == 5.0.2
  - xgboost == 2.0.3

---
4. R Environment

Base: r-base, r-base-dev (Debian default)
Packages: oro.nifti, png, matlab, R.matlab, fansi, colorspace, scales, utf8,
magrittr, pillar, tibble, glue, ggplot2, filelock, Rcpp, plyr, reshape2, farver,
lattice, Matrix, survival, MASS, class, codetools, KernSmooth, mvtnorm, zoo,
sandwich, strucchange, TH.data, multcomp, bitops, gtools, gdata, caTools
gplots, kernlab, ROCR, e1071, randomForest, coin, modeltools, party.

---
5. MATLAB & Octave

MATLAB Runtime: R2022b (Update 3).
Octave: Version 9.4.0-1.
Octave Packages: oct
```
