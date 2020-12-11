# How to use prefetch and fasterq-dump to extract FASTQ-files from SRA-accessions

The combination of 'prefetch' + 'fasterq-dump' is the fastest way to extract FASTQ-files from SRA-accessions. The 'prefetch' tool downloads all necessary files to your computer. The 'prefetch' - tool can be invoked multiple times, if a download did not succeed. It will not start from the beginning every time, it will pick up from where the last invocation failed. After the download, you can optionally test the data with the 'vdb-validate' tool. After the download succeeded there is no need for network-connectivity any more. You can move the folder created by 'prefetch' to a different location to perform the conversion to the fastq-format somewhere else ( for instance to a compute-cluster without internet access ).

## Into what location will the 'prefetch' tool place the downloaded accession?

That depends on the configuration of the toolkit. There are 3 options:
1. in the current working directory
2. in the user-repository
3. user-defined location

You can select between options 1 and 2 with the 'vdb-config' - tool:
* $vdb-config --prefetch-to-cwd
* $vdb-config --prefetch-to-user-repo

An alternative way is to use the interactive mode of the 'vdb-config' - tool
* $vdb-config -i

This will show a screen where you can make your selection on the 'TOOLS'-page.

The 3rd option is applied directly to the 'prefetch' - tool itself:
* $prefetch SRA000001 -O /path/to/be/used

## Check the maximum-size limit of the 'prefetch' tool

The 'prefetch' tool has a default maximum download-size of 20G. If the requested accession is bigger than 20G, you need to lift that limit. You can specify a high limit no matter how big the requested accession is, or you can query the accession-size using the  'vdb-dump' tool and the '--info' option. For instance 'vdb-dump SRR000001 --info' tells you ( among other information ) how big this accession is. The accession 'SRR000001' has a size of 932,308,473 bytes, which is below the default limit. No action is necessary here. For instance, the accession 'SRR1951777' has a size of 410,112,373,995 bytes. To download this accession you have to lift the limit above that size:
* $prefetch SRR1951777 --max-size 420000000

The limit has to be specified in kilobytes.

## Extract fastq-file(s) from the SRA - accession

Before you perform the extraction, you should make a quick estimation about the hard-drive space required. The final fastq-files will be approximately 7 times the size of the accession. Fasterq-dump needs temporary space ( scratch space ) during the conversion of about 1.5 times the amount of the fastq-files. Overall the space you need during the conversion is approximately 17 times the size of the accession. You can check how much space you have by running '$df -h .'. Under the 4th column ( 'Avail" ), you see the amount of space you have available. Please take into account that here might be quotas set by your administrator, which are not always visible.

