# NCBI SRA Toolkit
Below are the latest releases of various tools and release checksum file. 

## SRA Toolkit
Compiled binaries/install scripts of August 19, 2019, version 2.10.0 _(Linux only)_:
* [CentOS Linux 64 bit architecture](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.10.0/sratoolkit.2.10.0-centos_linux64.tar.gz) - non-sudo tar archive
* [Ubuntu Linux 64 bit architecture](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.10.0/sratoolkit.2.10.0-ubuntu64.tar.gz) - non-sudo tar archive
* [Cloud - apt-get install script](https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.10.0/setup-apt.sh) - for Debian and Ubuntu - requires sudo permissions
* [Cloud - yum install script](https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.10.0/setup-yum.sh) - for CentOS - requires sudo permissions
* [md5 checksums](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.10.0/md5sum.txt) 

The **SRA Toolkit** version 2.10.0 is available in a Linux-only release and is designed to work within cloud compute instances on AWS and GCP. For Windows and OSX today, please continue to use version 2.9.6-1 below.
***
Compiled binaries of May 7, 2019, version 2.9.6-1:
* [CentOS Linux 64 bit architecture](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6-1/sratoolkit.2.9.6-1-centos_linux64.tar.gz)
* [Ubuntu Linux 64 bit architecture](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6-1/sratoolkit.2.9.6-1-ubuntu64.tar.gz)
* [MacOS 64 bit architecture](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6-1/sratoolkit.2.9.6-1-mac64.tar.gz)
* [MS Windows 64 bit architecture](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6-1/sratoolkit.2.9.6-1-win64.zip)

***
## Magic-BLAST
Magic-BLAST is a tool for mapping large next-generation RNA or DNA sequencing runs against a whole genome or transcriptome
* Magic-BLAST executables for LINUX, MacOSX, and Windows as well as the source files are available on the [FTP site](https://ftp.ncbi.nlm.nih.gov/blast/executables/magicblast/LATEST)
* Read more about Magic BLAST on the [FTP site](https://ftp.ncbi.nlm.nih.gov/blast/executables/magicblast/README)
***
## Third Party Software

Builds of Third Party Software Tools with SRA support ( NGS 2.9.6 release ):

* [Genome Analysis Toolkit (GATK) version 3.6-6-ngs.2.9.2](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6/GenomeAnalysisTK.jar) - including direct support of SRA
* [HISAT2 version 2.1.0-ngs.2.9.6](https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6/hisat2-2.1.0-64-ngs.2.9.6.zip) - graph-based alignment of next generation sequencing reads to a population of genomes with direct support of SRA, built for Linux 64 bit architecture

***
## Latest Source Code

* [NGS Software Development Kit](https://github.com/ncbi/ngs) – March 18, 2019, version 2.9.6 release
* [NCBI VDB Software Development Kit](https://github.com/ncbi/ncbi-vdb) – March 18, 2019, version 2.9.6 release
* [NCBI SRA Toolkit](https://github.com/ncbi/sra-tools) – March 18, 2019, version 2.9.6 release


***
## File checksums
You may validate downloaded files with [md5 checksums](http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.9.6-1/md5sum.txt) computed using _**md5sum -b**_