Deliverable 1.  Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).  Provide screenshot(s) similar to the one below that show:
<img width="1220" height="633" alt="image" src="https://github.com/user-attachments/assets/b54c7903-5397-479d-9397-84e7228abb88" />
<img width="802" height="273" alt="image" src="https://github.com/user-attachments/assets/0cebb0d5-449d-4543-9818-7e87be132931" />
There are also ARP packets looking for 10.0.17.87.

Deliverable 2.  Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system. 
<img width="533" height="218" alt="image" src="https://github.com/user-attachments/assets/f805813e-90ed-4fea-b6f6-d02dc80d3002" />
I was able to get nmap to see the RDP port with this command.

Deliverable 3.  On Kali, make sure xfreerdp is installed and figure out how to initiate an RDP session to your windows box.  Provide a screenshot similar to the one below.
<img width="716" height="253" alt="image" src="https://github.com/user-attachments/assets/3f1fd4ae-29c3-4e45-86e1-8222047af496" />
I was able to get it to connect with this command.

Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on windows 10 and provide a screenshot similar to the one below (include your nmap command).  You will note a bit more verbiage than seen without the flag.
<img width="782" height="210" alt="image" src="https://github.com/user-attachments/assets/c8394c2a-e79a-41a5-bd0f-484ec4828071" />
The largest thing that this flag adds is a Version column which provides some more information. 

Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.
<img width="828" height="539" alt="image" src="https://github.com/user-attachments/assets/4b5f613d-6fa2-4532-800c-3203b715b334" />
This did provide a lot more information. It was unable to figure out the OS.

Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.
<img width="536" height="181" alt="image" src="https://github.com/user-attachments/assets/c9b37de2-92e5-4084-a0dc-54d0162641aa" />
I was able to scan a range of ports with nmap by specifying -p 1-6000.

Deliverable 7. Rescan ports 1-6000.  Provide a screenshot similar to the one below that shows your command and results.  You will note that 3 new ports have been exposed.
<img width="544" height="254" alt="image" src="https://github.com/user-attachments/assets/ff6569a5-4d5b-45a9-9fb9-33bb3fad0b8e" />
Yes I was able to see the new ports. I had some trouble because at first I was changing the settings for only private network connections and I had to change the settings for guest as well.

Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.
<img width="779" height="290" alt="image" src="https://github.com/user-attachments/assets/bc2c4646-a6da-433b-b50a-d0ca284ba742" />
I was able to scan against only exposed ports by adding the –open flag. I also added the -sV flag to get the version.

Deliverable 9. Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan. Provide a screenshot showing your command and output similar to the one below. You will notice we have smb and netbios related information.
<img width="858" height="837" alt="image" src="https://github.com/user-attachments/assets/c74a303c-a48c-4c85-84b3-f338cb3a57bc" />
I was able to use this command to show the trace route, os detection, and version detection.