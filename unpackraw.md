Unpackages multi-file or directory based spectral data from a single, self-contained ZIP file made by [[packageraw]].

## Usage

`unpackraw [options] [directory1] [directory2] ...`

Unpackages multi-file or directory based spectral data from a single,
self-contained ZIP file made by packageraw. Specify the raw file extension (without the dot)
to unpack up all spectral data ZIP files in the current directoryor the supplied directories, recursively.

## Options

-r RAW, --raw=RAW

> RAW file extension of files to unpack. Default: wiff.

-R, --remove

> Remove zip files once unpacked. Default: False.

-d OUTDIR, --outdir OUTDIR

> Write the unpackaged RAW files under the directory OUTDIR. Default: Current working directory (in place).

-v, --verbose

> Verbose output, repeat for more verbosity. Default: Quiet.

-h, --help

> Show this help message and exit

## Examples

Unpack packaged WIFF ZIP files in the current directory, extension
.wiff.zip, to get .wiff and .wiff.scan files, and remove the .wiff.zip
files.

> unpackraw -r wiff -R                                                       
> ls \*.wiff\*

Unpack packaged Brucker *.d.zip ZIP files, show names of unpacked ZIP files on                                             
standard out. Do not remove .d.zip ZIP files.                                                                       

> unpackraw -r d -v                                                                                                        
> ls -lR \*.d     
