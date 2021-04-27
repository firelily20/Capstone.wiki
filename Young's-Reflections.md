## Sprint 1
### Week 1 (2/1/21 - 2/7/21)

Tasks completed:
* Meeting held with Duane about VPN config file hosting
* Submitted Sprint Deliverable, Objectives, and Tasks Assignment
* Rebuilt new base image
* Partial research on "Automatic VPN"
* Research on tools that we had trouble installing

The issues I encountered were that the base image had to be rebuilt. Due to a corrupted hard drive, I rebuilt the base image this week and did further research on the tool implementation. The rebuild was easy due to prior documentation. In terms of tools implementation, I have research done on why 2 of our tools failed to install last semester. 

In terms of skills acquired/strengthened, we had a discussion with Duane on the VPN configuration. He explained to us how things would work on the server-side and what we needed to fully implement the client-side. I also learned quite a decent amount about why certain tools fail on Linux distros. Lastly, I've learned to back up my image in multiple places... 

For next week, I plan to utilize the tool implementation research and finish up installing the remaining tools. On top of that, I plan to have the automatic VPN set up and ready for testing by the end of the sprint. 

### Week 2 (2/8/21 - 2/14/21)

Tasks completed:
* Worked on base image
* Submitted Capstone assignments.
* More research on "Automatic VPN"
* Attempted to use new methods to install tools.

The issues I encountered were that the one of the tools is still failing on install. Packetracer is really really not liking Linux workstations. I have done further research and have a about two more methods to try.  

In terms of skills acquired/strengthened, I learned more about different ways to install applications to Linux. Most of my tools have packages already in the repository, but a few I had to install via a .deb file and others through snapd. Both were methods I have used before, but it was good to have a refresher. Other than that, there was just more research on client side vpn. 

For next week, I plan to do more research on packetracer installs and attempt to implement the “Automatic” VPN script. After that, I would look to testing Lily’s methods for converting out image into an ISO.

### Week 3 (2/15/21 - 2/21/21)


## Sprint 2
### Week 1 (2/22/21 - 2/28/21)

Tasks completed:
* Met with Lily
* Submitted Capstone assignments. 
* Worked on more ISO Research
* Created Wireguard Script
 

The issue I encountered was that the Wireguard script isn't fully functional yet. There still needs some testing that needs to be done. 

In terms of skills acquired/strengthened, I learned a bit more about NoWire, which is Duane's VPN solution for Wireguard. It incorporates Wireguard into having a secure VPN solution to the Champlain network. I was also finally able to get packettracer to work on the machine. Finds out my proper install was not fully finished. 

For next week, I plan to do some docker research and meet with Lily to see what needs to be done with Docker. I plan to fix up the Wireguard script and possibly implement some ISO research. 

### Week 2 (3/1/21 - 3/7/21)
Tasks completed:
* Met with Lily
* Met with Adam
* Submitted Capstone assignments.
* Attempted ISO creation

The issue I encountered was that I felt lost in the project. As per our meeting, it felt that the project was becoming too large of a scale and I had lost sight of what we were doing. The ISO creation attempt also failed and I haven't figured out why yet. 

In terms of skills acquired/strengthened, I learned some project management. The meeting with Adam had really shown me that I was just focusing too much on the larger picture and should just focus on the small stuff leading up to it. It was decided that we should just focus on the 3 images we were originally going to do and then make a Docker write-up. 

For next week, I plan to do more ISO creation attempts. After that, work more on the Wireguard script. 


### Week 3 (3/8/21 - 3/14/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Automatic VPN Script Draft
* Research for Network Resources
* ISO Creations Attempts 

The issue I encountered was that many ISO creations failed. Luckily, I have 2 new tools to try! Many of the creations failed due to it being not bootable anymore. I had attempted to make links for the network shares, but that failed also. Also, some personal issues set me back a little. 

In terms of skills acquired/strengthened, I was able to gain a much better understanding of ISO's. I was able to understand a few of the errors I was getting and was able to fix a few of them. I also learned to make desktop shortcuts in Linux. 

