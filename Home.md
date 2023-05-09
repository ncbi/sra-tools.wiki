Welcome to the **sra-tools** wiki!

## SRA Toolkit 3.0.5
### May 9, 2023

SRA Toolkit version 3.0.5 was released with two new features added to fasterq-dump. The first feature allows fasterq-dump to be used on runs from PacBio sequencers.
The second feature enables fasterq-dump to access the reference data stored in aligned runs.

All tools in the SRA Toolkit now provide an error report that can be sent to NCBI to help troubleshoot problems when using the toolkit. Tool error messages will include the error report file path and email address where the report can be sent. It is recommended to include details on how the toolkit was being used at the time. 

For a full history of changes, please refer to [CHANGES.md](https://github.com/ncbi/sra-tools/blob/master/CHANGES.md).