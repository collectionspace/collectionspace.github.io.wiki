## What to Expect 

This guide will help you manually install CollectionSpace on a Linux server running a recent Ubuntu LTS release.  If you decide not to use the Automated Installer, you'll need to be **very** comfortable with the Linux bash shell and with using common Linux command-line tools to install and configure CollectionSpace.  You will also need to have an account on the targeted Ubuntu server that has elevated (i.e., sudo) privileges/permissions.

After finishing the installation, you will have a fully functioning CollectionSpace instance that contains a working default "**core**" tenant/profile.  The "**core**" profile is a generic/general-purpose instance of CollectionSpace.  There are a handful of more domain-specific profiles that you can configure and use in CollectionSpace -see the [demo site](http://demo.collectionspace.org) for more details.

### RECOMMENDED: Get the default profile working first
The instructions on this page will help you install the core/default CollectionSpace profile. Before trying to select one of the domain-specific profiles or trying to customize your CollectionSpace instance, we strongly recommend getting the "core" profile installed and running first.

## Selecting a Host Server/Machine for CollectionSpace
Ideally, the Ubuntu server you're going to try to install CollectionSpace onto has been setup/created **solely for the purpose of running CollectionSpace**. If the server is an existing system that is being used or has been used to host other software, you may encounter problems that will require advanced system administration and support.  

If you want to create a new Ubuntu 16.04 LTS server solely for running CollectionSpace, here are a few options:

* VirtualBox can be used to create an Ubuntu server capable of running CollectionSpace. See Using VirtualBox to Run CollectionSpace to learn more.
* Linode.com provides cloud-based Ubuntu servers capable of running CollectionSpace for as little as -10/month (USD)
* Amazon's AWS also provides cloud-based Ubuntu servers capable of running CollectionSpace