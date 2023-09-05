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

&nbsp;&nbsp;&nbsp;&nbsp;**__Wait until tomorrow morning before going to the next step. The data has to migrate behind the scenes__**

2. Log into [the NeuroVIPs server](https://neurobioinfo.github.io/NeuroVIPs/) and click the "Files" icon on the top-left 

3. Navigate to the folder that ends with "HPC Incoming"

# NOTE: the rest of this section will probably be removed. We will be stress-testing the use of the "... HPC Incoming" folders as main data storage areas. For now just ignore steps 4-5 and the video in this section

4. Select all contents to be copied and choose "move or copy" from the "...Actions" menu

5. Click the house icon to navigate to the top level. Then choose your group folder (i.e. the one without "HPC Incoming" in the name) and optional sub-folder and move or copy.

![nextcloud howto1-optimized](https://github.com/neurobioinfo/NeuroVIPs/assets/35270039/0fbc80dc-4b27-4bca-be7d-98aa554f450a)