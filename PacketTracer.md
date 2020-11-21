### Implementing PacketTracer
(Note: Packet Tracer is a tool that is used to mimic network environments and allows students to get hands knowledge of cisco command line and their devices) <br>
<br>
(Note 2: All commands are in _italics_.)

#### Installing Packet Tracer
1. Before installing Packet Tracer, we need to install snapd so the OS has the capability to access the snap store. 
2. To install snpad, we must first need to edit the os preferences. To do this we ran the command - _sudo rm /etc/apt/preferences.d/nosnap.pref_
3. After that, we run the command _sudo apt update_ to update the OS
4. After that, we run the command _sudo apt install snapd_ to install the snap store on to the computer.
5. Now that the snap store is installed, time to install Notepad++ using the command - _sudo snap install packettracer --edge_
6. Packet Tracer seemed to install fine. 

#### Testing Packet Tracer
1. Attempted to launch packet tracer via -_ sudo packettracer_
2. The command seemed to launch, but nothing happened. 
3. After some further research, I want able to find a reason. Although, I have another solution in mind for the future. 

#### References:
https://snapcraft.io/install/packettracer/ubuntu