The CPTAC DCC Command-Line Tools repository supports command-line-based access to the CPTAC public portal and private data repository servers. These tools interact with the portal websites for navigation and browsing of files and execute the necessary Aspera commands to download (and upload) files and folders. 

## Tools
The repository provides four tools:
#### [[cptacpublic]]
Browse and download from the CPTAC public portal. (CPTAC-Public-Tools, CPTAC-DCC-Tools)
#### cptacdcc
Browse, upload, and download from the CPTAC private portal.  (CPTAC-DCC-Tools)
#### cptactransfer
Browse, upload, and download from the direct-login section of the CPTAC private portal.  (CPTAC-DCC-Tools)
#### [[cksum]]
Compute sha1, md5, and file-size hashes for all files in a folder, used by the DCC to verify file-integrity.  (CPTAC-Public-Tools, CPTAC-DCC-Tools)

## Installation

Download the latest [release](https://github.com/cptac3-cdap/cptac-dcc/releases) and extract. The CPTAC-DCC-Tools release contains all four tools, while the CPTAC-Public-Tools release contains just the [[cptacpublic]] and cksum tools. The tools are completely self-contained. 

Alternatively, execute the one of the following commands to get the latest version and automatically extract.
#### CPTAC-Public-Tools, Linux Binaries
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacpublic.linux-x86_64.tgz | tar xzf -`
#### CPATC-Public-Tools, Python 2/3 for MacOS, Linux
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacpublic.linux-x86_64.tgz | tar xzf -`
#### CPTAC-DCC-Tools, Linux Binaries
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacdcc.linux-x86_64.tgz | tar xzf -`
#### CPTAC-DCC-Tools, Python 2/3 for MacOS, Linux
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacdcc.linux-x86_64.tgz | tar xzf -`

## Update

To update to the latest version at any time, execute the `cptacpublic_update.sh` or `cptacdcc_update.sh` script as appropriate from the installation directory, and the latest version will be automatically downloaded and installed. 

## Support

Please submit tickets to the [github issues tracker](https://github.com/cptac3-cdap/cptac-dcc/issues). 
