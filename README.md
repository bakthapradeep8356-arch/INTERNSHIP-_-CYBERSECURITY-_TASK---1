**OBJECTIVE**


My first task is to scan my local network for open ports 



the tools i used are Nmap and Wireshark



as per the hints and mini guide 



* i downloaded the Nmap from the official website



* Learned to calculate my local IP range with the help of AI



* Executed nmap -sn (Local IP range) to find active devices on my local network



* Executed nmap -sS (Local IP range) to perform TCP SYN Scan 



* Noted down the results on a txt file using (-oN task1\_scan.txt)



* I discovered 10 active devices and multiple open TCP ports like SSH , Telnet , DNS etc



* tried researching about them and learned that an open port does not automatically indicate a vulnerability . and surther investigation is required to determine whether service is exposed or configured in a insecure way



* Identified potential security risks for some open ports like

&#x20;

* SSH - if this service is poorly secured it may lead to unauthorised remote access
* Telnet - our login information may be transmitted without encoding
* DNS - if the DNS is misconfigured its services may be abused



I tried Wireshark and captured some packets and analysed their Protocols like TLSv1.2 , TCP , ICMPv6 etc









**CONCLUSION** :



&#x09;    As i gone through this task i learned how to calculate my local IP range and learned about TCP SYN scan , open ports and identified potential security risk from open ports and also learned basics Wireshark operations 







&#x20;





