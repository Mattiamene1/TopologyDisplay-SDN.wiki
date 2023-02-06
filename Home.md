## About
Univerity of Trento, Softwarized And Virtualized Mobile Networks

### Student
Mattia Meneghin[210561]

### Project idea
Display different layout of networks topology

### Goal
To provide an interactive display of the topology of an SDN network
- Exploit RYU Northbound RestAPI to retrieve the topology-related information
- Identify a proper graphical library to enable to display and interact with the network
- If possible, make it working and updated in realtime

## VM Configuration
- Host OS Ubuntu 22.10
- Download the Comnetsemu package from [here]( https://www.granelli-lab.org/researches/relevant-projects/comnetsemu-labs)
- Connect locally via ssh, [guide](https://dev.to/developertharun/easy-way-to-ssh-into-virtualbox-machine-any-os-just-x-steps-5d9i) 
- In local terminal type `ssh -p 3022 comnetsemu@127.0.0.1`
- Use **username** : comnetsemu, password: **comnetsemu**
- Rename the Virtualbox VM with **ComnetsemuVM**

## Building and running comnetsemu using multipass
**Install Multipass**: `sudo snap install multipass`
- Run `multipass launch 20.04 --name ComnetsemuVM`
- `multipass shell ComnetsemuVM`

### Run the script
- Open a shell of Comnetsemu from multipass
- `sudo mn -c`
- Move to the git folder where this repo is cloned
- `ryu-manager topology.py`
- Open **another** shell instance of Comnetsemu using Multipass
- Move to the git folder
- `git pull origin main`
- `sudo python3 namefile.py`