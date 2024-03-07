A batch script `bruker.bat` is available for packaging and computing checksums for Bruker .d RAW data folders on Windows. Note that this script will leave the original data unmodified at the expense of creating packaged copies of the RAW data for upload to the DCC in the folder `packaged`.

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

Use the "CPTAC-DCC Tools Command Line" app installed by the automatic Windows installer - this puts the tools on your path.

Change your working directory to the folder containing the `S1, S2, ...` folders above. 

    C:\Users\Operator\Data>bruker
    Creating zip file: packaged\S1\S1_F1.d.zip
    Creating zip file: packaged\S1\S1_F2.d.zip
    Creating zip file: packaged\S2\S2_F1.d.zip
    Creating zip file: packaged\S2\S2_F2.d.zip
    Computing checksums for packaged\S1
    Computing checksums for packaged\S2
    C:\Users\Operator\Data>cptacdcc put -f packaged\* PGDAC/STUDYDIR/RAW
    C:\Users\Operator\Data>rmdir /s /q packaged



