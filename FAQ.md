We receive email just about every day with a problem report. These generally fall into a small handful of categories, so today we will start posting some as generalized questions and answers.

1. ["I am trying to run any command from sra-tools and it fails."](#faq1)

***Nearly all other questions involve the use of `fastq-dump`.***

2. ["I’m trying to convert sra file to fastq using fast-dump in sratoolkit.2.3.1, but error reported like:  
fastq-dump.2.3.1 err: manager not found while constructing path within virtual file system module - failed"](#faq2)

3. [fastq-dump.2.4.2 err: name not found while resolving tree within virtual file system module - failed SRR1237957.sra](#faq3)

4. [fastq-dump.2.4.3 err: data corrupt while executing function within virtual database module - failed SRR1449308](#faq4)

***Resolving a common problem with decryption of dbGaP data:***

5.  [I am trying to decrypt some files a dbGaP project and it does not work](https://github.com/ncbi/sra-tools/wiki/First-help-on-decryption-dbGaP-data)

***

<a name="faq1"></a>
**I am trying to run any command from sra-tools and it fails**

Check you version of sra-toolkit.
If there is a more resent version available - download and use it.

***

<a name="faq2"></a>
**I’m trying to convert sra file to fastq using fast-dump in sratoolkit.2.3.1, but error reported like:**  
_fastq-dump.2.3.1 err: manager not found while constructing path within virtual file system module - failed_

The first clue to a problem comes from the tool version. In this case, version **2.3.1** is reporting the problem. We released that on March 5, 2013. _Any tools older than 6 months may not work on newer runs._ You should always download the latest version as your first step.

The reason for this is that the tools found in the SRA Toolkit contain code that would traditionally run within a server somewhere inside NCBI. This provides enormous scalability and is one of the reasons the SRA is able to grow at the rates it does. But since the SRA itself is a living, evolving entity, we need to continually update our tools.

***

<a name="faq3"></a>
**2015-02-04T05:46:00 fastq-dump.2.4.2 err: name not found while resolving tree within virtual file system module - failed SRR1237957.sra.**  
_I've searched on google to see if there was anyone who had the same issue, but couldn't find one. And I tried in couple different computer settings and servers and none of them seemed to solve the problem._

SRA Toolkit log reports can seem cryptic. This is because most of the text is auto-generated from a 32-bit 5-field code. _(We hope to improve readability in the future!)_

In this case we see that the **resolver** could not locate the object named _SRR1237957**.sra**_ (notice the extension). When the resolver sees a simple accession with the _.sra_ extension, it is treated as a file name in the current working directory. You should use the accession without any extension, or else give a path to the run file if already manually downloaded. See [vdb name resolution](http://github.com/ncbi/ncbi-vdb/wiki/Name-Resolution-Process) for an in-depth description.

***

<a name="faq4"></a>
**fastq-dump.2.4.3 err: data corrupt while executing function within virtual database module - failed SRR1449308**  
There was a bug introduced in our networking code that caused us to lose notification of a dropped connection. The result was an attempt to read an empty blob, which in turn resulted in decompression code saying that it was seeing bad data.

In reality, there is nothing wrong with the data, only the retrieval. Get [version 2.4.4](https://github.com/ncbi/sra-tools/wiki/Downloads) instead.