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

> Examples: https://thedeveloperblog.com/7-zip-examples

**Command a**. You can use the "a" command with the single letter a. This command stands for "archive" or "add." Use it to put files in an archive. You have to specify the destination archive, and the source files (in that order).

```cmd
C:\Yash\GZIP\7za920>7za a -t7z CompressedFiles_Yash.7z C:\Yash\GZIP\Files\*.txt

Scanning

Updating archive CompressedFiles_Yash.7z

Compressing  archive.txt
Compressing  SampleText.txt

Everything is Ok
```

**Command l**. We next use the single-letter "l" (lowercase letter ell) command. The lowercase L is used to list the contents of archives and you probably will not need to use it often.

```cmd
C:\Yash\GZIP\7za920>7za l CompressedFiles_Yash.7z

Listing archive: CompressedFiles_Yash.7z

--
Path = CompressedFiles_Yash.7z
Type = 7z
Method = LZMA
Solid = +
Blocks = 1
Physical Size = 258
Headers Size = 181

   Date      Time    Attr         Size   Compressed  Name
------------------- ----- ------------ ------------  ------------------------
2021-06-11 13:39:43 ....A           82           77  archive.txt
2021-06-14 06:59:51 ....A           82               SampleText.txt
------------------- ----- ------------ ------------  ------------------------
                                   164           77  2 files, 0 folders
```

**Command e**. Here we use the "e" command in your console window. The "e" stands for extract, and it means to unzip or expand an archive. You must specify the source archive always, and may also specify a destination.