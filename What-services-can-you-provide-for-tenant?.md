# Offer parallel database instances to your tenant

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/create_mppdbs.png" width="626" height="382">

Allow tenant to create parallel database instance easily with only three basic attributes, tenant name, node quantity and flavor. Based on different tenant needs, tenant is able to create parallel database instances with different node quantity and flavor.

# Allow tenant to query parallel database

<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/connection_string.png" width="650" height="396">

The parallel database instance information is provided such as parallel database status, flavor and so forth. The JDBC connection string is provided for the tenant to query parallel database through the JDBC application.
