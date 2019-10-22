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
            - [VPN setup](#vpn-setup)
    - [First time login](#first-time-login)
    - [Later logins](#later-logins)
    - [Setup of your Hunt Cloud environment](#setup-of-your-hunt-cloud-environment)
- [General tips once everything is in place](#general-tips-once-everything-is-in-place)
    - [Getting things done: Issuing commands](#getting-things-done-issuing-commands)
    - [Git (or rather Github)](#git-or-rather-github)
        - [Set user/email](#set-useremail)
- [Crude and unsorted tips](#crude-and-unsorted-tips)

<!-- markdown-toc end -->



# Preliminaries / paperwork
If you read this, you have hopefully allready secured access to the data. If not, refer to [this link](https://github.com/folkehelseinstituttet/mobagen/blob/master/README.md)
The genotype data store on Hunt Cloud are sensitive and thus need special access rights that must be in place before you can do anything. 
Also a Hunt Clod user agreement needs to be signed - (<todo: describe/link)

# Software and setup

The main source for setting up you connection is [on the official HuntCloud wiki](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect) 

When everything is done, you will have access to a linux environment where you have a lot of privileges (but not full superuser). You can install a lot of software, as well as access moba-data.

=======
When everything is donee, you will have access to a linux environment where you have a lot of privileges (but not as full superuser). You can install a lot of software, as well as access moba-data.
>>>>>>> 3252b8b996609bab846e75c1fd59e95f177ba7fe

## NIPH  preliminaries

Unless you are superuser/root on your machine, you will need help form one. 

Install OpenVPN client - but do not start it yet
For Linux you can simply follow instructions from Hunt
For Windows NHN PC - grab it from Software Center
(Deprecated: We used to have to Ask NHN to open UDP port 1149 - but it is now open for anyone trying to reach 129.241.176.121 )

Once this is done you will be able to follow the instructions on https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect . 

### Windows
After you have placed your .7z file, you should be able to unpack it by right-clicking it and using a ‘pakk ut’ kommand (assuming Norwegian as language)


And you can now skip to the First time login section!

### Linux (Ubuntu)
#### VPN setup
[The HuntCloud instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect)  will carry you all the way through, but if you find yourself with a clean Ubuntu, be prepared to install some of the programs. 

For example, you might have to do a 
* sudo apt-get install p7zip-full
in order to unpack your .7z file - as instructed by HuntCloud. 

The instructions also assume you have a network network icon but on a fresh Linux installation that might not be present.
* sudo apt install openvpn network-manager-openvpn-gnome 
installs the Network Manager, but you will need to  finish the install of nm-tray interactively. 

After having started the Network Connections, depending on you version there might be a
* + iconf for ADD new connection
* Private Key Password  could be called User key passwd

If multiple users could get access to the machine, some having no business getting to Moba data, also turn off the defaut sharing of the VPN (make available to other users )


## First time login
To clarify the [connection instructions](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect): You will actually log on twice, first to a entry-server (typically called yourlab-entry) - but you will not see MoBa data there. The entry-server is a security device giving you access to your real lab server - and this one will have Moba data.
Follow the instructions carefully, and unless you are really savvy - do everything as described.

Note that the install-instructions will help you set you account up such a way that you will not be conscious og the entry-server:  It will simply automatically send you right to the lab-server. But at first time login, you will have to change the password for both. 

## Later logins
The VPN connection you have been instructed to make will time out every 12 hours. This mean that you will have to reconnect (using your google authenticator everytime). Do note that if you have long-running sessions depending on vpn, they will crash.  Also, if you are working really late hours, it could be a could be a good idea to close/reopen the vpn now and then.

You are encouraged to follow the ssh instructions from https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect - permitting you to log into your Hunt Cloud Account/lab without password - unless your ubuntu machine is somehow shared. 

## Setup of your Hunt Cloud environment

When you get your fresh lab, it will be running on a clean Linux Ubuntu machine. You probably will need to install programs you need, many of those are made available but not installed by Hunt Cloud.

Use ‘which program’ to check if the _program_ (i.e snakemake) is already installed .
We have sudo privileges, but not for everything. If, for example you like to install snakemake , you would issue
* sudo apt install snakemake

Examples of Other programs you might need are (
* R
* ... _more items to come_ 


# General tips once everything is in place
Once logged into Hunt Cloud - here are some tips

## Getting things done: Issuing commands

Depending on how much of a graphical environment Use terminal byobu (terminal manager) . byobu lets you have multiple terminal windows based on one login. See https://help.ubuntu.com/community/Byobu for shortcuts. 

## Git (or rather Github)
If you use github or another repository for you files, you don’t want to type passwords all the time.
Check out [git instructions for huntcloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/git) for a description of what to do.

In addition (?) you might want to tell git who you are:

### Set user/email
The commands below assumes that you are using only on git server (for example github), with the same username for all repositories.
* $ git config --global user.email "you@fhi.no"
* $ git config --global user.name “yourGitName”
* Check that you did it right:  git config --global --list

Since you have set up SSH ident earlier ([git instructions for huntcloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/git) ), make sure you are using it - and not https when talking to github.
Here is an example of cloning (getting a local copy) of this wiki to a subdir of where you are.
* git clone git@github.com:folkehelseinstituttet/mobagen.wiki.git

Indeed, a wiki hosted by github is a repository also. If you wanted to clone the mobagen repository itself, the command would simply be 
* git clone git@github.com:folkehelseinstituttet/mobagen.wiki.git

# Crude and unsorted tips

(to be described) Use pip to 
create your own virtual environment (pip venv)
Install local snakemake



The directory structure
<to be described later, or rather elsewhere (some github wikipage)
 




