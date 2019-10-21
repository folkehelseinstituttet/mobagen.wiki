This page is so much under construction - you should not even use it. Yet :-)

This page has currently been tested only for users working from within the infrastructure of the NIPH. Nevertheless, it could be useful for others as well. It us a wrapper on other info found for HuntCloud, but tries to be more tailored to use of the moba data. 
 
Most of the stuff here you will hopefully do only once - so follow the instructions closely - and help update them if they are outdated.

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Preliminaries / paperwork](#preliminaries--paperwork)
- [Software and setup](#software-and-setup)
    - [NIPH  preliminaries](#niph--preliminaries)
        - [Windows](#windows)
        - [Linux (Ubuntu)](#linux-ubuntu)
    - [First time login](#first-time-login)
    - [Later logins](#later-logins)
    - [Setup of your Hunt Cloud environment](#setup-of-your-hunt-cloud-environment)
- [General tips once everything is in place](#general-tips-once-everything-is-in-place)
    - [Issuing commands](#issuing-commands)
- [Git (or rather Github)](#git-or-rather-github)
- [Crude and unsorted tips](#crude-and-unsorted-tips)

<!-- markdown-toc end -->



# Preliminaries / paperwork
If you read this, you have hopefully allready secured access to the data. If not, refer to [this link](https://github.com/folkehelseinstituttet/mobagen/blob/master/README.md)
The genotype data store on Hunt Cloud are sensitive and thus need special access rights that must be in place before you can do anything. 
Also a Hunt Clod user agreement needs to be signed - (<todo: describe/link)

# Software and setup

The main source for setting up you connection is [on the official HuntCloud wiki](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect) 
When everything is donee, you will have access to a linux environment where you have a lot of privileges (but not full superuser). You can install a lot of software, as well as access moba-data.


## NIPH  preliminaries

If you are not superuser/root on your machine, you will need help form one. 

Install OpenVPN client - but do not start it yet
For Linux you can simply follow instructions from Hunt
For Windows NHN PC - grab it from Software Center
(Deprecated: We used to have to Ask NHN to open UDP port 1149 - but it is now open for anyone trying to reach 129.241.176.121 )

Once this is done you will be able to follow the instructions on https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect . 

### Windows
After you have placed your .7z file, you should be able to unpack it by right-clicking it and using a ‘pakk ut’ kommand (assuming Norwegian as language)
<SHOWSTOPPER>: You are not ‘enough administrator’ to complete the description.


### Linux (Ubuntu)
VPN setup
You might have to do a “sudo apt-get install p7zip-full” in order to unpack your .7z file
unpacking: p7zip -d theFileHuntCloudSentYou.7z
if you have no network icon (sudo apt install openvpn network-manager-openvpn-gnome 
and then finish the install of (nm-tray)
After having started the Network Connections
+ iconf for ADD new connection
Private Key Password  was called User key passwd
also turned off the defaut (make available to other users )


## First time login
To clarify the readme instructions: You will log on twice, 
first to a entry-server (might be called harvest-entry) - having no MoBa data
From there to another server - this one with data.
## Later logins
The VPN connection you have made will time out every 12 hours. This mean that you will have to reconnect (using your google authenticator). Do note that if you have long-running sessions depending on vpn, they will crash. Also, if you are working really late hours, it could be a could be a good idea to close/reopen the vpn now and then.


Also you are encouraged to follow the ssh instucttions from https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect - permitting you to log into your Hunt Cloud Account/lab without password.


## Setup of your Hunt Cloud environment

Software to install if not there
Use ‘which program’ to check if the program (i.e snakemake) is already installed .
We have sudo privileges, but not for everything.
snakemake
sudo apt install snakemake


# General tips once everything is in place
Once logged into Hunt Cloud - here are some tips

## Issuing commands

Depending on how much of a graphical environment Use terminal byobu (terminal manager) . https://help.ubuntu.com/community/Byobu for shortcuts

# Git (or rather Github)
If you use github (and you should), you don’t want to type passwords all the time.

https://github.com/SelectionPredisposed/Help/wiki/Hunt-Configuration takes you through this (might be moved).
You will get error messages while running sh -T git@github.com
The authenticity of host '[ssh.github.com]:443 ([192.30.253.122]:443)' can't be established.
RSA key fingerprint is SHA256:nThbg6kXUpJWGl7E1IGOCspRomTxdCARLviKw6E5SY8.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[ssh.github.com]:443,[192.30.253.122]:443' (RSA) to the list of known hosts.
Hi Gutorm! You've successfully authenticated, but GitHub does not provide shell access.

Seems like the .ssh/config file only needs the first two lines of 
Host github.com
  Hostname ssh.github.com
  Port 443
  RSAAuthentication yes 
  IdentityFile ~/.ssh/id_rsa


(CHECK: Are the two final lines necessary?)

Set user/email
$ git config --global user.email "you@fhi.no"
$ git config --global user.name “yourGitName”
Check that you did it right:  git config --global --list



(Todo: Also check https://help.github.com/en/articles/connecting-to-github-with-ssh i was able to set this up under ubuntu - but have not done it yet on Huntcloud)

Since you have set up SSH ident earlier, make sure you are using it, and not https when talking to github. Here is an example of cloning (getting a local copy) of the repository SelectionPredisposed/mobaGenetics-qc to a subdir of where you are.

git clone git@github.com:SelectionPredisposed/mobaGenetics-qc.git
if you are into heavy wiki/documentation editing, the wiki can also be cloned, having a repository like SelectionPredisposed/mobaGenetics-qc.wiki


# Crude and unsorted tips

(to be described) Use pip to 
create your own virtual environment (pip venv)
Install local snakemake



The directory structure
<to be described later, or rather elsewhere (some github wikipage)
 




