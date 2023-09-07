# NeuroVIPs.data-storage
Web frontend Nextcloud server for NeuroVIPs object storage
Note that this is just a redirection address; the actual server lives on the Digital Alliance's Arbutus cloud server.

# Moving data onto NeuroVIPs server

## From your local machine

This option is most appropriate for smaller datasets, usually hosted on your local machine or an external drive

1. Log into [the NeuroVIPs server](https://neurobioinfo.github.io/NeuroVIPs/) and click the "Files" icon on the top-left

2. Navigate to your group's data folder (hint: name most likely will be "[PI's last name]Lab")

3. Click on the "+" button and choose "Upload file"
> Create local folders as needed to organize your data

![nextcloud howto2-optimized](https://github.com/neurobioinfo/NeuroVIPs/assets/35270039/b06522fc-beb5-493a-9dd4-83e148de8919)

## From Digital Alliance HPC:

This option is most appropriate for larger datasets, in particular those which are already stored on some HPC server hosted by the Digital Alliance

1. Copy data to your group's folder in /lustre04/scratch/spiegelm/NeuroVIPs/transfer_tmp on beluga
> connect to beluga by your preferred method (filezilla, globus, terminal command-line, etc.)
> > if the folder doesn't already exist, please ask the Neuro Bioinfo Core to create it for you

&nbsp;&nbsp;&nbsp;&nbsp;**__Wait at least 6 hours before going to the next step. The data has to migrate behind the scenes__**

2. Log into [the NeuroVIPs server](https://neurobioinfo.github.io/NeuroVIPs/) and click the "Files" icon on the top-left 

3. Navigate to your group's data folder (name will be something like "[PI's last name]Lab")

4. If the transfer has completed successfully, all the folders you copied in step 1 should be there.

5. If your data does not appear where it should
* try again in a few hours (especially if there is a large data transfer underway)
* contact the NeuroBioinfo Core at neurobioinfo@mcgill.ca for support