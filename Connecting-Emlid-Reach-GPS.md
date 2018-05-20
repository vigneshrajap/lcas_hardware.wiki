Reach Web interface
1) Power the Reach by connecting with the 5V USB or Power adapter.
2) Connect to the reach local Wi-Fi and the password is emlidreach in the computer.
3) Type http://reach.local or http://192.168.42.1 for the reach web interface
4) In the web interface, the number of satellites and the solution status (single at the start) can be seen.

Reach RTK solution using mobile internet 
1) Start the hotspot in the mobile phone. Go to Wifi section in the Reach User interface, add the mobile hotspot with the name and password.
2) Connect the computer or on board NUC to the same hotspot network.
3) In the computer, check its ip address using ifconfig –a. (192.168.10.X for example)
4) Then type sudo nmap –sn 192.168.10.1-255 for checking the open ports in that network gateway.
5) Find the open port related to reach (shows as murata manufacturing) and use that respective ip address in the computer for getting the reach user interface along with the internet under the same network.
6) Go to Corrections input and choose NTRIP account. Give the necessary caster (usually ip address), user name and password. The connection status will be displayed just below it if all the details are right.
7) After some time leaving static in an open area, the solution status will shift to kinematic (means RTK) status.
8) For obtaining the corrected NMEA sentences, go to position output in reach user interface and select the NMEA standard required for sending it through micro USB port.

For more details, refer https://docs.emlid.com/reach/quickstart/



