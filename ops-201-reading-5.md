# SMB- Server message block. # 
 This is a protocol that enables you to communicate with remote computers or servers. It also lets you share files. SMB one was released by IBM and modified by Microsoft in the 1990s. SMB version two boosted the performance and SMB version three increased the security. The two ports used by SMB are 445 and 139. Port 445 is used for file sharing over the network by Windows. Pre window 2000 OS mostly uses port 139. To keep these ports from exploitation watch out for port exposure, create firewalls, use VPN, and use MAC address filtering. 

# Microsoft command line tools. # 
 Alot of the commands can be run by normal users who have the privileges but some commands can only be written by the administrator or administrator group. Down below are some of the commands 
* ipconfig=computers ip address
* ipconfig/all= all information about ip addresses + more
* ipconfig/all | findstr= Finds specific information. Ex.  findstr DNS will filter all DNS
* ipconfig/release then ipconfig/renew= new ip address
* ipconfig/displaydns=
* ipconfig/displaydns |clip=
* ipconfig/flushdns=flush dns deletes dns from computer
* nslookup=
* cls=cleans screen
* getmac/v=get all mac addresses
* powercfg/energy=see if you have power or energy issues with your computer
* powercfg/batteryreport=see whats wrong with your battery
* assoc=which file types is associated with which programs
* chkdsk/f= check for errors
* chkdsk/r=check for physical sector issues
* sfc=check system files and replace them and fix them if they are bad
* scf/scannnow=
* DISM/Online/cleanup/CheckHealth
* DISM/Online/cleanup/ScanHealth
* DISM/Online/cleanup/RestoreHealth
* Tasklist=list all of task
* taskkill=kill task
* netsh wlan show wlan report=gives you a wireless report

# Citation: #
https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/ 