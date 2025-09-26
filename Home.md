# Xolo - CLI and Automated Package and Patch Management for Jamf Pro

<img src="http://pixaranimationstudios.github.io/xolo-home/images/dante.png" alt="Dante the xolo dog from the film Coco" width="200" height="200">

Xolo (sorta pronounced 'show-low') is an https server and set of command-line tools for macOS that provide automatable access to the package deployment and patch management aspects of [Jamf Pro](https://www.jamf.com/products/jamf-pro/) and the [Jamf Title Editor](https://learn.jamf.com/en-US/bundle/title-editor/page/About_Title_Editor.html). It enhances Jamf Pro's abilities in many ways:

- Management of titles and versions/patches is scriptable and automatable, allowing developers and admins to integrate with CI/CD workflows.
- Simplifies and standardizes the complex, multistep manual process of managing titles and patches using the Title Editor and Patch Management web interfaces.
- Client installs can be performed by remotely via ssh and/or MDM
- Automated pre-release piloting of new versions/patches
- Titles can be expired (auto-uninstalled) after a period of disuse, reclaiming unused licenses.
- And more!

Xolo is the successor to depot3/d3, which allowed Patch Management via Jamf Pro before Jamf's own Patch Management system existed. Now that Jamf's Patch Management is stable and mature, d3 was rewritten from the ground up as xolo to take advantage of it, retaining a few unique enhancements that d3 provided. 

Unlike d3, xolo is built around 'pure-Jamf' processes, and everything it does can be done manually in the Title Editor and Jamf Pro web interfaces. 

Xolo is made of three parts:

- xadm, the command-line admin tool for managing titles and versions via scriptable option-based or interactive modes.
- xoloserver, the https server that interacts with xadm, Jamf Title Editor, and Jamf Pro.
- xolo, the Xolo client tool for manually working with titles and versions on managed Macs.

Xolo is built with two of our other open-source projects:

- [ruby-jss](http://github.com/PixarAnimationStudios/ruby-jss), 
which provides a ruby SDK for interacting with the 
[REST APIs of Jamf Pro](https://developer.jamf.com/jamf-pro/reference/classic-api)

- [windoo](http://github.com/PixarAnimationStudios/windoo), providing a ruby SDK for interacting with the 
[REST API of the Title Editor](https://developer.jamf.com/jamf-pro/reference/gettokenclaims).

> "Xolo" is the short name for the Mexican hairless dog breed ['xoloitzcuintle'](https://en.wikipedia.org/wiki/Xoloitzcuintle) (show-low-itz-kwint-leh), as personified by Dante in the 2017 Pixar film _Coco_.


## Table of Contents

* [Welcome to d3](Welcome)
  * [What is d3?](Welcome#what-is-d3)
  * [History](Welcome#history)
  * [Components](Welcome#components)
  * [Basic vocabulary](Welcome#basic-vocabulary)
  * [Examples](Welcome#examples)
  * [Contact](Welcome #contact)
  * [License](Welcome#license)
* [Setting up d3](Setup)
  1. [Preparing the servers](Setup-server-prep)
  7. [Policies, Scripts, and Extension Attributes](Setup-policies-scripts-eas)
  2. [Installing d3 on your own machine](Setup-install-d3-on-your-mac)
  8. [Expiration setup](Setup-expiration)
  2. [Editing the config files](Setup-config-files)
  3. [Adding your first package](Setup-add-first-package)
  4. [Deploy your first package to your machine](Setup-manually-deploy)
  5. [Test sync for auto-updates](Setup-sync-auto-update)
  6. [Import packages from Casper](Setup-import-casper-packages)
  9. [Deploy d3](Setup-push-to-computers)

* [Packages](Packages)
	* [Status](Packages#status)
	* [Package properties](Packages#package-properties)
	  * [Description](Packages#description)
	  * [Scoping](Packages#scoping)
	     * [Auto groups](Packages#auto-groups)
	     * [Excluded groups](Packages#excluded-groups)
	  * [Pre- and Post scripts](Packages#pre-and-post-scripts)
	     * [Exit status 111 on pre- scripts](Packages#exit-status-111-on-pre-scripts)
	  * [Prohibiting process](Packages#prohibiting-process)
	  * [Removable](Packages#removable)
	  * [Remove first](Packages#remove-first)
	  * [Reboot (PuppyTime!)](Packages#reboot-puppytime)
	  * [OS limitations](Packages#os-limitations)
	  * [Expiration](Packages#expiration)

* [Receipts](Receipts)
  * [Status](Receipts#status)
  * [Updating receipts](Receipts#updating-receipts)
  * [Freezing](Receipts#freezing)
  * [Reports](Receipts#reports)   

* [Client](Client)
	* [The d3 command-line utility](Client#d3-command-line-utility)
	* [Receipts](Client#receipts)
	* [Installing Packages](Client#installing-packages)
	  * [Piloting](Client#piloting)
	  * [Uninstalling](Client#uninstalling)
	  * [Conditional Installs and Uninstalls](Client#conditional-installs-and-uninstalls)
	* [Syncing](Client#syncing)
	  * [Freezing](Client#freezing)
	* [Scoping](Client#scoping)
	* [Force](Client#force)
	* [Expiration](Client#expiration)
	  * [d3RepoMan](Client#d3repoman)
	* [PuppyTime](Client#puppytime)

* [Admin](Admin)
	* [d3admin](Admin#d3admin)
	  * [walkthru](Admin#walkthru)
	  * [command-line](Admin#command-line)
	* [Adding packages](Admin#adding-packages)
	  * [Importing existing Casper packages](Admin#importing-existing-casper-packages)
	* [Editing packages](Admin#editing-packages)
	* [Making packages live](Admin#making-packages-live)
	  * [Rolling back](Admin#rolling-back)
	  * [Auto-cleaning](Admin#auto-cleaning)
	  * [Make-live script](Admin#make-live-script)
	* [Deleting packages](Admin#deleting-packages)
	* [Searching for packages](Admin#searching-for-packages)
	* [Client reports](Admin#client-reports)
	* [Environment](Admin#environment)

* [Configuration](Config)
  * [ruby-jss.conf](Config#etcruby-jssconf)
  * [d3.conf](Config#etcd3conf)
  * [admin keychains](Config#admin-keychains)
  * [casper policies and scripts used by d3](Configuration#policies-and-scripts-used-by-d3)
 
* [How-tos and FAQ](HowTos_and_FAQ)