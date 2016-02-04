**Question**: *I am trying to decrypt some files in a dbGaP project.
I did some research and found instructions on the site of NCBI and on the Web.
I try to follow these instructions but still cannot decrypt the data.
Please help.*
***
**Answer**: Troubleshooting step number one: first of all let us make sure we do not follow wrong instructions found on the Web. **NEVER SET VDB_PWFILE!!!**

You can find non-NCBI guides how to decrypt dbGaP data.
They mention that there is a *required* step to decrypt the data and this step is omitted in NCBI documents: namely, to set VDB_PWFILE environment variable.

It is omitted because you should not set this variable!
On the contrary, setting VDB_PWFILE will break NCBI decryption!!!


Here is how to ensure you are not following wrong directions:

1) Check that VDB_PWFILE is not set:
Run "set | grep VDB_PWFILE" - it if prints anything, then is is set.

2) If VDB_PWFILE is set:
2.1) run "unset VDB_PWFILE"


The instructions how to decrypt dbGaP data are on http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=dbgap_use

If you still cannot decrypt your data and VDB_PWFILE is not set then do the following:

1) Change directory or "cd" to the project's workspace.
If you do not understand what it means read http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=dbgap_use

2) Run "test-sra" and send its output to sra-tools@ncbi-nlm.nih.gov together with a brief desciption of your problem.