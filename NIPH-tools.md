This page describes some of the tools in use in the MoboGenetics group of the NIPH - it's main purpose is to help new team members to set up their environment. 
It might or might not contain useful tips for you.
<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Windows client side software](#windows-client-side-software)
    - [openVPN](#openvpn)
    - [putty](#putty)
    - [X2Go](#x2go)
        - [Mounting you home directory](#mounting-you-home-directory)
        - [Enhancing the terminal](#enhancing-the-terminal)
        - [Bugs/workarounds](#bugsworkarounds)
            - [Cut'n paste stops working between PC and HuntCloud lab](#cutn-paste-stops-working-between-pc-and-huntcloud-lab)
            - [Cannot reconnect](#cannot-reconnect)
    - [(mobaXterm)](#mobaxterm)
- [byobu](#byobu)
- [Git (or rather Github)](#git-or-rather-github)
    - [Set user/email](#set-useremail)
- [Python](#python)
    - [Modules](#modules)
        - [pip freeze ouput](#pip-freeze-ouput)

<!-- markdown-toc end -->

# Windows client side software
You will need some extra software on the client side in order to
display graphics, or even a browser. Here are a couple of suggestions

As of 3.3.2020, these programs are available on the NIPH Software
Center, but not visible to everybody. You will need to get access.

## openVPN 
Mentioned in the [Getting access to your data](Getting-access-to-your-data) page.

## putty 
Might be necessary before you get your X2Go set up. Mentioned in the [Getting access to your data](Getting-access-to-your-data) page.


## X2Go
[X2Go](#x2go) uses the X-server on HuntCloud to display graphics to
it's client counterpart on the windows machine. It also is very robust
when it comes to connection loss - as you will experience when the VPN
connection times out.

It is available on FHI/NIPH from the Software Center, but install issues have been reported (let Gutorm know if it works smoothly for you so he can remove this warning :-)  
See
https://gitlab.com/huntgenes/hunt-cloud-community/wikis/X2Go#set-up-your-local-computer
for installation. (If you use the old harvest server, note that
harvest-home holds the ip address 10.5.5.21 which deviate slightly
from the guide (the guide says 10.5.5.12))

In addition to what is stated in the setup-guide, you might want to do the following:

### Mounting you home directory 
On the Share folder (in Norwegian "Delte mapper"), select one or more paths available on your local machine. Do **not** mount shared FHI resources like F: or H:
Checking automount will make those folders available for every session - making it easy to get data into and out of your lab. 

Do not forget that *you are responsible for keeping sensitive data within HuntCloud*: This can never be stressed enough.

* `mount | grep x2go` will show you the not-so-obvious path were the windows-directory is mounted on the lab-server.
* In order to access it easily, create a soft link to the path you just found. The command would be something like  `ln -s /tmp/.x2go-you/media/disk/_cygdrive_C_Users_YOU_DOCUME1 ~/windowsMyDocuments`

### Enhancing the terminal
X2Go gives you a terminal-window `xterm` without scrollbars. Here is an minimal ~/.Xdefaults file that will give you a scrollbar, and that serves as an example of properties you can set for `xterm`

	xterm*background: black
	xterm*foreground: white
	xterm*loginShell: true
	xterm*scrollBar: true
	xterm*rightScrollBar: true
	xterm*saveLines: 50000
	xterm*jumpScroll: true
	xterm*scrollTtyOutput: false
	xterm*scrollKey: true
	xterm*alwaysUseMods: true
	xterm*metaSendsEscape: true
	xterm*utf8Title: true
	
### Bugs/workarounds
#### Cut'n paste stops working between PC and HuntCloud lab
It seems this happens after a vpn drop. Disconnecting/reconnecting the session seems to helps. Since vpn times out ever 12 (?) you should explicitly disconnect the X2Go session (there is a button for that) at the end of the day.

You might also try to put something on the copy buffer on both side, it is claimed to help (but has not yet worked for me)

#### Cannot reconnect
I usually use the de-connect when I leave for the day - this is to
avoid that closed vpn confuses x2go. Once in a while, you will need to
restart x2go on the PC side. It's probably best to close x2go all
together.

## (mobaXterm)
x2go (see above) which gives faster graphical output.
'mobaXterm' has nothing to do with Moba, but it lets you display X11 graphics on your local PC if you are running Windows. 
This section migth be removed if the test works out well.

As writing, it is not installable on your NHN pc without admin-privileges. 
https://gitlab.com/huntgenes/hunt-cloud-community/-/wiki_pages/mobaxterm gives a good description on how to install it - but there are two ticks needed to make it work:

* The ip-adress you need to use is not 10.5.5.12, but rather the one of your entry-server (for harvest-home it is 10.5.5.11)
* when doing a ssh to your lab from your entry-server, enable X11 forwarding: _ssh -X home_

This will for example let you 
* look at pdf-documents with _xpdf_ (xpdf is an X11 program)
* See snakemake dependencies through _snakemake --dag | display_ (_display_ needs to know where to display the graph)


# byobu
You will be issuing a lot of shell commands, so use _byobu_ (a terminal manager) for issuing shell commands. byobu lets you 
* Have multiple terminal windows based on one login. See https://help.ubuntu.com/community/Byobu for shortcuts. 
* If your vpn falls down, and you reconnect - just open a new session and run byobu - it will put you rigt back where you were. 
* Byobu vill actually remember windows and commands started within it. Use F2 to create new windows + F8 to give them sensible names: And you have a little development environment set up.
* If you switch between large and small screens, ALT-F6 will re-size to the current size of your screen.



# Git (or rather Github)
If you use github or another repository for you files, you don’t want to type passwords all the time.
Check out [git instructions for huntcloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/git) for a description of what to do.

In addition you might want to tell git who you are, once and for all


## Set user/email
The commands below assumes that you are using only on git server (for example github), with the same username for all repositories.
* git config --global user.email "you@fhi.no"
* git config --global user.name “yourGitName”
* Check that you did it right:  git config --global --list

Since you have set up a SSH ident earlier ([git instructions for huntcloud](https://gitlab.com/huntgenes/hunt-cloud-community/wikis/git) ), make sure you are using it when talking to github (as opposed to https urls)
Here is an example of cloning (getting a local copy) of this wiki to a local directory.
* git clone git@github.com:folkehelseinstituttet/mobagen.wiki.git

(Indeed, a wiki hosted by github is a repository also... If you wanted to clone the mobagen repository itself, the command would simply be 
* git clone git@github.com:folkehelseinstituttet/mobagen.wiki.git )


# Python 

Python is used a lot, and it has lots of libraries that needs to be in sync. 
Setting up a 'virtual environment' might is a good idea, see https://linoxide.com/linux-how-to/setup-python-virtual-environment-ubuntu/ for details. Here is a short list of commands to avoid reading the whole description


* python3 -m venv project\_env  (it will create a local subdir called project\_env, you might want to use a name that reflects your project (I use Qc.py.venv).  This environment should be placed on a directory shared  by the team that collaborates. 
* source qc.pyenv/bin/activate  to start using it (you will see your prompt change to reflect that you are using it)

## Modules
See  https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/ for installing modules.

Some of the modules and the reason for why they are installed

* snakemake is our main workflow tool. Need new version in order to get stuff like reporting
* Jinja2 for reporting through snakemake
* pygraphviz for reporting
* networkx for reporting
* pygments for reporting
* pandas numbers and statistics
* plotnine for plotting ggplot-style
* PyYAML yaml parser


### pip freeze ouput
This is a fast and dirty pip freeze command from 2019.12.19 . NOT necessarily complete. Laters we will might have som more documentations, ... or not.

appdirs==1.4.3
attrs==19.3.0
certifi==2019.9.11
chardet==3.0.4
ConfigArgParse==0.15.1
cycler==0.10.0
datrie==0.8
decorator==4.4.1
descartes==1.1.0
docutils==0.15.2
gitdb2==2.0.6
GitPython==3.0.4
idna==2.8
importlib-metadata==0.23
Jinja2==2.10.3
jsonschema==3.1.1
kiwisolver==1.1.0
MarkupSafe==1.1.1
matplotlib==3.1.1
mizani==0.6.0
more-itertools==7.2.0
networkx==2.4
numpy==1.17.3
palettable==3.3.0
pandas==0.25.2
patsy==0.5.1
plotnine==0.6.0
psutil==5.6.3
Pygments==2.4.2
pygraphviz==1.5
pyparsing==2.4.5
pyrsistent==0.15.5
python-dateutil==2.8.0
pytz==2019.3
PyYAML==5.1.2
ratelimiter==1.2.0.post0
requests==2.22.0
scipy==1.3.2
six==1.12.0
smmap2==2.0.5
snakemake==5.7.4
statsmodels==0.10.1
urllib3==1.25.6
wrapt==1.11.2
zipp==0.6.0
