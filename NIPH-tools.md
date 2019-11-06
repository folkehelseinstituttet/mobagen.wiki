This page describes some of the tools in use in the MoboGenetics group of the NIPH - it's main purpose is to help new team members to set up their environment. 
It might or might not contain useful tips for you.
<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [mobaXterm](#mobaxterm)
- [byobu](#byobu)
- [Git (or rather Github)](#git-or-rather-github)
    - [Set user/email](#set-useremail)
- [Python](#python)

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

(This section will be rewritten real soon(t) to use pip freeze and a list of requirement files (as described in https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/ )

In the mean-time

* python3 -m venv project\_env  (it will create a local subdir called project\_env, you might want to use a name that reflects your project (I use Qc.py.venv).  This environment should be placed on a directory shared  by the team that collaborates. 
* source qc.pyenv/bin/activate  to start using it (you will see your prompt change to reflect that you are using it)


