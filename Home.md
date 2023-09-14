# Welcome to the NeuroVIPs Nextcloud server wiki!

## NeuroVIPs data storage platform
As part of the NeuroVIPs project, the Neuro Bioinfo Core group is offering a platform for all Neuro PIs who wish to store their sequencing data.  
&nbsp;  
This storage platform is intended for:
* long-term storage of large amounts of data, especially raw data
* files which are accessed only infrequently

## Front end: Nextcloud server
We have mounted a Nextcloud server as the portal for Neuro PIs to manage their data. Nextcloud is an open-source data sharing platform similar to Dropbox.

Click here to access the [NeuroVIPs Nextcloud server](https://neurobioinfo.github.io/NeuroVIPs)

See the [official Nextcloud documentation](https://docs.nextcloud.com/server/latest/user_manual/en/webinterface.html) for general instructions on how to use the Nextcloud web interface.  

**Note: we have not implemented all features from the above link. For example, we do not support using Nextcloud as an email client, nor do we support multi-factor authentication at this time.**

Click here for [more detailed instructions on how to move your research data onto the NeuroVIPs Nextcloud server](https://github.com/neurobioinfo/NeuroVIPs/wiki/Howto:-Upload-data-to-the-NeuroVIPs-Nextcloud-server)

## Back end: DRAC cloud infrastructure
Behind the scenes, the Nextcloud server provides a bridge to a large cloud storage resource allocated to the Neuro Bioinfo Core by the Digital Research Alliance of Canada. This cloud storage, very similar in structure to Amazon's Simple Storage Service (AWS S3), is managed and operated entirely by the Neuro Bioinfo Core. 

The Nextcloud front-end server provides the access control necessary for multiple groups to manage their data in this common space, without risking unwanted access between groups.

## Questions or comments
Please direct any questions, comments or general support requests to neurobioinfo@mcgill.ca
