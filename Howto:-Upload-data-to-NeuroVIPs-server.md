# NeuroVIPs.data-storage
Web frontend Nextcloud server for NeuroVIPs object storage
Note that this is just a redirection address; the actual server lives on the Digital Alliance's Arbutus cloud server.

# Moving data onto NeuroVIPs server

## From Digital Alliance HPC:
1. Copy data to your group's folder in /lustre04/scratch/spiegelm/NeuroVIPs/transfer_tmp on beluga
> connect to beluga by your preferred method (filezilla, globus, terminal command-line, etc.)
> > if the folder doesn't already exist, please ask the Neuro Bioinfo Core to create it for you

&nbsp;&nbsp;&nbsp;&nbsp;**__Wait until tomorrow morning before going to the next step. The data has to migrate behind the scenes__**

2. Log into [the NeuroVIPs server](https://neurobioinfo.github.io/NeuroVIPs/) and click the "Files" icon on the top-left 

3. Navigate to the folder that ends with "HPC Incoming"

4. Select all contents to be copied and choose "move or copy" from the "...Actions" menu    


![nextcloud howto1-optimized](https://github.com/neurobioinfo/NeuroVIPs/assets/35270039/0fbc80dc-4b27-4bca-be7d-98aa554f450a)

**__NOTE: there might be a delay of one to several hours after copying data to the transfer_tmp folder on beluga before it appears in full on the NeuroVIPs server. For very large datasets (>1TB) this delay can be a day or more__**

## From your local machine
1. Log into [the NeuroVIPs server](https://neurobioinfo.github.io/NeuroVIPs/) and click the "Files" icon on the top-left

2. Navigate to your group's data folder (hint: name most likely will be "[PI's last name]Lab")

3. Click on the "+" button and choose "Upload file"
> Create local folders as needed to organize your data

![nextcloud howto2-optimized](https://github.com/neurobioinfo/NeuroVIPs/assets/35270039/b06522fc-beb5-493a-9dd4-83e148de8919)

