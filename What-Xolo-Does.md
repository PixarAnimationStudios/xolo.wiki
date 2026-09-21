# What Xolo actually does

Here's what Xolo does for you in Jamf Pro and the Title Editor.

These are the objects one would have to create and maintain in the Title Editor and Jamf Pro GUI WebApps to manage Xolo titles and versions manually. Xolo merely provides command-line-based automation and standardized names and processes for these actions. This makes doing so feasible at the scale of hundreds of titles, many of which are updated more than daily by developer workflows.

In the Title Editor, Xolo just maintains the titles and versions as defined, one-for-one ... but only for managed titles. For subscribed titles, the same data comes from other patch-sources.

In Jamf Pro, it maintains:

- 4 objects for Xolo itself
  - 1 category, 1 package, 2 policies

- 4-9 objects for each title
  - 1-2 smart groups, 1 static group, 1-3 policies, 0-1 script, 1 patch title, 0-1 patch ext. attribute, 

- 4-6 objects for each version of a title
  - 1 package, 0-1 smart-group, 2-3 policies, 1 patch-policy

This means that if you have 300 titles in Xolo, each with 3 versions (one deprecated, one released, one in pilot), Xolo will maintain a minimum of 4804 objects in Jamf, and up to 8104 objects

Note that while Xolo maintains titles and versions in the Title Editor, and packages, patches, and policies in Jamf Pro , it doesn't manage everything that might exist in on those servers. Xolo only knows about a title or a version if it's been created by xolo. 

In the Title Editor, the Xolo 'title' is the 'id' of the SoftwareTitle, and its Display Name is shown in the web-UI.

Everything that Xolo maintains in Jamf Pro has a meaningful name that starts with 'xolo-'

---

<!-- TOC -->

