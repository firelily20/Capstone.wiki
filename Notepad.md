### Implementing Notepad++
(Note: Notepad++ is a fun lightweight source code editor. There is a Linux like variant called notepadqq) <br>
<br>
(Note 2: All commands are in _italics_.)

#### Installing Notepad++
1. Before installing Notepad++, we need to install snapd so the OS has the capability to access the snap store. 
2. To install snpad, we must first need to edit the os preferences. To do this we ran the command - _sudo rm /etc/apt/preferences.d/nosnap.pref_
3. After that, we run the command _sudo apt update_ to update the OS
4. After that, we run the command _sudo apt install snapd_ to install the snap store on to the computer.
5. Now that the snap store is installed, time to install Notepad++ using the command - _sudo snap install notepad-plus-plus_
6. After installing, I had tried launching the application, but it didn't work. There seemed to be a permissions issue and I was not able to overcome it. Instead, I found that there was a variant of it called Notepad.
7. To install notepadqq the command used was - _sudo apt install notepadqq_

#### Testing Notepad++
1. Attempted to launch the application by using - _sudo notepad-plus-plus_
2. Got an error about not being able to make a directory. <br>
(14)

#### Testing Notepadqq
1. Attempted to launch the application by using - _notepadqq_
2. New window popped up and everything was functional! <br>
(15)

#### References:
https://snapcraft.io/install/notepad-plus-plus/mint
https://notepadqq.com/wp/download/
