**Synopsis:** Following procedure outline the steps to create a customized "all in ram " OS. 
###**Prerequisites:** 
* The following procedure works only on a vanilla Debian system. 
* It does not work on Ubuntu. 
* You have to be root. 
* For the purpose of this document, all directories are being created under `/home/sahil/`

### **PROCEDURE:**
1. Install a vanilla Debian system. We will be using a VM in virtual box for the following procedure. Instructions for installing it out of the scope of the document.

2. Log into the system and install debirf:    `apt-get install debirf`
3. Create a directory where you will build the new OS: `mkdir newOS` and `mkdir newOS/rescue`
4. Debirf comes with three profiles configurations: ` 1.) minimal 2.) rescue and 3.) xkiosk`. For our example we will use the `rescue` configuration.Copying the configuration in the folder `rescue` under `newOS`:     
`cd rescue; tar xzf /usr/share/doc/debirf/example-profiles/rescue.tgz`    
    
**For all the subsequent steps you have to be root.**





5. 

 



