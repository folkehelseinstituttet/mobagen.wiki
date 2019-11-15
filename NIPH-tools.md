This page describes some of the tools in use in the MoboGenetics group of the NIPH - it's main purpose is to help new team members to set up their environment. 
It might or might not contain useful tips for you.
<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [mobaXterm](#mobaxterm)
- [byobu](#byobu)
- [Git (or rather Github)](#git-or-rather-github)
    - [Set user/email](#set-useremail)
- [Python](#python)
    - [Modules](#modules)
        - [pip freeze ouput](#pip-freeze-ouput)

<!-- markdown-toc end -->


# mobaXterm
mobaXterm has nothing to do with Moba, but it lets you display X11 graphics on your local PC if you are running Windows. 
As of writing, it is not installable on your NHN pc without admin-privileges. 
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

* snakemake is o   # our main workflow tool. Need new version in order to get stuff like reporting
* Jinja2 for reporting through snakemake
* pygraphviz for reporting
* networkx for reporting
* pandas numbers and statistics
* plotnine for plotting ggplot-style
* PyYAML yaml parser


### pip freeze ouput
This is a fast and dirty pip freeze command from 2019.11.06 . NOT complete. Laters we will typically have 
appdirs==1.4.3
attrs==19.3.0
certifi==2019.9.11
chardet==3.0.4
ConfigArgParse==0.15.1
datrie==0.8
decorator==4.4.1
docutils==0.15.2
gitdb2==2.0.6
GitPython==3.0.4
idna==2.8
importlib-metadata==0.23
Jinja2==2.10.3
jsonschema==3.1.1
MarkupSafe==1.1.1
more-itertools==7.2.0
networkx==2.4
numpy==1.17.3
pandas==0.25.2
psutil==5.6.3
pygraphviz==1.5
pyrsistent==0.15.5
python-dateutil==2.8.0
pytz==2019.3
PyYAML==5.1.2
ratelimiter==1.2.0.post0
requests==2.22.0
six==1.12.0
smmap2==2.0.5
snakemake==5.7.4
urllib3==1.25.6
wrapt==1.11.2
zipp==0.6.0
