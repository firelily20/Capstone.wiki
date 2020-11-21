### Implementing Remmina
(Note: Remmina is an RDP client that can be installed on most Linux distros, It is open source and has widely used in the industry. Seeing as the premises of ChampOs was to allow students to connect to the cyber.local network, Remmina was installed to allow students to RDP into lab computers.) <br>
<br>
(Note 2: All commands are in _italics_. All things in **bold** are things that are input when testing)

#### Installing Remmina 
1. Install Remmina on Linux Mint - _sudo apt install remmina_
2. Launch Remmina - _sudo remmina_
3. Remmina Application Launches
(3)

#### Testing Remmina
1. Connected to the cyber.local network via wireguard - _sudo wg-quick up (profile name)_ <br>
![](https://drive.google.com/file/d/1xiOrVpgh2d_PeeYEWXFa2f1y8nkG7nWn/view?usp=sharing)
2. Check to make sure the VPN connection was up - _ip a_ <br>
(2)
3. Computer was assigned the IP Address: 10.8.0.17/24  
4. Launch Remmina application, click on the "+ button with a square"
5. Opens up a new window asking for connection information.
6. Input the server/computer you want to connect to - **I used "JOYCE310-05.cyber.local."** - as my test machine. **(Note: didn't input credentials for security)** <br>
(4)
7. Certificate showed up asking to make sure you want to connect. Accept this certificate. <br>
(5)
8. It will prompt for credentials and the domain to login. **(Note: Domain was selected as CYBER. Used my student account as the test user)**
9. A new window will show up with the windows desktop. Although, there was an issue with the resolution. It was extremely small.
10. After some research, it was found that the way to fix this was to check the "Use the client's resolution" in the settings before initiating the connection. <br>
(9)
11. After reconnecting, the resolution was fixed! Remmina is ready to go on the OS. <br>
(9)

#### References:
https://remmina.org/how-to-install-remmina/
https://www.reddit.com/r/Remmina/comments/as051a/problem_with_window_size/