For next week, I plan to finish ISO creation and have network resources linked. Although, this might as be a stretch due to CCDC. 


## Sprint 3
### Week 1 (3/15/21 - 3/21/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Research for Network Resources
* ISO Creations Attempts 

The issue I encountered was that there was not a lot of time for me to work on stuff. This was a CCDC week and I had decided to not work too much on capstone this week. I did try a few iso attempts and they semi-worked. One was able to boot while the other just had a corrupted file somewhere. 

In terms of skills acquired/strengthened, I was learned a bit more about ISO creation. I think by next week I can have a working test VM. This VM will come with all the preinstalled tools and allow for a VPN connection. Due to CCDC, I shortened the workload. 

For next week I plan to create more ISO and connect with Duane about bringing up a nowire server to allow the VPN to work.


### Week 2 (3/22/21 - 3/28/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Successful ISO Creation!
 
The issues I encountered were my initial ISO creation failed due to a corrupted file. After a bit of troubleshooting, it was found that I was actually using a bad base ISO. After redownloading, the ISO started to work. 

In terms of skills acquired/strengthened, I was able to successfully create an ISO that includes the pre-installed tools. There was a lot of troubleshooting involved, but it was finally done! I learned a lot about making custom ISO's and strengthened my troubleshooting. 

For next week I plan to send out a test IDO for professors to try and use. There were a few other programs that I am looking to also install. 


### Week 3 (3/29/21 - 4/4/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Edited ISO
* ISO Sent Out To Professors
* Test ISO
 
The issues I encountered that a few of my attempts to edit the ISO had caused it to not work. ISO's are very delicate and every change needs to be documented to make sure things can be reversed.

In terms of skills acquired/strengthened, I was able to understand more of how a Linux ISO works. ISO installs are typically all automated and you don't know what is happening during the install. This week has shed some light on that process. 

For next week I plan to read the feedback from the professors and make plans for adjustments.



### Week 4 (4/5/21 - 4/11/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Edited ISO
* ISO UI Cleanup
* Read the Professor feedback

The issue I encountered was that some desktop icons I created were broken. I also had trouble finding one for Packet Tracer. My solution was to create working on the host Linux VM and transfer them to the ISO.

Again, like last week, the skills acquired/strengthened for this week was a better understanding of how Linux ISO's works. I learned about the "/etc/skel" folder for Linux ISO's also. It is the folder that you can put stuff in so that whenever a new user is created, all of the stuff within the folder will be copied to their desktop. 

For next week I plan to try and implement some professor feedback and more testing. 

## Sprint 4
### Week 1 (4/12/21 - 4/18/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Edited ISO
* Read the Professor feedback

The issue I encountered was that a few of the professors had reported seeing some issues with a few of the applications. I originally had some trouble replicating the issues but was able to replicate a few of them in the end. Although, with trying to replicate the problems I was able to find more problems to look into!

In terms of skills acquired/strengthened, I learned more about Linux troubleshooting. Most of the time I only troubleshooting Windows environments. Its always fun to further my troubleshooting abilities. 

For next week, I plan to install some new tools that professors have suggested. Continue editing the ISO and working out more kinks. 


### Week 2 (4/19/21 - 4/25/21)
Tasks completed:
* Met with Lily
* Submitted Capstone assignments.
* Edited ISO
* Installed New Tools
* Worked out a few kinks

The issues I encountered were similar to the beginning of the project. One of the tools, XRDP, just wasn't working. I had installed it a couple of ways, but finally, find the solution that worked on a blog post. Other than that, I had a few issues trying to fix kinks that I was able to overcome. 

In terms of skills acquired/strengthened, I had learned about connecting to Linux machines. I had originally thought that the only real ways to connect to a Linux machine were through SSH or VNC. I didn't know that you could actually RDP into a Linux machine. 

For next week, I plan to help Lily clean up the GitHub and further work out kinks. A few of the kinks arent OS breaking, but more quality of life upgrades. 

