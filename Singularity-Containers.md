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

The present document aims to be a walkthrough of how to create MPI applications inside Singularity containers and run them on a remote HPC cluster. We will use Bridges as our cluster and the Intel MPI implementation that comes by default installed on it. We will assume the Bind approach as our method of creating the container.

If you want to learn more about the Bind vs Hybrid approach, please refer to: [Bind vs Hybrid Model](https://sylabs.io/guides/3.5/user-guide/mpi.html)

If you want to run your experiment using the Hybrid model, or perhaps in a different cluster like Comet or under a different MPI implementation, there is an example for each case on my personal GitHub repo: https://github.com/radical-group/koubbe/tree/master/Containers/First%20experiments/src/exp2

# Step-by-step

Alright, let's dive right in.