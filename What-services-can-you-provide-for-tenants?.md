# Offer parallel database instances to tenants

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="626" height="382">

Vault allows tenants to create parallel database instance with only three basic attributes which are tenant name, node quantity and flavor. Node quantity defines the number of nodes in the parallel database instance and flavor defines the resources of the virtual machines such as memory and storage capacity. Based on different tenants' demand, tenants are able to create parallel database instance with different node quantity and flavor.

# Allow tenants to query parallel database instance

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="650" height="396">

The details of parallel database instances are provided such as parallel database status, flavor and so forth. The JDBC connection string is also provided for tenants to query parallel database through the JDBC application.