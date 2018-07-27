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
Install Docker
***
1. `# yum -y install lvm2 device-mapper device-mapper-persistent-data device-mapper-event device-mapper-libs device-mapper-event-libs`
2. `wget https://download.docker.com/linux/centos/docker-ce.repo -O /etc/yum.repos.d/docker-ce.repo`
3. 