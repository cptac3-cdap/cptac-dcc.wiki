A batch script [`pack_bruker.bat`](../blob/main/cptacdcc.data/pack_bruker.bat) is available for packaging and computing checksums for Bruker .d RAW data folders on Windows (a corresponding shell-script [`pack_bruker.sh`](../blob/main/cptacdcc.data/pack_bruker.sh) for Linux is also provided). Checksum files are also computed for each .d RAW data folder and packaged in the zip file for verification of end-to-end file-integrity. Note that this script will leave the original data unmodified at the expense of creating packaged copies of the RAW data for upload to the DCC in the folder `packaged`.

The script presumes the following folder structure.

    S1/
      S1_F1.d/
        ...
      S1_F2.d/
        ...
    S2/
      S2_F1.d/
        ...
      S2_F2.d/
        ...

Use the "CPTAC-DCC Tools Command Line" app (find on the Start menu) installed by the automatic Windows installer (*.win.exe) - this app puts the tools on your path - or just use the full path to the installation directory as needed. 

Change your working directory to the folder containing the `S1, S2, ...` folders above. 

    C:\Users\Operator\Data>pack_bruker
    > rmdir /s /q packaged
    > cksum --force */*.d
    Computing checksums for S1/S1_F1.d
    Computing checksums for S1/S1_F2.d
    Computing checksums for S2/S2_F1.d
    Computing checksums for S2/S2_F2.d
    > packageraw -r d -d packaged -v
    Creating zip file: packaged\S1\S1_F1.d.zip
    Creating zip file: packaged\S1\S1_F2.d.zip
    Creating zip file: packaged\S2\S2_F1.d.zip
    Creating zip file: packaged\S2\S2_F2.d.zip
    > cksum packaged\*
    Computing checksums for packaged\S1
    Computing checksums for packaged\S2
    C:\Users\Operator\Data>cptacdcc put -f packaged\* PGDAC/STUDYDIR/RAW

A similar tools for unpacking packaged Bruker data is also provided: [`unpack_bruker.bat`](../blob/main/cptacdcc.data/unpack_bruker.bat), which checks the checksum files before unzipping to .d directories (and removing the .d.zip files). Note that [`unpack_bruker.sh`](../blob/main/cptacdcc.data/unpack_bruker.sh) is also provided. 


