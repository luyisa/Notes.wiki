
***
### Frequently used commands:
* `brew install kubernetes-helm`
* `brew install kubectl`
* `docker info`  - get basic information of docker
* `kubectl describe pod tiller -n kube-system` - 查看单个pod的状态
* http://www.cnblogs.com/lynsyklate/p/9440519.html -- install different version of minikube


***
### Issue: Can't install VirtualBox On Mac 10.13
here are the steps we came up with **NOTE: if you tried downloading or installing this a few times like i did you will want to first uninstall virtualbox using the virtualbox uninstall tool which you can find in the downloaded .dmg file. you will also want to eject virtualbox from your devices (in the left panel of finder). after that go ahead and follow these instructions:

   *  Download VirtualBox 5.2 installer
   * Run the DMG, this creates a device
   * Attempt to install from .pkg file, it will fail at the validation step
   * Close installer and run the uninstaller.tool file. DO NOT DELETE THE INSTALLER DEVICE
   * Go to System Preferences -> Security and Privacy -> General and approve the blocked software from ‘Oracle America’
   * Run the install from the same .pkg file, it should now complete successfully


***
### Install Docker Toolbox via brew/cask

* Install Homebrew
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
* Install Cask
brew install caskroom/cask/brew-cask
* Install docker toolbox
brew cask install docker-toolbox
[Install docker toolbox link](https://stackoverflow.com/questions/32744780/install-docker-toolbox-on-a-mac-via-command-line)

