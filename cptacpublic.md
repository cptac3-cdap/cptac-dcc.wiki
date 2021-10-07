Command-line access to the CPTAC public portal.

## Usage
cptacpublic [options] [list] [<cptac-folder-or-file>]
cptacpublic [options] get <cptac-folder-or-file>

## Options
  --accept              Accept data use aggreement. Required.
  -t, --time            Sort listings by modification time.
  -s, --size            Sort listings by file/folder size.
  -r, --reverse         Reverse the order of the listing sort.
  --humansizes          Human readable file/folder sizes.
  -f, --force           Toggle whether to update changed files on
                        download/upload. Default: False.
  -k RESUME, --resume=RESUME
                        File-check stringency for file-skipping on resume. One
                        of: always retransfer (0); check file-size (1); sparse
                        checksum (2); or full checksum (3). Default: 2.
  -q, --quiet           Toggle whether to execute ascp in quiet mode. Default:
                        False.
  -e, --echo            Toggle whether to echo ascp command for get and put.
                        Default: False.
  -n, --noexecute       Do not execute the ascp command for get and put.
                        Implies -e/--echo.
  --sessioncache        Toggle whether to cache session keys on the
                        filesystem. Default: True.
  --sessiontime=SESSIONTIME
                        Lenth of time to use session keys. Default: 20.0.
  -v, --verbose         Print diagnostic and debugging information to standard
                        error. Double for more information.
  --version             show program's version number and exit
  -h, --help            show this help message and exit
