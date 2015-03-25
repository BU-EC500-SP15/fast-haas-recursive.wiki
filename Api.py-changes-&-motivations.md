headnode_create_hnic
headnode_delete_hnic

Where the string arguments headnode and hnic were overwritten with objects, added _db at the end to preserve the original strings for use in the recursive-HaaS calls.

The rHaaS project name is pulled from the database and appended to the headnode and hnic labels when calling base HaaS, in case someone else has already used those names in base HaaS.