Deliverable 1.  Provide a screenshot similar to the one above, make sure to take a look at the interplay of TCP flags during setup and teardown of the tcp connection.
Hint: If your device is having too much unrelated communication in the network, you can filter the IP address to the one we are establishing communication with.

<img width="1033" height="506" alt="image" src="https://github.com/user-attachments/assets/171f293d-74ac-4e4a-8ca9-25b2cf913ac4" />
I was able to get the packets to show up with the filter. The flags are bits that control the connection state. 
<img width="773" height="239" alt="image" src="https://github.com/user-attachments/assets/7975ce57-c82c-4818-8dd7-d96d956510c8" />
They can be seen here in wireshark. SYN means to synchronize and start a connection, ACK is an acknowledgement of receiving packets, FIN means done sending data, RST means reset which ends a connection, and PSH is to push data.

Deliverable 2.  Execute your script (demo your enhancements as well), provide a source code listing (also upload this to your technical journal).  Capture a screenshot of your program run similar to the one below. (Note, the ports may be different at the time of this lab).

An error I ran into was this.
<img width="454" height="141" alt="image" src="https://github.com/user-attachments/assets/ffd8233d-3de6-4690-b122-61fb3e4786f3" />
The fix was to do this instead
<img width="436" height="127" alt="image" src="https://github.com/user-attachments/assets/14d2ad20-bb55-4b2c-b0b4-91a69a6c0ae0" />

<img width="951" height="331" alt="image" src="https://github.com/user-attachments/assets/1d4e8251-84a2-40e5-bdc2-c44230c143b1" />
My file works properly. For the enhancement I made it so that the cmd args get checked.
<img width="393" height="67" alt="image" src="https://github.com/user-attachments/assets/6a03f11c-271b-4424-b924-52f1c78ba3b7" />

Deliverable 3.  So, you notice we target the file /dev/tcp/thehostip/thetcpport. Can you find this file in kali? Break out our friend google and see if you can find out what is going on. Briefly explain what you discover.

<img width="505" height="73" alt="image" src="https://github.com/user-attachments/assets/7249bf8f-24a8-4f1d-912a-4764f10e4c61" />
This is not a real file. It is actually something that bash provides that can be used to start TCP connections to the given host and port.

Deliverable 4.  Provide a screenshot showing your nmap output
<img width="703" height="495" alt="image" src="https://github.com/user-attachments/assets/650676b9-1eec-4266-b536-367a8c5565b9" />
This is what I got. Packets also showed up in Wireshark.

Deliverable 5. find another open port, create the appropriate display filter and submit a screenshot similar to the example (but with another port).
With sudo I got this for output from nmap. 
<img width="528" height="167" alt="image" src="https://github.com/user-attachments/assets/59ca0f6d-cb44-44db-a0a4-d542ca8f236c" />
<img width="632" height="257" alt="image" src="https://github.com/user-attachments/assets/6aeb2b6e-d163-4e3d-aca3-43f64cdca952" />

Without sudo it looks like this, which looks identical to me so I am not sure why that is, or if I am supposed to see a difference. 
<img width="523" height="164" alt="image" src="https://github.com/user-attachments/assets/c618fa42-31d3-4307-aeca-00a8d9f2cc5d" />
<img width="623" height="252" alt="image" src="https://github.com/user-attachments/assets/be92a00f-193b-40d5-bdc0-ea21f9c48423" />

Deliverable 6.  Describe the difference in the two wireshark captures
 I was unable to find a difference between the two. I am not sure what I did wrong, because I believe my commands are exactly the same as the instructions.

Deliverable 7.  Add the -Pn flag and provide a wireshark display.  You should have a total of 3 packets and evidence of a simple SYN scan similar to the one below.
<img width="873" height="678" alt="image" src="https://github.com/user-attachments/assets/ba7c2ad9-f932-40a7-a49f-81562bf9c886" />
Yes I only see three packets in wireshark. 

