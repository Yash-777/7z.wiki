#### [7-Zip](https://sourceforge.net/projects/sevenzip/files/7-Zip/) - A free file archiver for extremely high compression

7-Zip Command Line Version [**7za920.zip**](https://www.7-zip.org/a/7za920.zip) - Download 7-Zip 9.20 (2010-11-18) for Windows: <sup>https://www.7-zip.org/download.html</sup>


7-Zip is a file archiver with high compression ratio.
7za.exe is a standalone command line version of 7-Zip.

Features of 7za.exe: 
  - High compression ratio in new 7z format
  - Supported formats:
      - Packing / unpacking: 7z, xz, ZIP, GZIP, BZIP2 and TAR 
      - Unpacking only: Z, lzma
  - Highest compression ratio for ZIP and GZIP formats.
  - Fast compression and decompression
  - Strong AES-256 encryption in 7z and ZIP formats.

```cmd
C:\Yash\GZIP\7za920>7za l archive.gz

7-Zip (A) 9.20  Copyright (c) 1999-2010 Igor Pavlov  2010-11-18

Listing archive: archive.gz

--
Path = archive.gz
Type = gzip

   Date      Time    Attr         Size   Compressed  Name
------------------- ----- ------------ ------------  ------------------------
2021-06-11 17:00:02 .....           82          104  SampleText.txt
------------------- ----- ------------ ------------  ------------------------
                                    82          104  1 files, 0 folders

C:\Yash\GZIP\7za920>7za l archive.tgz

7-Zip (A) 9.20  Copyright (c) 1999-2010 Igor Pavlov  2010-11-18

Listing archive: archive.tgz

--
Path = archive.tgz
Type = gzip

   Date      Time    Attr         Size   Compressed  Name
------------------- ----- ------------ ------------  ------------------------
                    .....           27           47  archive.tar
------------------- ----- ------------ ------------  ------------------------
                                    27           47  1 files, 0 folders

C:\Yash\GZIP\7za920>7za e archive.tgz

Processing archive: archive.tgz

Extracting  archive.tar

Everything is Ok

Size:       27
Compressed: 47

C:\Yash\GZIP\7za920>7za e archive.gz

Processing archive: archive.gz

Extracting  SampleText.txt

Everything is Ok

Size:       82
Compressed: 104
```