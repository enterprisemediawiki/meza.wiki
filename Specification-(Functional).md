# Overview
Meza1 is a set of scripts that will install and configure MediaWiki 1.25 on a RHEL/CentOS server. The current version will have the set of extensions currently in use on the EVA wiki with a few exceptions. We are also using this as an opportunity to add some extensions we have wanted for a long time. Meza1 will set up a new wiki or migrate an existing one.

# Disclaimer
This document will evolve.

# Scenarios
@jamesmontalvo3 wants to migrate the EVA wiki from a server overrun with poorly maintained applications to a stable platform where he has full access. Meza1 will enable him to easily and confidently move the EVA wiki to a new server. James will run the scripts required to back up the EVA wiki. Then he will run the scripts to install and import his backup files. Meza1 will save him the headache of poor documentation and potential mistakes, requiring a sysadmin to restore a previous snapshot.

@darenwelsh wants to generate a new wiki for a group who has heard of the revolution. They want to evaluate the wiki as a way of solving their knowledge management woes. With Meza1, Daren can run a handful of commands, sit back and enjoy some coffee, and BAM! A wiki will be configured in less than an hour.

# Non Goals
* This iteration of Meza1 is not going to include the architecture for supporting multiple wikis with one set of software (a farm). We hope to do that in a future project.
* We are not adding every cool extension we can find at this point. We will evaluate and test new extensions once we have a stable platform.
* This it not meant to be used by anyone other than James and Daren at the moment. In the future, we hope to make it available for others to set up their own wikis on their own servers.



return to [[Home]]
