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

### Registering nic-cards:
Once the nodes are registered, register each nic available on the nodes by registering their mac addresses. For example, <br>
Hostname	: node01 <br>
nic interface	: eth0 <br>
Mac address	: nn:11:aa:bb:cc:dd <br>

`haas node_register_nic node01 eth0 nn11aabbccdd`

### Connecting nodes to a network:
For connecting nodes we need a network. That means a interacting with the switch.
To control networks, HaaS needs to know the ports.

Inserting info related to ports that HaaS can control.

eg: Lets say a switch has 16 ports,  we are registering first 10 ports with HaaS. 

`	haas port_register 01` <br>
	`haas port_register 02` <br>
	`....`<br>
	`....` <br>
	`haas port_register 10` <br>

### Connecting Servers via switch:
Connecting ports on the switch to nics on the nodes.  <br>
Connect switch port 08 to nic eth0 of node08

`haas port_connect_nic 08 node08 eth0`

### Creating Users in HaaS:
    
The only dependency this step has is that 'users' should be created before the project that they will belong to. <br>

`haas user_create user04 password`

### Creating Projects:
    
A project is a logical division of group of servers assigned to a client. <br>

`haas project_create sahil_proj`

### Assigning Users and Nodes to a project:
    
User can manage nodes and network pertaining to their project only. <br>

Adding user to a project:

`haas project_add_user sahil_proj sahil`

Adding nodes to a project:

`haas project_connect_node sahil_proj cisco-26` <br>
`haas project_connect_node sahil_proj cisco-27`

### Creating Networks:
    
Networks can be made in more than one way.
	
There are two ways of creating networks.
<br>	1. "HaaS admin" can create a network and assign it to a project as given below <br>
` haas network_create net01 admin Test `
<br>	2. User belonging to a project can create a network limited to the project and its nodes. 

Networks can be created by admin and assigned to a project.
Admin can also create networks that all nodes across all projects can access (administration or public network) 
Networks created by users within their own project. 

## Document editing in progress from here on:
network_create <network> <creator> <access> <net_id>
      Create a link-layer <network>.  See docs/networks.md for details
  network_create_simple <network> <project>
      Create <network> owned by project.  Specific case of network_create
  network_delete <network>
      Delete a <network>

Or if you wish to create a network limited to a project, you can use the following command:
` haas network_create_simple <network_name> <project_name>`

example: ` haas network_create_simple sahil_net sahil_proj`



** 7 **
Create new Project under HaaS
	haas project_create proj04

** 8 ** 
Assign an already created user to project
	haas project_add_user proj03 user03

** 9 **
### As explained in docs/networks.md
network_create <network> <creator> <access> <net_id>
Networks in the HaaS have three fields:

    'creator' represents what project created it; or 'admin' if it was administrator-created. 
	If there are still networks created by a project, then that project cannot be deleted. 
	Only the creator has the ability to delete a network.

    'access' represents which project's nodes can access it, or '' (the empty string) if all projects' nodes can. 
	This will eventually be extended into a ACL-style approach.

    'allocated' represents whether the underlying network ID was taken from the network driver's allocation pool. 
	(The other option is that it was manually specified by an administrator.) 
	This is important for network deletion.

    The command line tool's network_create treats an empty string to mean that 
	the network should be allocated; any other argument is treated as a network ID.


** 10 ** 
assign nodes to project
	haas project_connect_node proj01 node03

** 11 ** 
?? Where will this come in the work flow. ?? who does this and when ??
connects nics to the network


** 12 **
Create head-node:
Every project needs a headnode.
Creating a headnode needs three arguments
1. project name (must be created already)
2. headnode name (any string)
3. image of an OS (exact name as specified in haas.cfg)

	haas headnode_create headnode01 proj01 img1

 


create head-node nics
connect head-node to nics

Connect head-node to network

start the head-node

login to the head-node



Listing free nodes available under HaaS

#haas list_free_nodes



Create a project in HaaS:

# haas project_create <project name> : Creates a new project

Assigning nodes to the project:
# haas project_connect_node <node name> #Takes only one node as an argument
Repeat for every node you wish to include in the project. 







### 

