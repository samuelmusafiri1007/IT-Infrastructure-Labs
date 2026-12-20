LAB Purpose

1. Confirm Host A record in FowardLookUp zone
* Host A record allows hostname mapping to IP address
* This is automatically configured when promoting the server to a domain controller



2\. Create Reverse Lookup zone for VLAN 20 (Server VLAN) and VLAN 10 (Windows 11 hosts)

* created reverse lookup zone for VLAN 20 and 10
* configured PTR pointer, 10.10.20.2 points to server hostname samlocal-dc01.sam.lab 
* No manual PTR pointer needed for the VLAN 10 hosts, they will be registered when joined to the domain
* Allows IP mapping to hostname



3\. Create a CNAME(alias) for the host samlocal-dc01

* A CNAME is an alias created so that the host name can searched using another name
* created alias dc01 pointing to FQDN target host samlocal-dc01.sam.lab

