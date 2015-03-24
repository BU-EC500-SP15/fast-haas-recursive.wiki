headnode_create:
* check if the client is recursive.  If yes, continue, if no, perform image validation
* change project and headnode to project_db and headnode_db.  Perform appropriate database updates
* check is client is recursive.  If yes, call headnode_create on bHaaS, appending the project name to the headnode name