- [In the Title Editor](#in-the-title-editor)
  - [For each managed Title:](#for-each-managed-title)
  - [For each Version/Patch of a Managed Title:](#for-each-versionpatch-of-a-managed-title)
- [In Jamf Pro](#in-jamf-pro)
  - [For Xolo as a whole](#for-xolo-as-a-whole)
  - [For each Title](#for-each-title)
    - [If the title uses a "version script" Patch Extension Attribute to identify installed versions](#if-the-title-uses-a-version-script-patch-extension-attribute-to-identify-installed-versions)
    - [A smart group of Macs with any version installed](#a-smart-group-of-macs-with-any-version-installed)
    - [If the title has 'target-groups'](#if-the-title-has-target-groups)
    - [A static group of Macs where the title is frozen](#a-static-group-of-macs-where-the-title-is-frozen)
    - [A normal policy for manual or Self-service re-install of the currently-released version, if there is one](#a-normal-policy-for-manual-or-self-service-re-install-of-the-currently-released-version-if-there-is-one)
    - [If the title is uninstallable](#if-the-title-is-uninstallable)
    - [If the title is expirable](#if-the-title-is-expirable)
  - [For each Version](#for-each-version)
    - [A Jamf package object that installs the version](#a-jamf-package-object-that-installs-the-version)
    - [A normal policy for automated initial-installs](#a-normal-policy-for-automated-initial-installs)
    - [A normal policy for manual installs/re-installs](#a-normal-policy-for-manual-installsre-installs)
    - [A smart-group of macs with this version installed, if needed](#a-smart-group-of-macs-with-this-version-installed-if-needed)
    - [A normal policy for automatic re-installs, if needed](#a-normal-policy-for-automatic-re-installs-if-needed)
    - [A Patch Policy for automated updates to this version.](#a-patch-policy-for-automated-updates-to-this-version)

<!-- /TOC -->

## In the Title Editor

Managed titles and versions (called 'patches' in the Title Editor) are maintained as-is based on the options provided with `xadm`.

( For subscribed titles, this data comes from other patch sources, maintained from outside of Xolo.  Xolo just responds to Jamf Pro notifications that new versions are available.)

### For each managed Title:

- title/id
  - named 'xolo-[title]'
- display name, publisher, description
- Extension Attribute (version-script) if needed
- requirement criteria (identifying macs with any version installed)
  - based on App bundle info or Extension Attribute
 - A 'stub' version '0.0.0x0' which is never installed anywhere
   - It is used to 'activate' the title in Jamf Pro immediately when created, before any 'real' versions are added.
   - This makes the functioning of Xolo much more stable, due to the disconnect between Jamf Pro and the Title Editor

### For each Version/Patch of a Managed Title:

- version, order, release date, minimum os, reboot, standalone
- killapps - identifying apps that must be quit in order to install this version
- component criteria - identifying macs with this version installed
- capability criteria - identifying macs that can run/install this version


## In Jamf Pro

Xolo maintains many objects in Jamf Pro in order to provide both manual and automatic tasks related to deploying and maintaining software.

### For Xolo as a whole

- A Jamf Package object that installs a JSON file of data about all known Xolo titles and versions, for use by `xolo` on managed Macs
  - Named 'xolo-client-data', filename 'xolo-client-data.pkg'
  - The .pkg is updated and re-deployed whenever a title or version changes
  - `xolo` uses this for access to title and version info without having to reach out to a server of some kind.
    - Accessing such a server from all managed Macs requires deploying credentials, opening potential security issues. Best to do it as little as possible.

- Two policies that install the package of client data
  - One named 'xolo-client-data'
    - Runs at least daily on all computers, or soon after any title or version changes
  - One named 'xolo-client-data-manual'
    - Runs 'ongoing' with manual trigger 'update-xolo-client-data'
    
- One category 'xolo'
  - Everything maintained by xolo which can have an assigned category is assigned to this one.
  - If a title appears in Self Service, the category in which is is displayed is defined separately.

### For each Title

#### If the title uses a "version script" (Patch Extension Attribute) to identify installed versions

- Auto-accepts (optionally) the Patch Extension Attribute (version script) from the Title Editor
  - Only for managed titles. For subscribed titles, a human must accept any Patch Extension Attributes

#### A smart group of Macs with any version installed

- Named 'xolo-_title_-installed'
- Used as a scope exclusion for automatic initial install policies
  - Manual/SelfService initial isntall policies do not have this exclusion, so that versions can be re-installed.
- Uses the "Patch Reporting Display-Name" criterion

#### If the title has 'target-groups'

- A smart-group named 'xolo-_title_-target-group-exclusions'
  - This group contains computers NOT in the target groups, i.e. the computers not-allowed to see the title.
  - This group is used as a scope-exclusion in all Jamf objects related to the title.

#### A static group of Macs where the title is frozen

- Named 'xolo-_title_-frozen'
- Used as a scope exclusion for all Jamf objects related to the title.

#### A normal policy for manual or Self-service (re-)install of the currently-released version, if there is one

- Named 'xolo-_title_-install',
- The custom trigger is the same.
- Excluded for:
  - Macs in any of the excluded groups
  - Macs not in any of the target groups
  - Macs in the server's "forced_exclusions" groups
  - Macs that are frozen for the title

#### If the title is uninstallable

- An uninstall script named 'xolo-_title_-uninstall'
  - Either a custom script, or one based on the `pkgutil` file data
- A policy named 'xolo-_title_-uninstall' that runs that script
  - With a custom trigger of the same name
  - Targets: Macs with the title installed
  - Exclusions: Macs in any excluded group, or in the server's "forced_exclusions" group

#### If the title is expirable

- A policy named 'xolo-_title_-expire' that runs `xolo expire _title_` on the clients daily
  - With a custom trigger of the same name
  - Targets: Macs with the title installed
  - Exclusions: Macs in any excluded group, or in the server's "forced_exclusions" group

### For each Version

#### A Jamf package object that installs the version

- Named 'xolo-_title_-_version_', filename is 'xolo-_title_-_version_.pkg'
  - The filename uploaded via `xadm` or from AutoPkg doesn't matter, it will be renamed.

#### A normal policy for automated initial-installs

- Named 'xolo-_title_-_version_-auto-install'
- Trigger: checkin, frequency once-per-computer, retry on fail at next checkin up to 5 times
- Excluded for
  - Macs with the title already installed
  - Macs in any of the excluded groups
  - Macs not in any of the target groups
  - Macs in the server's "forced_exclusions" groups
  - Macs that are frozen for the title

#### A normal policy for manual installs/re-installs

- Named 'xolo-_title_-_version_-manual-install'
- Excluded for
  - Macs in any of the excluded groups
  - Macs not in any of the target groups
  - Macs in the server's "forced_exlusions" groups
  - Macs that are frozen for the title
- NOT excluded for Macs with the title installed
  - Allows re-installation and one-off pilot installation

#### A smart-group of macs with this version installed, if needed
This group is only created if the .pkg for the version is re-uploaded with a newer one. See below.

- Named 'xolo-_title_-_version_-installed'
- Used as the scope targets for the auto-re-install policy
- Uses either the "normal" EA created above, or the app-name and app-bundle-id, whichever is used by the title

#### A normal policy for automatic re-installs, if needed
This policy is only created when a new pkg is re-uploaded for a version. It allows automated re-installs when the .pkg has changed but the version has not (meaning that the Patch Policy won't re-install it)

- Named 'xolo-_title_-_version_-auto-reinstall'
- Targets: all Macs with this version installed
- Trigger: checkin, frequency once-per-computer, retry on fail at next checkin up to 5 times
- Excluded for
  - Macs in any of the excluded groups
  - Macs not in any of the target groups
  - Macs in the server's "forced_exlusions" groups
  - Macs that are frozen for the title

#### A Patch Policy for automated updates to this version.

- Named 'xolo-_title_-_version_'
- Excluded for
  - Macs in any of the excluded groups
  - Macs not in any of the target groups
  - Macs in the server's "forced_exlusions" groups
  - Macs that are frozen for the title