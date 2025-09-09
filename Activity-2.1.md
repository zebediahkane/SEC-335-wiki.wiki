Deliverable 1.  Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.
<img width="1248" height="476" alt="image" src="https://github.com/user-attachments/assets/292169db-8158-4dc4-aa68-500be5f1736a" />
This one went very easy and I ran into no issues.

Deliverable 2.  Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.
Hints:
1 Ping
Set timeout to something low
Look for unique text in a positive response
Pull the IP out of that response (grep, cut and or awk might be useful)
Append the IP to sweep.txt

<img width="1247" height="694" alt="image" src="https://github.com/user-attachments/assets/8f43da6f-d77f-4c7c-b779-ee689e794d8d" />
I was able to get some of the IPs, although it is not fully working and I am not too sure why. 
<img width="1244" height="431" alt="image" src="https://github.com/user-attachments/assets/da093d89-5565-41fc-9d1a-b709e8f4bb35" />
This version did work for me.
For this question it took me a while to work out a solution. I wanted to try and do something different than what was shown in class. For me the first try got some of the open IPs but also seemed to miss some and I was not able to figure out why. I decided to start over and try again with a different approach, and it actually worked.

Deliverable 3.  Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages.  Provide a screenshot similar to the one below.
<img width="1239" height="338" alt="image" src="https://github.com/user-attachments/assets/6f3f554b-5f78-4d36-b095-84559ade3146" />
I was able to get this to work. It is a modified version of my script from the previous question. This one was pretty easy because I was able to modify my previous file with new filter text. I filtered it for IP addresses.

Deliverable 4.  Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your wireshark output.  
<img width="830" height="409" alt="image" src="https://github.com/user-attachments/assets/f8d71de6-6ba0-479d-9828-3dfbb5cd513e" />
This went very easy and the command ran first try.

Deliverable 5.  Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?
<img width="668" height="214" alt="image" src="https://github.com/user-attachments/assets/7166f079-c730-4432-bb8b-10bd6a03c198" />
The protocols were icmp and tcp. Ping only uses icmp but nmap seems to be using both. I was unable to find info about the ports being used. 

Deliverable 6.  Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.
<img width="1249" height="540" alt="image" src="https://github.com/user-attachments/assets/27a8223f-19a1-4dfb-80c3-c017ee13403b" />
This worked for me. I ran into a lot of issues trying to modify my previous file with nmap and new grep filters. I used instead the version that was created in class.
