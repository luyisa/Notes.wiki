Version: V1.1

# 1. Fabric CA:
## 1.1 Deploy Fabric-ca-server
> `kubectl run fabric-ca --image=hyperledger/fabric-ca:1.2.0 --port=7054 --command -- fabric-ca-server start -b admin:adminpw  --namespace=<k8s namespace> `<br/>
> `kubectl expose deployment fabric-ca --port=7054 --target-port=7054 --type=NodePort`<br/>

# 2. Galera Maria DB（本地minikube/other k8s cluster):
## 2.1 Setup Minikube
### 2.1.1 Install Virtual Box (required virtual tool)
* [Link to download VirtulBox tool](https://download.virtualbox.org/virtualbox/5.2.18/VirtualBox-5.2.18-124319-OSX.dmg)
>  Note - Virtual box will meet with security permission issue on Mac, please follow the guide to install this required tool <br/>
 _>  * Download VirtualBox 5.2 installer<br/>_
 _>  * Run the DMG, this creates a device<br/>_
 _>  * Attempt to install from .pkg file, it will fail at the validation step<br/>_
 _>  * Close installer and run the uninstaller.tool file. DO NOT DELETE THE INSTALLER DEVICE<br/>_
 _>  * Go to System Preferences -> Security and Privacy -> General and approve the blocked software from ‘Oracle America’<br/>_
 _>  * Run the install from the same .pkg file, it should now complete successfully<br/>_

### 2.1.2 Install Minikube
* Follow the guide to install minikube - https://kubernetes.io/docs/setup/minikube/<br/>
_Note: If minikube can’t be started normally, especially for 0.28.2, please change to another version. Following commands will help to clear minikube environment<br/>_
 > `minikube stop`<br/>
 > `minikube delete`<br/>
 > `brew cask uninstall --force minikube `<br/>
 > `brew cask edit minikube (modify installation file of minikube, can be used to change version /source/ SHA and other parameters)`<br/>
 > `rm ~/.minikube `<br/>
			
## 2.2 Install Galera Maria DB
### 2.2.1 Download Galera Maria DB Helm chart from IBM Git repository <br/>
> * [https://github.com/IBM/charts/blob/master/repo/stable/ibm-galera-mariadb-dev-1.1.0.tgz](https://github.com/IBM/charts/blob/master/repo/stable/ibm-galera-mariadb-dev-1.1.0.tgz)<br/>
### 2.2.2 Install this helm chart into minikube<br/>
* Galera Maria DB helm chart have many parameters can be customized during installation process - https://github.com/IBM/charts/tree/master/stable/ibm-galera-mariadb-dev	<br/>		
> `helm install —kube-context minikube <customized parameters>`<br/>
* Record output results, ‘Cluster-IP’ , ‘sql command’ and so on will be output.

# 3. Configure Fabric CA Server + Galera Maria DB:
## 3.1 Configure Fabric CA server with Galera Maria DB
### 3.1.1 Enter into fabric-ca-server pod<br/>
> `kubectl exec -it fabric-ca-578b5d48d8-lxftw /bin/bash --namespace=<k8s namespace>`
### Edit SQL connection part of ‘fabric-ca-server-config.yaml’	<br/>	
> ` -- db.type mysql `<br/>
> `-- db.datasource root:WldZbQ8155LEJhVA@tcp(dapper-numbat-mdb-ga.default.svc.cluster.local:3306)/fabric_ca?parseTime=true‘` <br/>
### 3.1.2 Then re-initial fabric-ca-server:<br/>
> `fabric-ca-server init`<br/>
