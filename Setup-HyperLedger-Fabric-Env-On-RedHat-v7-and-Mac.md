Document steps on Git, if have account and more rich UI experience, please access - https://github.com/luyisa/Notes/wiki/Setup-HyperLedger-Fabric-Env-On-RedHat-v7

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
# Install Docker
***
1. `# yum -y install lvm2 device-mapper device-mapper-persistent-data device-mapper-event device-mapper-libs device-mapper-event-libs`
2. `wget https://download.docker.com/linux/centos/docker-ce.repo -O /etc/yum.repos.d/docker-ce.repo`
3. Two repo files will be download, delete the smaller one, rename the larger one to 'docker-ce.repo'<br/>
` yum list docker-ce --showduplicates | sort -r` <br/>
`yum install docker-ce-<VERSION STRING>`<br/>
4. Start docker
> `systemctl enable docker`<br/>
> `systemctl start docker`<br/>
5. Install EPEL repository
`yum install epel-release`<br/>
6. Install python pip
`yum install -y python-pip`<br/>
7. Install docker-compose by pip
`pip install docker-compose`<br/>
 
Reference Link: 
> https://docs.docker.com/install/linux/docker-ce/centos/#upgrade-docker-ce
> https://www.linuxhelp.com/how-to-install-docker-compose-on-centos-7/


***
# Install GO
***
1. `curl -LO https://storage.googleapis.com/golang/go1.10.3.linux-amd64.tar.gz`<br/>
2. Cope this tar into '/usr/local', and extract<br/>
`tar -C /usr/local -xzf go1.10.3.linux-amd64.tar.gz`
3. Add into Env<br/>
`export PATH=$PATH:/usr/local/go/bin` or add into system profile <br/>
`vi ~/.bash_profile`

Reference Link: https://golang.org/doc/install?download=go1.10.3.linux-amd64.tar.gz


***
Install NodeJS

***
1. Extract and install prerequisite
`yum install gcc gcc-c++`
2. Upgrade gcc version
> `wget http://ftp.gnu.org/gnu/gcc/gcc-7.1.0/gcc-7.1.0.tar.gz`<br/>
> `tar -xvf gcc-7.1.0.tar.gz`<br/>
> `cd gcc-7.1.0`<br/>
> `./contrib/download_prerequisites`<br/>
> ` mkdir gcc-make-7.1.0`<br/>
> `cd gcc-make-7.1.0`<br/>
> `../configure -enable-checking=release -enable-languages=c,c++ -disable-multilib`<br/>
3. Install Nodejs
> Add the NodeSource repository to our system `curl -sL https://rpm.nodesource.com/setup_8.x | sudo bash -`<br/>
> `yum install nodejs`<br/>
> Check version of NodeJS and NPM


***
# Install Hyperledger Fabric
***
1. Install Git `yum install git`
2. 'git clone -b master https://github.com/hyperledger/fabric-samples.git'
3. Follow this guide for the further study <br/>
   - http://hyperledger-fabric.readthedocs.io/en/latest/build_network.html
4. For Mac, in order to install sample network docker images, short URI link can't be used on inner PC, please use long link to replace <br/>
` <$ curl -sSL http://bit.ly/2ysbOFE | bash -s 1.2.0> 
-->>>
 <$ curl -sSL https://raw.githubusercontent.com/hyperledger/fabric/release-1.2/scripts/bootstrap.sh | bash -s 1.2.0 1.2.0 0.4.10`
   - Reference Link: https://zhuanlan.zhihu.com/p/41049472



