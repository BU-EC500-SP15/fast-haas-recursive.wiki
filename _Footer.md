headnode_create:
* check if the client is recursive.  If yes, continue, if no, perform image validation
* change project and headnode string names to project_db and headnode_db database objects.  Perform appropriate database updates. 
* check if client is recursive.  If yes, call headnode_create on bHaaS, appending the project name to the headnode name


headnode_delete:
* change headnode string name to headnode_db database object.  Perform appropriate database updates. 
* check if client is recursive.  If yes, call headnode_delete on bHaaS, appending the project name to the headnode name
