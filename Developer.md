# Introduction
Vault is an open-source system that provides MPPDB as a Service. It achieves a lower total cost of ownership by consolidating thousands of MPPDB tenants on to a shared hardware infrastructure, with a performance SLA that guarantees the tenants can obtain the query results as if they are executing their queries on dedicated machines. 

# Vault Architecture

## High Level description
Vault is designed to provide a multi-tenant database within a Nova instance.
<img src="https://github.com/polyu-vault/vault-website/blob/master/guide_img/vault_architecture.png" width="436" height="415">

Vault uses other OpenStack services to avoid the reimplementation of the existing functionality. Vault interacts with these services using their REST API through their python clients.

The external services used by Vault are:
  * Identity service (Keystone) to make vault API available to all OpenStack users.
  * Compute service (Nova) to support the deployment and management of virtual
machines.
  * Image service (Glance) to provide image discovery, registration and delivery services to the compute service as needed.
  * Network service (Neutron) to provide virtual network devices and services, such as Router, Firewall, DHCP Server.
  * Block Storage service (Cinder) to provide volume attaching on virtual machines.
  * Dashboard (Horizon) to provide a web-based user interface to OpenStack services.
  * Database as a Service (Trove) to allow cloud users and database administrators provision and manage multiple database instances as needed

## Vault-api







Vault project consists of three main components:
 1. Query Router: Every tenant group may has more than one parallel database in cluster. Query router routes the tenants’ query to the available MPPDB instance in order to balance the workload of the MPPDB instances.
  * routes the query to the database within Nova instances through the JDBC API.
 2. Deployment Master: The deployment master takes the responsibility for allocating the tenants to the MPPDB instances. Consolidation process will be executed periodically since some new tenants or some existing tenants who lead to SLA guarantee violation are also necessary to consolidate.
  * follows deployment plan to start the MPPDB instances and deploy the tenants onto them. The command of creating users, MPPDB send to OpenStack Trove API.
 3. Dashboard: Implementation of OpenStack's Dashboard which provides a web-based user interface to Vault services.
  * vault dashboard is created using the various components in Horizon, users should be able to see Vault Admin or Vault shows up at the left side on horizon. 

