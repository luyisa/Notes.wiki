# 负载均衡算法：
1. Round Robin 轮转
2. Least Connections 最少链接
3. IP Hash 负载均衡器根据请求源的IP来决定分发给哪个服务器
4. URL Hash / Random

eg.在多服务器情况下，保证用户session被正常使用，应用层采用sticky sesssion（粘性会话），负载均衡器会设置一个cookie，带有此cookie的session都会被分配到同一个服务器上。

***
# Docker coere file:
It depends on your OS. Here are the few locations, with commands for few Operating Systems:
```   
` Ubuntu (old using upstart ) - /var/log/upstart/docker.log`
    `Ubuntu (new using systemd ) - sudo journalctl -fu docker.service`
    `Amazon Linux AMI - /var/log/docker`
    `Boot2Docker - /var/log/docker.log`
    `Debian GNU/Linux - /var/log/daemon.log`
    `CentOS - /var/log/daemon.log | grep docker`
    `CoreOS - journalctl -u docker.service`
    `Fedora - journalctl -u docker.service`
    `Red Hat Enterprise Linux Server - /var/log/messages | grep docker`
    `OpenSuSE - journalctl -u docker.service`
    `OSX - ~/Library/Containers/com.docker.docker/Data/com.docker.driver.amd64-linux/log/d‌ocker.log`
    `Windows - Get-EventLog -LogName Application -Source Docker -After (Get-Date).AddMinutes(-5) | Sort-Object Time, as mentioned here.`
```
