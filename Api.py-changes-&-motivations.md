headnode_create:
* check if the client is recursive. If yes, continue, if no, perform image validation
* change project and headnode string names to project_db and headnode_db database objects. Perform appropriate database updates.
*     check if client is recursive. If yes, call headnode_create on bHaaS, appending the project name to the headnode name

***

headnode_delete:
* change headnode string name to headnode_db database object. Perform appropriate database updates.
* check if client is recursive. If yes, call headnode_delete on bHaaS, appending the project name to the headnode name

***

headnode_create_hnic  
headnode_delete_hnic
* Where the string arguments headnode and hnic were overwritten with objects, added _db at the end to preserve the original strings for use in the recursive-HaaS calls.
* always update database at local endpoint.  If recursive check returns true, pass the call to base HaaS
* The rHaaS project name is pulled from the database and appended to the headnode and hnic labels when calling base HaaS, in case someone else has already used those names in base HaaS.

***

headnode_start    
headnode_stop   

* powers on/off headnode locally, then at base haas if the configuration is recursive

***

show_headnode

* if the configuration is recursive, stdout at base haas is read.  The output is make into a dictionary, the vncport is extracted, and used is used as the parameter for 'vncport'.