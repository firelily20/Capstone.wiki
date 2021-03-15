### Implementing Google Chrome
(Note: Many people have a preference for browsers. Specifically, Firefox and Google Chrome. Since Firefox is installed by default, we decided to install Google Chrome to give variety.)
<br>
(Note 2: All commands are in _italics_.)

#### Installing Google Chrome
1. Add Google Chrome public key to Linux Mint - _wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -_
2. The command should return with an "OK"
3. Adding Google Chrome repository to list. - _echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main"
| sudo tee /etc/apt/sources.list.d/google-chrome.list_
4. Update the repositories - _sudo apt update_
5. Install Google Chrome - _sudo apt install -y google-chrome-stable_

#### Testing Google Chrome
1. Launch Google Chrome - _google-chrome_ or Look for it in the application list
2. Google Chrome came up with no issue!
3. Was able to browse the internet without any issue and had no crashes. 
#### References
https://linuxhint.com/install_google_chrome_linux_mint-2/