Deliverable 1. Provide a screenshot similar to the one below showing the program run against the foster subnet. The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.
<img width="1044" height="554" alt="image" src="https://github.com/user-attachments/assets/1a015afa-bb16-419e-b370-d7d716cf9b1f" />
I was able to get the script to work. 
<img width="1402" height="446" alt="image" src="https://github.com/user-attachments/assets/f4c81da6-1337-443a-a813-17c971f65267" />

Deliverable 2.  Provide a screenshot similar to the one below that shows your directory structure and the source code of your /24 port scanner.  Note, this code can be 1 liner, but I want you to go through the process of submitting source code to github.
NEED TO DO THIS. I NEED TO GET GIT TO CONNECT.

Deliverable 3.  Write a script that takes a network prefix and a specific dns server in which to perform a lookup.  Assume a /24 network.  Provide a screenshot similar to the one below showing the program run.
<img width="642" height="526" alt="image" src="https://github.com/user-attachments/assets/ec24d839-5405-40ab-b0d6-f22ba843090b" />

Deliverable 4.  Provide a screenshot similar to the one below that shows your directory structure and the source code of your dns resolver.
NEED TO FIX.

Deliverable 5.  Use nmap to find your DNS servers.  Figure out how to:
●   skip host discovery
●   use a grepable output to send results to dns-servers2.txt
●   only scan for a single tcp port across 10.0.5.0/24
●   only report "open" ports
●   see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to 

<img width="637" height="341" alt="image" src="https://github.com/user-attachments/assets/873f1001-ec8f-41aa-b381-2045f96d2780" />
Skips host discovery with -Pn

Scans only port 53 (DNS) with -p 53

Reports only open ports with --open

Outputs in grepable format to dns-servers2.txt with -oG

Scans the entire /24 subnet 10.0.5.0/24

Deliverable 6.  The following nmap command will use -sL (list targets) while specifying a dns server. See if you can do some magic with grep and cut or awk to produce output similar to the one below. Provide a screenshot showing your modified nmap run. Note, you may have different hosts listed as our target environment changes and grows over time.
<img width="625" height="243" alt="image" src="https://github.com/user-attachments/assets/77241c7e-b872-493b-97e5-3c5eba764920" />

Deliverable 7. zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address. Provide a screenshot similar to the one below. Note, the screenshot below is not quite perfect as not every host has an IP address.
<img width="631" height="103" alt="image" src="https://github.com/user-attachments/assets/3e60eb17-8db9-477d-8b22-69c3fe741024" />
<img width="623" height="439" alt="image" src="https://github.com/user-attachments/assets/8e56aa59-9f81-47a2-9ce6-d1bb81b0a2ae" />
I was able to get it with this command but I don’t know how to get rid of the spaces.



