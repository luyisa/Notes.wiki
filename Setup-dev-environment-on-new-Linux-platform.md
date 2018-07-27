
***
## Install yum and update its repository
***

Note all the steps to setup one dev environment on new Linux platform.

1. Uninstall yum of the new Linux os: <br/>
`rpm -qa|grep yum|xargs rpm -e --nodeps`<br/>
And check if the yum has been uninstall clean:<br/>
`rpm -qa|grep yum`<br/>

2. Download required yum and all its related rpm packages:<br/>
> `wget http://mirrors.163.com/centos/7.5.1804/os/x86_64/Packages/yum-3.4.3-158.el7.centos.noarch.rpm`<br/>
> `wget http://mirrors.163.com/centos/7.5.1804/os/x86_64/Packages/yum-metadata-parser-1.1.4-10.el7.x86_64.rpm`<br/>
> `wget https://mirrors.edge.kernel.org/centos/7.5.1804/os/x86_64/Packages/yum-plugin-fastestmirror-1.1.31-45.el7.noarch.rpm`<br/>

3. Install yum and related rpm packages:<br/>
`rpm -ivh yum-*`<br/>

4. Get Redhat repository:<br/>
`wget http://mirrors.163.com/.help/CentOS7-Base-163.repo`<br/>

5. Modify repo file with the correct OS version:<br/>
`vim CentOS7-Base-163.repo` <br/>
and type replace code to change all $releasever to correct version number under vim mode:<br/>
`:1,$s/$releasever/7.5.1804/g`<br/>

6. Cope 'CentOS7-Base-163.repo' to '/etc/yum.repos.d'

7. Use `yum repolist` to check current repolist

8. Use `yum clean all` and `yum makecache` to clean and rebuild 

***
## Install Python 3.6
***

1. Install python required libs:<br/>
> `yum install openssl-devel bzip2-devel expat-devel gdbm-devel readline-devel sqlite-devel openssl-static xz lzma xz-devel tk-devel`<br/>

2. Install compiler - g++ gcc:<br/>
`yum install gcc g++`

3. Compile and make python source code:<br/>
`./configure --prefix=/usr/python`<br/>
`make`<br/>
`make install`<br/>

Finish the installation of python 3.6.

***
## Set python version from v2.7.5 to v3.6
***

1. Python 2.7.5 and Python 3.6 both exist on linux os, as Python 2.7.5 is required and installed by yum, but I need python 3.6, so need to add soft link to direct to python v3.6.<br/>
> `cd /usr/bin`<br/>
> `ll python*`<br/>
> `mv /usr/bin/python /usr/bin/python.bak`<br/>
> `ln -s /usr/python/bin/python3 /usr/bin/python`<br/>

2 As yum required python 2.7.5, so we should change:<br/>
`vi /usr/bin/yum` -> change '/usr/bin/python' to '/usr/bin/python2' <br/>
`vi /usr/libexec/urlgrabber-ext-down` -> change '/usr/bin/python' to '/usr/bin/python2'<br/>


***
## PIP can't be recognized 
***
pip has been installed with python, but can't be recognized by system, the root cause is re-compilation of python, the new installed python is not under '/usr/bin' and haven't been added into $PATH.
1. `vi ~/.bashrc`<br/>
Add path of new python into $PATH:<br/>
`export PATH=/usr/python/bin:$PATH`<br/>
Execute source to refresh right now:<br/>
`source ~/.bashrc`

2. `vi /etc/profile`<br/>
Modify 'export PATH' line, add python bin dir into this line.<br/>


***
## Kinds of linux shells 
***
1. The commands to check current shell:<br/>
`echo $SHELL`<br/>
`ps |grep $$ |awk '{print $4}'`<br/>
`echo $0`<br/>
`env |grep SHELL`<br/>
and so on...
2. Bash, tcsh, zsh, ksh and ...
??? zsh is the best one?? advantage??? 