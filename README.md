Home Lab: Ubuntu Server in VirtualBox

I built this lab to get hands-on practice with Linux and networking for an IT apprenticeship. This is my notes on what I built, what I ran, and what went wrong.

SETUP

Host PC: Windows, 16GB DDR5 RAM, 1TB storage
Software: VirtualBox
VM name: ubuntu-server
OS: Ubuntu 26.04.1 LTS (kernel 7.0.0-48-generic, x86_64)
Memory: 2048 MB
CPUs: 2
Disk: 25 GB (not pre-allocated)
Extras: EFI on, OpenSSH server installed

WHAT I DID

Checked virtualization was turned on in Task Manager.
Installed VirtualBox.
Downloaded the Ubuntu Server ISO.
Created the VM with the settings above. I turned off unattended install so I could do the install by hand.
Installed Ubuntu Server using the text installer, set a username and password, and ticked OpenSSH.
Rebooted, logged in, and ran my first commands.

COMMANDS I RAN AND WHAT I FOUND

whoami: shows the current user. I saw husnain.

hostname: shows the server name. First it showed unbuntu-server (a typo, see below). After I fixed it, it showed ubuntu-server.

ip a: shows network adapters and IPs. lo is the loopback at 127.0.0.1. enp0s3 is my main adapter with IP 10.0.2.15/24, given automatically by VirtualBox's NAT.

ping -c 4 google.com: sends 4 test packets. 4 sent, 4 received, 0% packet loss, average about 27.5 ms. My VM has internet.

sudo apt update: checks for software updates. 4 sources were checked and 60 packages can be upgraded.

ls: lists files in the current folder. Nothing showed, because my home folder is empty.

pwd: shows the current folder. I saw /home/husnain.

df -h: shows disk space. The main disk (/) is 11G, with 5.3G used and 4.9G free (52%). /boot is 2.0G (11% used). /boot/efi is 1.1G (1% used).

free -h: shows memory use. Total 1.6Gi, used 375Mi, 1.2Gi available. Swap is 1.9Gi with 0 used.

Screenshots are in the images folder.

THINGS I NOTICED

I gave the VM 2048 MB of memory but free -h shows 1.6Gi total. Some memory is reserved by the system.

I made a 25 GB disk but the main filesystem (/) is only 11G. TODO: find out why. Try lsblk and sudo vgs and write down what you find.

TODO: for each command above, add one sentence in your own words. For example, say why the IP starts with 10.0.2.

PROBLEM I HIT AND FIXED

Problem: When I installed Ubuntu I typed the server name wrong. My prompt showed husnain@unbuntu-server instead of ubuntu-server. I only spotted it in my screenshots.

Fix:

Ran hostname and confirmed the wrong name: unbuntu-server.
Ran sudo hostnamectl set-hostname ubuntu-server.
Ran hostname again. It showed ubuntu-server, but my prompt still showed the old name.
Logged out and back in.

Result: After logging back in, the prompt shows husnain@ubuntu-server and hostname returns ubuntu-server. The prompt only updates when you start a new login session.
