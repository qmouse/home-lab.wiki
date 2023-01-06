# Problem Statement

To build a bittorrent download server with Surfshark VPN using docker container

# Objectives:

* To experiment using [RancherOS](https://www.rancher.com/) as the host OS for docker container
* To deploy a VPN container using [Gluetun VPN client](https://github.com/qdm12/gluetun)
* To build a bittorrent docker container

# Build a RancherOS VM

## Install RancherOS on Hyper-V VM

1. Download the RacherOS ISO from [here](https://rancher.com/docs/os/v1.x/en/installation/workstation//docker-machine/)
2. The Default switch in Hyper-V is an internal switch and automatically uses NAT. Since we need the downloader to access internet, we need to create an External virtual switch, and connect the Hyper-V virtual machines to this External virtual switch. The official documentation can be found [here](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/connect-to-network).
3. Create a VM on Hyper-V using ISO image:
> * Name: RancherOS
> * Use Generation 1
> * Startup memory: 2048 MB (Memory requirement for RancherOS is 1 GB)
> * Connection: Choose the external virtual switch you have created above
> * Connect virtual harddisk, choose Install an operationg system from ISO image
4. Boot the system with the ISO
5. RancherOS is auto-login. I prefer to use ssh, so I have to change the password of the default account. Connect to the VM from Hyper-V:
```
[rancher@rancher ~]$ sudo bash
[rancher@rancher ~]# passwd rancher
```
6. Check the IP of your RancherOS VM
```
[rancher@rancher ~]$ ip a
```
7. Login to your VM via ssh to its IP address
8. Use the ros console switch command to switch to a [persistent console](https://rancher.com/docs/os/v1.x/en/installation/custom-builds/custom-console/#console-persistence) and replace the native Busybox console.
```
$ sudo ros console switch ubuntu
```

## Test the RancherOS VM by installing [Linux-Dash](https://afaqurk.github.io/linux-dash/#/system-status)
1. Run the Linux Dash container in System Docker
```
$ sudo system-docker run -d --net=host --name busydash husseingalal/busydash
```
2. After running the container, you can see the monitoring server by accessing `http://<IP_OF_MACHINE>`.
3. Create the `/opt/rancher/bin/start.sh` script, and add the Docker start line to launch the Docker at each startup.
```
$ sudo mkdir -p /opt/rancher/bin
$ echo "sudo system-docker start busydash" | sudo tee -a /opt/rancher/bin/start.sh
$ sudo chmod 755 /opt/rancher/bin/start.sh`
```
# Deploy a VPN container

[Gluetun VPN client](https://github.com/qdm12/gluetun) is a lightweight swiss-knife-like VPN client to multiple VPN service providers. It is based on Apline and supports both OpenVPN and Wireguard. 
I use this VPN client to connect to my [Surfshark](https://surfshark.com/) VPN for any download.





# Build the utorrent container



