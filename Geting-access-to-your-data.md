This page is so much under construction - you should not even use it. Yet :-)

This page has currently been tested only for users working from within the infrastructure of the NIPH. Nevertheless, it could be useful for others as well. It us a wrapper on other info found for HuntCloud, but tries to be more tailored to use of the moba data. 
 
Most of the stuff here you will hopefully do only once - so follow the instructions closely - and help update them if they are outdated.

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Preliminaries / paperwork](#preliminaries--paperwork)
- [Software and setup](#software-and-setup)
    - [Extra instructons/precisions for computers on the NIPH network](#extra-instructonsprecisions-for-computers-on-the-niph-network)
        - [Windows](#windows)
            - [OpenVPN instructions (Windows)](#openvpn-instructions-windows)
            - [putty instructions (Windows)](#putty-instructions-windows)
        - [Linux (Ubuntu)](#linux-ubuntu)
            - [VPN setup](#vpn-setup)
    - [First time login](#first-time-login)
    - [Later logins](#later-logins)
    - [Setup of your Hunt Cloud environment](#setup-of-your-hunt-cloud-environment)
- [General tips once everything is in place](#general-tips-once-everything-is-in-place)
    - [Getting things done: Issuing commands](#getting-things-done-issuing-commands)
        - [Use _byobu_](#use-byobu)
    - [Git (or rather Github)](#git-or-rather-github)
        - [Set user/email](#set-useremail)
    - [Getting results out of HuntCloud](#getting-results-out-of-huntcloud)
    - [Python](#python)
    - [Crude and unsorted tips](#crude-and-unsorted-tips)
- [The directory structure](#the-directory-structure)

<!-- markdown-toc end -->



# Preliminaries / paperwork
If you read this, you have hopefully allready secured access to the data. If not, refer to [this link](https://github.com/folkehelseinstituttet/mobagen/blob/master/README.md)
The genotype data store on Hunt Cloud are sensitive and thus need special access rights that must be in place before you can do anything. 

Also a Hunt Clod user agreement needs to be signed - (<todo: describe/link>)

# Software and setup

The main source for setting up you connection is [on the official HuntCloud wiki](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect) . For Windows, and especially if you have a computer on the NIPH net, be sure to read the instructions below! The most important there is the instructions on how to sort out securities issues connected 
to not having admin-privileges on your computer. Therefor, these instructions might be relevant for others labs as well.

When everything is done, you will have access to a linux environment where you have a lot of privileges (but not full superuser). 


## Extra instructons/precisions for computers on the NIPH network

Unless you are superuser/root on your computer, you will need help from one. And that will most probably be the case if you have a NIPH owned Windows computer.

Start with credential related items of [HuntCloud instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect) until you have set up your Google Authenticator. 
The app _Signal_ does not need to have access to everything on your phone. 

You can also start preparing for the big day now, but without the authenticator you won't get very far. 

### Windows 

Open the Software center and install the following:

* putty  (more instructions below)
* OpenVPN client see the section below - you might not even see it in Software Center
* MobaXterm (not available but might be described later. It has nothing to do with the Moba data btw ... 


_(Deprecated? We used to have to Ask NHN to open UDP port 1149 - but it is now open for anyone trying to reach 129.241.176.121 )_



#### OpenVPN instructions (Windows)

If you cannot see the OpenVPN client on the Software Center, contact the IT Helpdesk and ask for access. (necessary as October 2019)

[The HuntCloud instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect)  will carry you most of  the way through, but here are a couple of tricks that will save you time.


After you have gotten your username.7z file as per Hunt Cloud instructions, you should be able to unpack it by right-clicking it and using the ‘pakk ut’ command (assuming Norwegian as language). The username.ovpn is used to configure OpenVPN.

However, only someone with admin privileges can import that file - and they might make you open a helpdesk-ticket.
What I did was to say I needed admin-access to set up the VPN, and then gave them remote access to my computer. 
As soon as they have imported the file, you can manage the rest yourself. 

Remember that you will see two usernames: 
1. The username that you will use every time you set up a VPN connection, and where the Google Authenticator will give you a new passord every 30 seconds or so.
2. The username with the passphrase (see instructions) and that will be saved since it won't change.


From here, you will be able to follow the instructions on [how to connect to Hunct Cloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect) . 

#### putty instructions (Windows)

Here is  a list over putty parameters you might want to set
* Hostname (mandatory, and described in 'How to Connect')
* Data menu (under Connection)

  * Auto-login username (saves you from typing your name)
  * Terminal-type string putty-256color (if not your F1-F12 keys will not work once logged in)
* Make sure to save you work (on the Session tab) - and give it a sensible name if you are using multiple vpns.

You should now able to open a _putty_ terminal window, and can skip the Linux part below and go right to the [first time login](#First-time-login) section.

If you are new to putty, note that copy/paste between a putty and windows window is not that obvious: See https://www.techwalla.com/articles/how-to-copy-paste-in-putty .

### Linux (Ubuntu)

Install the OpenVPN client if necessary.


#### VPN setup
[The HuntCloud connection instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect)  will carry you all the way through, but if you find yourself with a clean Ubuntu, be prepared to install some of the programs. 

For example, you might have to do a 
* sudo apt-get install p7zip-full
in order to unpack your .7z file - as instructed by HuntCloud. 

The instructions also assume you have a network network icon but on a fresh Linux installation that might not be present.
* sudo apt install openvpn network-manager-openvpn-gnome 
installs the Network Manager, but you will need to  finish the install of nm-tray interactively. 

After having started the Network Connections, depending on you version there might be a
* a + icon to ADD new connection
* Private Key Password  could be called User key passwd

If multiple users could get access to the machine, some having no business getting to Moba data, also turn off default sharing of the VPN (make available to other users )



## First time login
Regardless of your OS, you are now finally ready to connect!
To clarify the [connection instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect): You will actually log on twice, 
1. An _entry_ server
2. The lab. 

The entry-server (typically called yourlab-entry) - does not have Moba-data. It is mostly a security device giving you access to your real lab server - and this one will have Moba data.

Follow the remaning [The HuntCloud connection instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect) carefully.

These instructions can be used to set up a VPN connection from different computers/environments. However, only one such VPN channel can be active at a given time for a particular user- when you create a second connection, the first one will automatically disconnect.


## Later logins
The VPN connection you made will terminate 
* Every 12 hours. 
* If you create another connection with the same username/credentialname - even from another machine
* If your computer goes in hibernation/sleep

This mean that you will have to reconnect (using your google authenticator again). 
Do note that if you have long-running sessions depending on vpn, they will crash and that's why you want to use [byobu](#use-byobu)

## Setup of your Hunt Cloud environment

When you get your fresh lab, it will be running on a clean Linux Ubuntu machine. You probably will need to install programs you need, many of those are made available but not installed by Hunt Cloud.

Use ‘which program’ to check if the _program_ (i.e snakemake) is already installed .
We have sudo privileges, but not for everything. If, for example you like to install snakemake , you would issue
* sudo apt install snakemake

Examples of Other programs you might need are (
* R
* poppler-utils (will for example let you view the text part of pdf with _less_ (a replacement for _more_)
* ... _more items to come_ 


# General tips once everything is in place
Once logged into Hunt Cloud - here are some tips

## Getting things done: Issuing commands

### Use _byobu_
Depending on how much of a graphical environment Use terminal _byobu_ (a terminal manager) . byobu lets you 
* Have multiple terminal windows based on one login. See https://help.ubuntu.com/community/Byobu for shortcuts. 
* If your vpn falls down, and you reconnect - just open a new session and run byobu - it will put you rigt back where you were. 
* Byobu vill actually remember windows and commands started within it. Use F2 to create new windows + F8 to give them sensible names: And you have a little development environment set up.
* If you switch between large and small screens, ALT-F6 will re-size to the current size of your screen.

## Git (or rather Github)
If you use github or another repository for you files, you don’t want to type passwords all the time.
Check out [git instructions for huntcloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/git) for a description of what to do.

In addition (?) you might want to tell git who you are:

### Set user/email
The commands below assumes that you are using only on git server (for example github), with the same username for all repositories.
* git config --global user.email "you@fhi.no"
* git config --global user.name “yourGitName”
* Check that you did it right:  git config --global --list

Since you have set up a SSH ident earlier ([git instructions for huntcloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/git) ), make sure you are using it when talking to github (as opposed to https urls)
Here is an example of cloning (getting a local copy) of this wiki to a local directory.
* git clone git@github.com:folkehelseinstituttet/mobagen.wiki.git

(Indeed, a wiki hosted by github is a repository also... If you wanted to clone the mobagen repository itself, the command would simply be 
* git clone git@github.com:folkehelseinstituttet/mobagen.wiki.git )

## Getting results out of HuntCloud

**NEVER use these methods to export sensitive data. You have signed an agreement where you have promised not do. When in doubt, just don't do it. You could cause a lot of problems for yourself and your lab**

For linux - see the Hunt cloud info on [sshfs](https://gitlab.com/huntgenes/hunt-cloud-community/blob/master/docs/working-in-your-lab/technical-tools/sshfs.md). Note (valid 29.10.2019):  The -o part is not necessary on Ubuntu . 


For windows, see https://codeyarns.com/2018/05/03/how-to-mount-remote-directory-on-windows-using-sshfs-win/ 



## Python 
Setting up a 'virtual environment' might be a good idea, see https://linoxide.com/linux-how-to/setup-python-virtual-environment-ubuntu/ for details. Here is a short list of commands to avoid reading the whole description

* python3 -m venv project\_env  (it will create a local subdir called project\_env, you might want to use a name that reflects your project (I use Qc.py.venv).  This environment should be placed on a directory shared  by the team that collaborates. 
* source qc.pyenv/bin/activate  to start using it (you will see your prompt change to reflect that you are using it)



(to be described) Use pip to 
create your own virtual environment (pip venv)
## Crude and unsorted tips


# The directory structure

to be described later.
 




