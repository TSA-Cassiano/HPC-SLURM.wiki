The automatic setupt consists of executing the bash scripts in this repository.

The steps are:
### Infrastructure
Go to the MANAGER folder

1. In the master node, set up the intranet by running:

`./internet.sh`

2. Update the list of hostnames (/etc/hosts and /etc/hostname):

`./hostname.sh`

3. Update the list in ../host.txt with your list of nodes

4. Share a passwordless ssh pub key:

`./ssh_pubkey_v2.sh`

5. Install pssh:

`sudo apt install pssh -y'

6. Install the packages of interest:

`./pssh_install_debs.sh`

7. Configure the nfs:

`nfs_v2.sh`

### Users
Go to the USERS folder

1. Write a file name user_list.txt with the list of usernames desired
2. `./create_user_v3.sh`

### Slurm
Go to the SLURM folder

1. Check the slurm.conf file. Adjust to your specifics
2. `.pssh_update_slurmconfig.sh 1`