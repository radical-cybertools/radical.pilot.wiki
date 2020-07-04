# What is a container?

A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computer environment to another. A container image is a lightweight standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.

The image becomes a container at runtime, and said containerized software will always run the same, regardless of the infrastructure, ensuring that it works uniformly despite differences for instance between development and staging.

Project GitHub Page: https://github.com/radical-group/koubbe

Author: George Koubbe

g.koubbe@rutgers.edu

# What is Singularity?

Singularity is a container runtime that favors integration while still preserving security restrictions on the container, and providing reproducible images. Furthermore, it enables users to have full control of their environment. Singularity containers can be used to package entire scientific workflows, software and libraries, and even data. This means that you do not have to ask your cluster administrator to install anything for you, you can put it in a Singularity container and run.

If you want to take a deeper look into containers and Singularity, please refer to the following document: 

[Case Studies of executing containerized scientific applications on High-Performance Computing Platforms using RADICAL-Cybertools](https://github.com/radical-group/koubbe/blob/master/Misc/Technical%20Report/GeorgeKoubbe_Report.pdf)

# MPI Singularity Containers

The present document aims to be a walkthrough of how to create MPI applications inside Singularity containers and run them on a remote HPC cluster. We will use Bridges as our cluster and the Intel MPI implementation that comes by default installed on it. We will assume the Bind approach as our method of creating the container, and familiarity on how to connect to Bridges.

If you want to learn more about the Bind vs Hybrid approach, please refer to: [Bind vs Hybrid Model](https://sylabs.io/guides/3.5/user-guide/mpi.html)

If you want to run your experiment using the Hybrid model, or perhaps in a different cluster like Comet or under a different MPI implementation, there is an example for each case on my personal GitHub repo: https://github.com/radical-group/koubbe/tree/master/Containers/First%20experiments/src/exp2

# Step-by-step on Bridges directly

Alright, let's dive right in.

1. First off let's start by login in to a Bridges login node.

2. Load the Singularity module:

```$ module load singularity```

3. Pull the CentOS 7 image from the Docker Hub and build the Singularity container:

```$ singularity build centos-openmpi.sif docker://centos:centos7```

4. Download the MPI Hello World code in C:

```$ wget https://raw.githubusercontent.com/wesleykendall/mpitutorial/gh-pages/tutorials/mpi-hello-world/code/mpi_hello_world.c```

5. Request Bridges resources through the interactive method:

```$ interact -p RM -N 2 -n 8 -t 8:00:00```

6. Now, on a compute node, we load the Singularity module:

```$ module load singularity```

7. Export the following variables:

```$ export SINGULARITYENV_PREPEND_PATH=/opt/intel/compilers_and_libraries_2019.5.281/linux/mpi/intel64/bin/```

```$ export SINGULARITYENV_LD_LIBRARY_PATH=/opt/intel/compilers_and_libraries_2019.5.281/linux/mpi/intel64/lib:/opt/intel/compilers_and_libraries_2019.5.281/linux/mpi/intel64/libfabric/lib```

8. Build the MPI C code:

```$ mpicc mpi_hello_world.c -o hello_world_intel```

9. Run the MPI application inside the Singularity container:

```$ mpirun -n 4 -ppn 2 singularity exec --bind /opt/intel/compilers_and_libraries_2019.5.281/linux/mpi/intel64 $HOME/centos-openmpi.sif $HOME/hello_world_intel```

Congratulations if you made it this far! You were able to build your own MPI application inside a Singularity container and run it on Bridges directly. However, you build the container from a preexisting Docker image. If you want to learn how to build it from your own definition file, 

# Step-by-step through RADICAL-Pilot: