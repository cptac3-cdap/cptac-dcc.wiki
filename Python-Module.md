The Python source for the [[cptacdcc]] tool can be used as a Python module. 

Install the Python source version of the [[CPTAC-DCC-Tools|Home]] in a directory of choice. Before attempting to use the `cptacdcc` module, ensure you can execute the basic functionality of the command-line [[cptacdcc]] tool: list, get, put, and mkdir. You will likely want to set up a `.cptacdcc.ini` file in your home directory with your login credentials, for example. 

The module is NOT installed using PyPi or other package manager. Use the installation instructions to install and update the [[CPTAC-DCC-Tools|Home]] as needed. 

Import the `CPTACDCC` class by appending the install directory to `sys.path`:
```
import sys
sys.path.append('path-to-cptacdcc-install')
from cptacdcc import CPTACDCC
```
The `CPTACDCC` class takes keyword parameters analogous to the command-line arguments for `cptacdcc`. 
Methods for `list`, `get`, `put`, and `mkdir` that mimic the command-line usage are also provided. 

## Example

The following example extracts the listing from the CPTAC private portal for the directory `/PGDAC` and prints them, then gets all of the PDF files from that directory. 
```
import sys
sys.path.append('cptacdcc')
from cptacportal import CPTACDCC

# dcc = CPTACDCC(force=True,echo=True)
dcc = CPTACDCC()

lst = dcc.list('/PGDAC')
print("Folder:",lst['folder'])
for name,data in sorted(lst['files'].items()):
    print(data['namefolder'])
print("Done.")

dcc.get('/PGDAC/*.pdf')
```
