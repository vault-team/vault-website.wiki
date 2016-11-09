# Prerequisite
## OpenStack Kilo
Before installing Vault, a OpenStack cluster should be prepared. Vault is based on OpenStack **Kilo**. The openstack cluster should be installed with neutron. For the details of OpenStack installation, you can refer to the OpenStack official document. 
[http://docs.openstack.org/kilo/install-guide/install/apt/content/](http://docs.openstack.org/kilo/install-guide/install/apt/content/)

## OpenStack Trove Kilo
Vault depends on OpenStack Trove to create parallel database instances. The parallel database instances launched with Vault require a Trove Vertica Image, therefore you should prepare a Trove Vertica Image before the parallel database instances creation. For the details of Trove Image creation, you can refer to the OpenStack official document.
[http://docs.openstack.org/developer/trove/dev/building_guest_images.html](http://docs.openstack.org/developer/trove/dev/building_guest_images.html)
## MySQL