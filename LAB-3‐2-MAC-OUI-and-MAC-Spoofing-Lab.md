# I will be spoofing my MAC address and changing it to something new

*** 
Results of macchanger -help

<img width="603" height="330" alt="{6C77C928-D770-4CA8-AE3C-17F9026B5A77}" src="https://github.com/user-attachments/assets/aabfa66a-8a15-4b9f-b257-3adabd110bd1" />

macchanger -s eht0 shows current MAC address 

<img width="436" height="128" alt="{F7F1606D-2130-4475-86B1-32D1FFDC9598}" src="https://github.com/user-attachments/assets/ab68c516-df32-4111-959b-3a931cf85d13" />


sudo macchanger -m xx:xx:xx:de:fa:ce eth0
followed by desired spoofed OUI to replace xx:xx:xx and mac will then change the MAC address of your machine 


