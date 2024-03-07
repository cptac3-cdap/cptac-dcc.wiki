The CPTAC DCC Command-Line Tools repository supports command-line-based access to the CPTAC private data repository servers. These tools interact with the portal websites for navigation and browsing of files and execute the necessary Aspera commands to download (and upload) files and folders. 

Support for the old CPTAC public portal and transfer server is still in the code-base but can no longer be used because the corresponding portals have gone away or have been updated in a way that breaks these scripts. 

## Tools
The repository provides two tools:
#### [[cptacdcc]]
Browse, upload, and download from the CPTAC private portal.
#### [[cksum]]
Compute sha1, md5, and file-size hashes for all files in a folder, used by the DCC to verify file-integrity. 
#### [[packageraw]]
Packages up multi-file or directory based spectral data into a single, self-contained ZIP file. 
#### [[unpackraw]]
Unpackages multi-file or directory based spectral data from a single, self-contained ZIP file made by [[packageraw]].

## Python Module
The `cptacdcc` python source can also be used as a module. See the [[Python Module]] documentation. 

## Installation

Download the latest CPTAC-DCC-Tools [release](https://github.com/cptac3-cdap/cptac-dcc/releases) and extract. The tools are completely self-contained. For Windows, an automated installer and a self-contained zipfile are provided. 

Alternatively, execute the one of the following commands to get the latest version and automatically extract.
#### CPTAC-DCC-Tools, Linux Binaries
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacdcc.linux-x86_64.tgz | tar xzf -`
#### CPTAC-DCC-Tools, Python 2/3 for MacOS, Linux
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacdcc.src.tgz | tar xzf -`

## Update

To update to the latest version at any time, execute the `update.sh` script as appropriate from the installation directory, and the latest version will be automatically downloaded and installed. If you installed CPTAC-DCC-Tools using the Windows automatic installer, you should use the new version's installer to update the tools.

## Support

Please submit tickets to the [github issues tracker](https://github.com/cptac3-cdap/cptac-dcc/issues). 
