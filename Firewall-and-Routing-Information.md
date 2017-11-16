# Firewall and Routing Information

The **SRA Toolkit** makes use of some network services at NCBI. The purpose of this page is to document connections, IP addresses, ports, and expectations.

Any tool that accesses a run by accession is likely to contact  
"https://www.ncbi.nlm.nih.gov/Traces/names/names.cgi"  
to request resolution of the raw accession into a URL. The exact URL returned depends upon the accession requested, and whether the run is public or protected _(dbGaP)_. An example URL might be  
"https://sra-download.ncbi.nlm.nih.gov/srapub/SRR000123".  
When using `ascp` via `prefetch`, an example URL might be  
"fasp://dbtest@sra-download.ncbi.nlm.nih.gov:data/sracloud/srapub/SRR000002".

## Servers
1. dns1-ncbi.ncbi.nlm.nih.gov
2. dns2-ncbi.ncbi.nlm.nih.gov
3. ns2.nih.gov
4. ns.nih.gov
5. ns3.nih.gov
6. www.ncbi.nlm.nih.gov
7. sra-download.ncbi.nlm.nih.gov
8. gap-download.ncbi.nlm.nih.gov
9. gap-download.be-md.ncbi.nlm.nih.gov
10. gap-download.st-va.ncbi.nlm.nih.gov
11. ftp-trace.ncbi.nlm.nih.gov
12. trace.ncbi.nlm.nih.gov
13. eutils.ncbi.nlm.nih.gov

## Ports
All tools will utilize some combination of DNS servers for _NCBI_ and _NIH_. They will of course need UDP and TCP ports for **domain** _(53)_ to be open.

The general rule for **SRA Toolkit** tools is that they will use the **https** _(443)_ port for TCP communications. One tool _(test-sra)_ will make use of the **http** _(80)_ port for testing, and one tool _(prefetch)_ can make use of the **ascp** tool, which has its own usage requirements. **ascp** uses UDP ports 33001-33009 for data transfer.

During this period when we are still waiting for software in the field to be updated to https-compliant versions, our name server will be returning **http** URLs that will be refused by our servers, which helps us identify problems. For a short time, all **SRA Toolkit** tools may make use of both **https** and **http** for that reason.

## Subnets

* 130.14.0.0/16, netmask 255.255.0.0
* 165.112.7.0/24, netmask 255.255.255.0
* 165.112.9.0/24, netmask 255.255.255.0

## IP Addresses
Many of the host-names mentioned above are load-balanced by NCBI DNS servers to multiple IP addresses.  
** DISCLAIMER ** _These addresses are subject to change._  
Here are current resolutions:

### www.ncbi.nlm.nih.gov
* 130.14.29.110

### sra-download.ncbi.nlm.nih.gov
* 130.14.250.24
* 130.14.250.25
* 130.14.250.26
* 130.14.250.27
* 165.112.9.231
* 165.112.9.232

### gap-download.ncbi.nlm.nih.gov
* 130.14.250.14
* 130.14.250.15
* 130.14.250.16
* 130.14.250.17
* 165.112.9.233
* 165.112.9.234

### gap-download.be-md.ncbi.nlm.nih.gov
* 130.14.250.14
* 130.14.250.15
* 130.14.250.16
* 130.14.250.17

### gap-download.st-va.ncbi.nlm.nih.gov
* 165.112.9.233
* 165.112.9.234

### ftp-trace.ncbi.nlm.nih.gov
_used by test-sra_
* 130.14.250.10
* 130.14.250.11
* 130.14.250.12
* 130.14.250.13
* 130.14.250.17
* 165.112.9.228
* 165.112.9.229
* 165.112.9.230

### trace.ncbi.nlm.nih.gov
_used by test-sra and ngs_
* 130.14.29.113
* 165.112.7.16

### eutils.ncbi.nlm.nih.gov
* 130.14.29.110