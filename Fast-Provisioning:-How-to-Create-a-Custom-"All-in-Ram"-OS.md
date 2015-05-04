**Synopsis:** Following procedure outline the steps to create a customized "all in ram " OS. 
###**Prerequisites:** 
* The following procedure works only on a vanilla Debian system. 
* It does not work on Ubuntu. 
* You have to be root. 
* For the purpose of this document, all directories are being created under `/home/sahil/`

### **PROCEDURE:**
1. Install a vanilla Debian system. We will be using a VM in virtual box for the following procedure. Instructions for installing it is out of the scope of this document.

2. Log into the system and install debirf:    `apt-get install debirf`
3. Create a directory where you will build the new OS: `mkdir newOS` and `mkdir newOS/rescue`
4. Debirf comes with three profiles configurations: ` 1.) minimal 2.) rescue and 3.) xkiosk`. For our example we will use the `rescue` configuration.Copying the configuration in the folder `rescue` under `newOS`:     
`root@virdebian: cd rescue; tar xzf /usr/share/doc/debirf/example-profiles/rescue.tgz`    
    
**For all the subsequent steps you have to be root.**   
**5. Creating a new OS:** Fetching the kernel and building the rootfs    
First time this may take a long time based on the memory available to your VM or physical machine. 
Make sure you have internet connection available.    
   
To start the building process: `root@virdebian: debirf make rescue`   
Go for a coffee;  or whatever you wish to do for next 20 min.    
   
Now you can see the following files in the directory `rescue`:    

` root@virdebian:/home/sahil/debirf/rrescue# ls -l`
```
total 236212    
-rw-r--r--  1 root root      1447 Sep  7  2012 debirf.conf    
-rw-r--r--  1 root root 238742291 May  2 18:29 debirf-rescue_jessie_3.16.0-4-amd64.cgz    
drwxr-xr-x  2 root root      4096 Jun 24  2014 modules    
drwxr-xr-x  4 root root      4096 May  2 18:25 nest   
drwxr-xr-x 22 root root      4096 May  2 18:25 root   
-rw-r--r--  1 root root   3113200 Apr 24 15:02 vmlinuz-3.16.0-4-amd64   
```
* Directory: Contents of directory `nest` are used to create the initramfs from which     
`debirf-rescue_jessie_3.16.0-4-amd64.cgz` is created
* File: `rootfs.cgz` located inside `nest` is the root file system
* Directory: Contents of `root` are used to create `rootfs.cgz`
* File: `debirf-rescue_jessie_3.16.0-4-amd64.cgz` is the rootFS   
* File: `vmlinuz-3.16.0-4-amd64` is the linux kernel based on debian      

**6. Adding Customization:**  
Following procedure is same for making any changes to the system. It can be anything from creating a symlink, add user, change password or install a software.

    1. First we chroot into the "root:" directory: root@virdebian: debirf enter rescue
    2. once inside the root folder, you can make any changes just as you would do it on a regular debian system.
    3. If you wish to install a gcc compiler: "apt-get install gcc"
    4. Change user passwd: "passwd sahil"
    5. Once done, you can exit by the command: "exit"     
  
7.Everytime you make changes to the system. You will have to recreate the rootFS: "debirf-rescue_jessie_3.16.0-4-amd64.cgz"      
Command to recreate the rootFS(as root): `root@virdebian: debirf make -i rescue`

  
  

You can also bundle the kernel and the rootfs into a bootable iso.   
for more info  
[man debirf](http://man.cx/debirf%281%29)  
[debirf wiki](http://cmrg.fifthhorseman.net/wiki/debirf)





 



