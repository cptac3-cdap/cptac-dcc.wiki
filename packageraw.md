Packages up multi-file or directory based spectral data into a single, self-contained ZIP file.

## Usage

`Usage: packageraw [options] [directory1] [directory2] ...`

Packages up multi-file or directory based spectral data into a single,
self-contained ZIP file. Specify the raw file extension (without the dot)
to package up all spectral data in the current directory or the supplied directories, recursively. 
Use option -R
to remove original spectral data.

## Options

Options:
  -h, --help         show this help message and exit
  -r RAW, --raw=RAW  RAW file extension of files to package. Default: wiff.
  -R, --remove       Remove zipped raw files. Default: False.
  -v, --verbose      Verbose output, repeat for more verbosity. Default:
                     Quiet.

-r RAW, --raw=RAW

> RAW file extension of files to package. Default: wiff.

-R, --remove

> Remove raw files once packaged. Default: False.

-d OUTDIR, --outdir OUTDIR

> Write the packaged files under the directory OUTDIR. Default: Current working directory (in place).

-v, --verbose

> Verbose output, repeat for more verbosity. Default: Quiet.

--version

> Show program's version number and exit

-h, --help

> Show this help message and exit

## Examples

Package WIFF files, extension *.wiff, with corresponding .wiff.scan
files in the current directory, and remove the .wiff and .wiff.scan files.

> packageraw -r wiff -R
> ls *.wiff.zip

Package Brucker *.d directories, show names of created ZIP files on
standard out. Do not remove .d directories.                                                                                  
                                                                                                                             
> packageraw -r d -v                                                                                                       
> ls *.d.zip
