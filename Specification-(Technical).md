# Overview
The [README](https://github.com/enterprisemediawiki/Meza1/blob/master/README.md) will instruct the user on the basic order of operations. A script is in work to generate a VM, but you can easily configure a new VM manually. Then install.sh will perform all the scripts in the right order to install and configure MediaWiki 1.25 on a RHEL/CentOS server. [ExtensionSettings](https://github.com/enterprisemediawiki/Meza1/blob/master/client_files/ExtensionSettings.php) contains the list of extensions that will be installed. Beyond that list, we are also installing Visual Editor and Cirrus Search (Elasticsearch). This set of scripts will accommodate the generation of a new wiki or the migration of an existing one onto this architecture.

# Disclaimer
This document will evolve.

# Scenarios
See the [[Specification (Functional)]].

# Non Goals
See the [[Specification (Functional)]].

# Technical Details
We will use Linux shell scripts.

## Setting up a VM for testing
For now, I will omit the details of setting up a VM. This includes initial configuration of VirtualBox, installation of the OS, and setting up networking to allow SSH.

## The Setup Script
Since our goal is to have a single command to set up a wiki, we will have one script that runs through a set of smaller scripts, each completing portions of the required software configuration. This script is currently called install.sh.



return to [[Home]]