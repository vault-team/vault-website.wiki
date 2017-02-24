# Provide parallel database instances to tenants

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="626" height="382">

Vault allows tenants to create a new parallel database instance by providing (1) tenant name, (2) node quantity and (3) flavor.  Node quantity defines the number of nodes in the parallel database instance, flavor defines the resources of the virtual machines, such as memory and storage capacity. 

# Allow tenants to query parallel database instances

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="650" height="396">

The details of all the parallel database instances are provided: such as parallel database status, flavor and so forth. The JDBC connection string is also provided for tenants to query the parallel database through the JDBC application.