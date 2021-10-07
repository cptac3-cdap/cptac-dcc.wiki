Command-line access to the CPTAC public portal.

## Usage

`cptacpublic [options] [list] [<cptac-folder>]`

`cptacpublic [options] get <cptac-folder-or-file>`

The CPTAC file/folder arguments <cptac-folder> and <cptac-folder-or-file> can use the wildcard "*".

## Options

--accept

> Accept data use aggreement. Required.

-t, --time

> Sort listings by modification time.

-s, --size

> Sort listings by file/folder size.

-r, --reverse

> Reverse the order of the listing sort.

--humansizes

> Human readable file/folder sizes.

-f, --force

> Toggle whether to update changed files on download. Default: False.

-k RESUME, --resume=RESUME

> File-check stringency for file-skipping on resume. One of: always retransfer (0); check file-size (1); sparse checksum (2); or full checksum (3). Default: 2.

-q, --quiet           

> Toggle whether to execute ascp in quiet mode. Default: False.

-e, --echo

> Toggle whether to echo ascp command for get and put. Default: False.

-n, --noexecute

> Do not execute the ascp command for get and put. Implies -e/--echo.

--sessioncache

> Toggle whether to cache session keys on the filesystem. Default: True.

--sessiontime=SESSIONTIME

> Length of time to use session keys. Default: 20 minutes.

-v, --verbose

> Print diagnostic and debugging information to standard error. Double for more information.

--version

> Show program's version number and exit

-h, --help

> Show this help message and exit


## Local Defaults

To set local or user defaults, copy and paste the relevant section
heading and options from $INSTALL/cptacpublic.ini to any one of the
following locations $INSTALL/cptacpublic-local.ini,
$HOME/cptacpublic.ini, $HOME/.cptacpublic.ini, or cptacpublic.ini in
the current working directory.

Do not just change the configuration file $INSTALL/cptacpublic.ini in
place, as it will be overwritten by the automatic update script.                
                                                                                
## Examples

* List the root folder of the public portal:                                    
                                                                                
> `cptacpublic --accept`                                                    
                                                                                
* List a folder of the public portal:                                           
                                                                                
> `cptacpublic --accept Phase_II_Data`                                          
                                                 
* List a folder of the public portal (showing path separators):                 
                                                                                
> `cptacpublic --accept Phase_II_Data/CompRef`                                  
                                                                                
* Download a folder from the public portal:                                     
                                                  
> `cptacpublic --accept get Phase_II_Data/CompRef`                                  
