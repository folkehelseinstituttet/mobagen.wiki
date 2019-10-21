This page is so much under construction - you should not even use it. Yet :-)

Assuming that you are working at/from FHI/NIPH here are what you need to do to connect and use Hunt Cloud. You will probably do this only once - so follow the instructions closely - and help update them if they are outdated. https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect describes the steps needed to access data - but described more in detalis as every new member of the team struggles here. 



Preliminaries / paperwork 
The genotype data store on Hunt Cloud are sensitive and thus need special access rights that must be in place before you can do anything. 
A  Hunt Clod user agreement needs to be signed and approved by the ‘project  owner’ - in our case this is Øyvind.

Software and setup
This is based on the official docs found at https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect . 

When all is done, you will have access to a linux environment where you have superuser privileges. Meaning you can install software from the internet, as well as access moba-data.
Special notes:
Signal: I did allow it to read my contacts, but not to become my default sms . I don’t think anyone of these are necessary



NIPH  preliminaries


Install OpenVPN client - but do not start it yet
For Linux you can simply follow instructions from Hunt
For Windows NHN PC - grab it from Software Center
(Deprecated: We used to have to Ask NHN to open UDP port 1149 - but it is now open for anyone trying to reach 129.241.176.121 )

Once this is done you will be able to follow the instructions on https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect . 

Windows
After you have placed your .7z file, you should be able to unpack it by right-clicking it and using a ‘pakk ut’ kommand (assuming Norwegian as language)
<SHOWSTOPPER>: You are not ‘enough administrator’ to complete the description.
Linux (Ubuntu)
VPN setup
You might have to do a “sudo apt-get install p7zip-full” in order to unpack your .7z file
unpacking: p7zip -d theFileHuntCloudSentYou.7z
if you have no network icon (sudo apt install openvpn network-manager-openvpn-gnome 
and then finish the install of (nm-tray)
After having started the Network Connections
+ iconf for ADD new connection
Private Key Password  was called User key passwd
also turned off the defaut (make available to other users )

First time login:
To clarify the readme instructions: You will log on twice, 
first to a entry-server (might be called harvest-entry) - having no MoBa data
From there to another server - this one with data.
Later logins
The VPN connection you have made will time out every 12 hours. This mean that you will have to reconnect (using your google authenticator). Do note that if you have long-running sessions depending on vpn, they will crash. Also, if you are working really late hours, it could be a could be a good idea to close/reopen the vpn now and then.


Also you are encouraged to follow the ssh instucttions from https://gitlab.com/huntgenes/hunt-cloud-community/wikis/how-to-connect - permitting you to log into your Hunt Cloud Account/lab without password.


Setup of your Hunt Cloud environment

Software to install if not there
Use ‘which program’ to check if the program (i.e snakemake) is already installed .
We have sudo privileges, but not for everything.
snakemake
sudo apt install snakemake
Github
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



General tips
Once logged into Hunt Cloud - here are some tips
Use terminal byobu (terminal manager) . https://help.ubuntu.com/community/Byobu for shortcuts


(to be described) Use pip to 
create your own virtual environment (pip venv)
Install local snakemake



The directory structure
<to be described later, or rather elsewhere (some github wikipage)
 




