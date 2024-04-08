# HPC-SLURM wiki!

The manual steps can be found in here, while explanation regarding the automatic approach is here. Go to one of these links after setting up the physical arragment of the cluster explained below.

Regardless of the approach, you need to physically set up the cluster. The structure requires at least the following equipment:

1. 1 PC to be the master
2. At least 1 PC to be the slave
3. 1 switch
4. 1 additional Ethernet card

The master will have two connections: the intranet (a local net connecting the nodes with the master) and the internet (master -> world). The additional card is to allow the additional connection. To set up the cluster structure do:
1. Install the additional card in the master
2. Connect a Ethernet cable from one of the master's spots to the switch and another to the internet provider.
3. Connect a Ethernet cable from the switch to the slave.# ## # 