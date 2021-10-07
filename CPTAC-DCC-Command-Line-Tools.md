The CPTAC-DCC Command-Line Tools repository supports command-line-based access to the CPTAC public portal and private data repository servers. These tools interact with the portal websites for navigation and browsing of files and execute the necessary Aspera commands to download (and upload) files and folders. 

The repository provides four tools:
* cptacpublic - Browse and download from the CPTAC public portal.
* cptacdcc - Browse, upload, and download from the CPTAC private portal.
* cptactransfer - Browse, upload, and download from the direct-login section of the CPTAC private portal.
* cksum - Compute sha1, md5, and file-size hashes for all files in a folder, used by the DCC to verify file-integrity. 

## Installation

Download the latest [release](https://github.com/cptac3-cdap/cptac-dcc/releases) and extract. The CPTAC-DCC-Tools release contains all four tools, while the CPTAC-Public-Tools release contains just the cptacpublic and cksum tools. 

Alternatively, execute the following command to get the latest version and automatically extract.

Linux: 
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacpublic.linux-x86_64.tgz | tar xzf -`

Python 2/3 (Linux, MacOS):
`wget -O - -q http://cptac-cdap.georgetown.edu.s3-website-us-east-1.amazonaws.com/cptacpublic.linux-x86_64.tgz | tar xzf -`

