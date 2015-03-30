# Getting started with using HaaS in your Data Center.

If you are reading this, then you have already done more than just 'make-up-your-mind' to give Hardware-as-a-Service a try in your Data Center. You have already downloaded the code from the main repository. 
Installed it on a server, initialized the database and ran your first HaaS command. 

## Background Preparation
To get started with HaaS and see what all it can do you will need the following:
 1. A switch connected to HaaS server and configured to recieve commands from HaaS.
       * Note the port numbers of the bare-metal-servers connected to the switch. we will need them later. 
 2. Few bare-metal servers connected to that switch.
       * Note the nic-names and mac addresses. We will need that to populate in HaaS  
 3. Some OS-images to spin off some virtual head-nodes. 

As an example we will populate HaaS with 10 nodes with following information:
*  **Hostname**      :  node01; node02; node03..... ;node10
*  **ipmi nic**      :  ipmi01; ipmi02; ipmi03; ....;ipmi10
*  **ipmi user**     :  user01; user02; user03;.... ;user10
*  **ipmi password** : 'password' for all nodes. 

Following commands will help you populate the HaaS with information regarding servers and switches in your enviornment. <br>

### Adding nodes to HaaS:
Introduce these nodes into HaaS using the command "node_register" <br>
`haas node_register node01 ipmi01 user01 password`



### 

