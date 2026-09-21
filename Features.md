![alt](url)![alt](url)# Features of Xolo

In no particular order...

<a id="toc"></a>
<!-- TOC -->

- [Automation](#automation)
- [Simplification and Consistency](#simplification-and-consistency)
- [Package Signing](#package-signing)
  - [Don't forget to Sign Your Apps!](#dont-forget-to-sign-your-apps)
- [Limiting visibility](#limiting-visibility)
  - [Excluded vs Frozen](#excluded-vs-frozen)
- [Releasing to all computers](#releasing-to-all-computers)
- [Self Service](#self-service)
- [Freezing and Thawing](#freezing-and-thawing)
- [MDM deployment](#mdm-deployment)
- [Changelog](#changelog)
- [JSON output](#json-output)
- [Xolo Server API](#xolo-server-api)
- [Uninstallation](#uninstallation)
- [Expiration](#expiration)
- [Automated Cleanup](#automated-cleanup)
- [Subscribed Titles - Xolo v2](#subscribed-titles---xolo-v2)
  - [Patch Sources](#patch-sources)
  - [Xolo's 'managed' vs 'subscribed' titles](#xolos-managed-vs-subscribed-titles)
  - [Enabling Subscribed Titles](#enabling-subscribed-titles)
    - [Create a token](#create-a-token)
    - [Optionally set an alert tool for subscribed titles](#optionally-set-an-alert-tool-for-subscribed-titles)
    - [Create a Jamf Pro Webhook](#create-a-jamf-pro-webhook)
  - [Creating a Subscribed Title](#creating-a-subscribed-title)
    - [Get the Patch Source and Title ID for the desired title](#get-the-patch-source-and-title-id-for-the-desired-title)
    - [Add the title to Xolo](#add-the-title-to-xolo)
- [AutoPkg integration - Xolo v2](#autopkg-integration---xolo-v2)
  - [Configuring Xolo to use AutoPkg](#configuring-xolo-to-use-autopkg)
    - [Install AutoPkg on the Xolo Server host](#install-autopkg-on-the-xolo-server-host)
    - [Configure xoloserver to use AutoPkg](#configure-xoloserver-to-use-autopkg)
    - [Configure a Title to use AutoPkg](#configure-a-title-to-use-autopkg)
- [Subscribed and AutoPkg Together or Not](#subscribed-and-autopkg-together-or-not)
  - [Auto-releasing](#auto-releasing)

<!-- /TOC -->

## Automation 

Xolo exists primarily so that:

- In-house software developers can pilot and deploy updates automatically from their build-systems either locally on their Macs, or from centralized CI/CD build systems.
- Admins can deploy 3rd party software without needing direct access to, or training for, Jamf Pro.

## Simplification and Consistency

Xolo allows for simplified command-line management of patch titles and versions, and related policies, groups, packages, scripts, etc., without needing direct access to Jamf Pro or the Title Editor, all while ensuring consistency in naming and deployment structure. 

Xolo maintains potentially thousands of objects in Jamf Pro, which would be painful and error-prone to do manually with any degree of consistency. For details, see [What Xolo Does](What-Xolo-Does)

## Package Signing

The Xolo server can be configured to automatically sign .pkg files uploaded to it, unless they are already signed with a valid signature (by you or the publisher). Doing so will use the same keychain and identity that it uses to sign the `xolo-client-data.pkg`.

NOTE: While it may seem insecure to allow the server to sign pkgs, consider:
- Users of xadm are authenticated and authorized to use the server (see 'admin_jamf_group' server config)
- You don't need to distribute your signing certificates to a wide group of individual developers.
- While you need to trust your xadm users not to upload a malicious pkg, this would be true
  even if you deployed the certs to them, so keeping the certs on the server is more secure.
  
If this feature is enabled folks using xadm do not need to sign their .pkgs. However...

### Don't forget to Sign Your Apps!

While Xolo will sign your .pkg files, it cannot do anything with the contents of those packages. 

If you are installing any apps or other executables that require signing, you probably need to sign them with an appropriate Application signing identity. Xolo will also not sign any embedded component packages. While signing component packages may not be totally necessary, it helps ensure secure package deployment. 

[ [ToC](#toc) ]


## Limiting visibility

Titles in Xolo can be installed and updated on all computers that are not excluded.

Excluded macs are:
- Any members of the `--excluded-groups` for a title
- Any NON-members of the `--target-groups` for a title
- Any frozen Macs
- Any member of the `forced_exclusion` group defined on the Xolo server

This means they can be installed on non-excluded macs using `xadm deploy` or `sudo xolo install` or Self Service, if configured for it, and they will be automatically updated if any version of the title is installed.

If you want to limit which machines it can be installed on, you must use one or more Jamf Computer Groups (Smart or Static) to define the computers that should (target-groups) or should NOT (excluded-groups) have access to the title.

Its good practice to use standardized names when creating groups in Jamf, just so all Jamf administrators will know why the group exists. When creating Jamf computer groups for xolo exclusions, please name them along the lines of: `xolo-[title]-custom-exclusions` or `xolo-[title]-custom-targets`. The word 'custom' can indicate that these groups are not maintained by xolo itself, even tho they start with 'xolo-[title]'.

### Excluded vs Frozen

Freezing a computer has exactly the same effect as that computer being in an 'excluded-group' (or NOT in a target-group).  But why have two ways to do the same thing?

Excluded and Target groups are intended for long-term scoping of the title. While individual computers may join or leave such a group, the group as a whole always defines the title's visibility.

Freezing is intended for more short-term / one-off usage, when specific machines should be 'frozen' to whatever version they currently have installed (including 'not installed at all'). This is useful for developers who may have certain users that need to stay on an older version of their title for a short while, while not preventing other users from getting the latest and greatest.


[ [ToC](#toc) ]

## Releasing to all computers

Some titles need to be deployed to all computers (that aren't otherwise excluded).

To do so, set the --release-groups to 'all'

**HOWEVER...**

The server can be configured to only allow a specified group of people to do this.

If so, and you try to set a title's --release-groups to "all" you'll get an error telling you to contact those folks, and explain why you think this title should be automatically installed on every managed Mac. That team can then, if they approve, set the release-groups to 'all'

NOTE: If a title is set to `--release-groups all`, it cannot be set to `--self-service` for initial installation - because it is intially installed on all non-excluded computers.  However it can be set to `--self-service-updates`, so that updates to already-isntalled versions can happen via Self Service. (See below)

[ [ToC](#toc) ]

## Self Service

Xolo titles can be set to appear in Self Service, in a given category and with a specified icon, both for initial installs via a Policy, or updates via a Patch Policy.

For details, see [Self Service details](xadm-General-Usage.md#self-service)


[ [ToC](#toc) ]

## Freezing and Thawing

'Freezing' is a way to prevent computers from seeing the existence of a title in Xolo. It is just like using `--excluded-groups` in the settings for a title, but it applies to individual computers, not computer-groups, and is useful for one-off or temporary exclusions.

- 'Freezing' is exclusion for individual computers
- 'Exclusion' is freezing for computer groups

To 'freeze' a computer for a title, you use `xadm freeze [title] target [target...]` and provide the names of the computers as targets. 

You can also specify `--users/-u`  in which case the targets are usernames, and all the computers assigned to that user will be frozen.

Once frozen, whatever version they have currently installed will remain - all updates of the title will be ignored until they are 'thawed' for that title. This means if you freeze a computer that doesn't have the title installed yet, it will be frozen in that state, and never get installed.

This is useful when one or more teams using your software need to be locked in to a specific version for some time, while you continue to develop, pilot, and release new versions to the rest of the organization.

[ [ToC](#toc) ]

## MDM deployment

If the .pkg uploaded for a version is a 'distribution package' (a.k.a. 'product archive'), then xadm (on your own machine) can be used to install it on any managed Mac anywhere on the internet. See `xadm help deploy`. This uses Jamf Pro's ability to send the `InstallEnterpriseApplication` MDM command, to install the package.

Using xadm deploy is all about doing manual initial installs on machines that would not normally have a thing automatically installed. It means that instead of ssh'ing to the target computer and typing `sudo xolo install [title] [version]` you stay at your own machine and type  `xadm deploy [title] [version] [computer ...]`  

The MDM command to install the package will be queued up by Jamf Pro, and will happen whever the target computer comes online, anywhere in the world. This is useful when the target machine is not on the local network and you have no way to ssh into it.

Note: Any automatic installations will already happen anywhere on the internet, without the need for MDM deployment. This includes initial installation via membership in pilot or release groups or patch policy updates on any machine with a title already installed

In Xolo v2 and up, the server can be configured to automatically wrap component pkgs into distribution pkgs if needed.

[ [ToC](#toc) ]

## Changelog

The Xolo server maintains a change log of all changes to a title and its versions. See `xadm help changelog`

[ [ToC](#toc) ]

## JSON output

When using xadm to display info, reports, or lists of any kind, use the `--json` global option to get formatted JSON output, rather than text for human eyes. 

This can be useful when automating the use of xadm. 

[ [ToC](#toc) ]

## Xolo Server API

While `xadm` is the preferred way to interact with the Xolo server, all that interaction is done via an HTTPS API, by exchanging JSON data with specific endpoints on the server. Even though this has many similarities to a REST API, it wasn't developed with the standards of REST in mind, so we refrain from calling it that.

There may be times when you want to access the server using those endpoints yourself, rather than using `xadm`, for example, on a Continuous Integration node where you don't have ruby installed, and can't use xadm.

While doing so is not explicitly supported, the [API documentation](README-API) should help you do that if needed.

Since you'll be replicating some of what xadm does, feel free to look at the xolo-admin code, to see how it does its thing.

[ [ToC](#toc) ]

## Uninstallation

Jamf Pro sorta-mostly no longers supports un-installing the pkgs it installs via a policy action, scripts are recommended.

Xolo can be made to do so using Jamf-based scripts and a custom policy-trigger. Once a title is configured for uninstallation, `xolo uninstall <title>` will uninstall it. 

There are two ways to do this:

- A hand-written script that will run on the client machine.
  - Add this script to a title using the `--uninstall-script /path/to/local/copy/of/script` with either `xadm add-title` or `xadm edit-title`
  - It will be uploaded to the xoloserver, and then stored as a Jamf Pro script

  It's up to you to do whatever is needed to remove the title. This is useful when the title has it's own uninstaller that gets installed with the title.

- Provide the title with one or more 'uninstall-ids'. 

  These are package-identifiers in the OS's package DB, as shown in the output of `pkgutil --pkgs`. 
  
  Xolo will use the identifiers to create a zsh script that uses `pkgutil` to identify and delete every file installed by the identified packages. Folders that have any contents after deleting the installed files, are not deleted, which might leave odd droppings.
   
  - Enable this for a title using `--uninstall-ids com.company.app` with either `xadm add-title` or `xadm edit-title`
  - This will not work if the item was not installed using a .pkg, e.g. a user drag-installed an app from a mounted disk image, since there will be no entry for it in the package db.

  > **WARNING** <br/>
  > This is only recommended for very simple packages. Please test very carefully before using these scripts widely. Look at the script that is generated in Jamf Pro to see what it does.

In either case. the end result of the uninstall script should be that the title's app-name and app-bundle-id are no longer on the machine, or if the title uses a version-script, it returns no installed version.

NOTE: While uninstallation is required for a title to be 'expirable', for the most part, uninstall scripts are not needed. Please be sure it is needed before adding one.

[ [ToC](#toc) ]

## Expiration

Like its predecessor d3, Xolo can uninstall titles when they haven't been used in some period of time. 

To enable expiration:

- Add an uninstall script to the title (see above)
- Set an expiration period (number of days of disuse) for the title with `--expiration` 
- Set one or more paths to executables that must be used within the expiration period, with `--expire-paths`

Xolo's definition of 'usage' is based on the OS's `kMDItemLastUsedDate` which is the last time a thing was opened via LaunchServices (double-click, the 'open' command, a URL, etc). This might be problematic for folks who never quit Apps, so beware.

[ [ToC](#toc) ]

## Automated Cleanup

Every night, the xolo server automatically cleans up old versions like so:

- Delete any version that was skipped
  - Skipped means: never released, but older than the current release
  - This happens the night after any new release
- Delete any version that has been deprecated for more than some number of days
  - Deprecated means: was released, but now older than the current release
  - The exact number of days can be configured on the server, but defaults to 90
- Nag about old pilots
  - When a version has been in pilot for more than some number of days, monthly emails will be sent to the title's contact address asking someone to release it or delete it
  - The exact number of days can be configured on the server, but defaults to 180


As you can see from [What Xolo Does](What-Xolo-Does), for each Title and Version, there are many objects kept in Jamf Pro:  policies, packages, scripts, and more. 

In order to avoid bogging down the Jamf server with excess cruft, please delete any versions, or entire titles, if the are not needed anymore.

[ [ToC](#toc) ]

## Subscribed Titles - Xolo v2

### Patch Sources

Jamf's patch management system is based on "Patch Sources" - external servers that provide information about titles and their versions. Jamf Pro can be connected to any number of patch sources. Once connected, Jamf Pro can 'activate' or 'subscribe to' any of the titles offered by a patch source. Once subscribed, the title can be managed by Jamf Pro, and new versions can be deployed easily and somewhat automatically.

Patch sources do not provide the .pkg installers, just information defining a title and its versions, and notifications when new versions are available.

Jamf.com provides a built-in patch source with Jamf Pro which provides several hundred common third-party titles. Jamf.com updates those titles when new versions are available.

They also provide access to the "Title Editor" - a cloud-based 'custom' patch source where Jamf customers can define their own titles and versions.

Xolo is written on top of this Patch Management system and it uses the Title Editor as the patch source to maintain xolo-managed titles.

### Xolo's 'managed' vs 'subscribed' titles

Most titles in Xolo are 'managed' - All the definitions of the title and its versions are controlled by Xolo via someone using xadm. While Xolo uses the Title Editor patch source behind the scenes, it controls everything about the title and its versions.

Xolo v2 is able to 'subscribe' to titles managed by any patch source. For example, the title '1password 8' is available in the Jamf built-in patch source. Xolo will be able to subscribe to that title, in which case the basic definition of the title and its versions will come from that source, not under Xolo's control.

When new versions of a subscribed title appear, Jamf Pro will notify the Xolo server, which will automatically create the new version in xolo. By default, the xolo server will notify the contact email that a new version is available and needs a .pkg to be uploaded.

If the title is configured with AutoPkg integration (see below), then when the xoloserver receives notification from Jamf of a new version, a .pkg will be automatically created and uploaded, and if any pilot-groups are defined for the title, they will get the new version for piloting ASAP, automatically.

Titles developed at in-house will always be managed, but those published by third parties may be managed, or subscribed if they are available via a Patch Source.

__IMPORTANT__ : If a subscribed title has an Extension Attribute (aka `version-script`) _Someone MUST accept it in the Jamf Pro web app_  The server's `--jamf-auto-accept-xolo-eas` setting only applies to managed titles. 

### Enabling Subscribed Titles

#### Create a token

Create a token to be used by the Jamf Pro server for webhook authentication. Any sufficiently long, unique, and random value will work, for example the output of `uuidgen`. This value is basically a password and should be treated as such.

  - On the Xolo server machine, set the `subscription_webhook_token`configuration setting to use that value. 

    `xoloserver config --set --subscription-webhook-token 'something goes here'`

    Note that you don't need to put the value directly into the configuration, you can use external tools to retrieve it from a secrets-management system, or read it from a separate file. See [Sensitive Values in xoloserver config](installing-xoloserver.md#sensitive-values-in-xoloserver-config)

#### Optionally set an alert tool for subscribed titles

If you would like alerts about subscribed titles to use a different tool than normal Xolo alerts (or different options to the same tool), set the `subscription_updated_alert_tool` on the server.

#### Create a Jamf Pro Webhook

Create a Webhook in Jamf Pro that will send notifications to the xolo server when new versions are available to known titles

  - Navigate to Setting -> Global -> Webhooks

  - Click `+ New` in the upper right

  - Set an appropriate Display Name for the webhook, e.g. `Xolo Subscription Updates`

  - Make sure its enabled

  - The webhook URL will be the hostname of your xolo server followed by `subscribed-title-updates`. For example: 
    
    `https://my-xoloserver.mybiz.com/subscribed-title-updates`  

  - Set the authentication type to `Header Authentication`

  - The Header metadata JSON will look like this:
    
    `{ "Authorization": "Bearer token-goes-here" }`

    replacing `token-goes-here` with the token you created above.

  - The default timeouts should be fine, but feel free to adjust them if there's a lag between your Jamf Pro and Xolo servers.

  - Set the Content Type to JSON

  - Set the Webhook Event to `PatchSoftwareTitleUpdated`

    Its OK if you have other webhooks configured with that event, Jamf Pro will honor all of them, and the Xolo server will ignore events for titles it doen't know about.

<br/>

<img width="984" height="1152" alt="XoloSubscribedTitlesWebhook" src="https://github.com/user-attachments/assets/d61ba736-be32-4f3e-a375-40024f610c6f" />


### Creating a Subscribed Title

#### Get the Patch Source and Title ID for the desired title
To create a subscribed title, you need to know the name of the Patch Source providing it to Jamf Pro, as well as the "Title ID" for the title on that source.  

To see a list of titles available for subscription, use ` xadm list-available` which will show the Display Name, Publisher, Patch Source name, and Title ID for all available titles.

NOTE: Titles that are already subscribed in Xolo, or are activated in Jamf Patch outside of Xolo, will not be listed.

#### Add the title to Xolo

Use `xadm add-title` like normal, but: 

- Provide `--subscribed`, `--patch-source <name>`, and `--title-id <id>`
- Do not provide `--display-name`, `--publisher`, `--app-name`, `--app-bundle-id`, or `--version-script`
  - These values come from tjhe patch source
- Provide a `--description` and all other values as normal.

__NOTE__: Subscribed titles cannot be changed into managed titles, and vice versa.

[ [ToC](#toc) ]

## AutoPkg integration - Xolo v2

[AutoPkg](https://github.com/autopkg/autopkg) is a tool for automatically fetching and/or building .pkg installers for various titles, and can be used with any deployment system. It uses publicly available 'recipes' to download the latest version of some piece of software and if needed, build a .pkg installer. There are many repositories of recipes available online, covering thousands of titles.

Version 2 of Xolo is able to use AutoPkg to automatically acquire a .pkg whever a new version is created, for either a managed or a subscribed title.  

This basically means that, for such a title, no one should ever have to use the `--pkg-to-upload`  option when adding versions to managed titles, or when a subscribed title sees a new version.

Xolo's use of Autopkg is minimal. It expects AutoPkg to be installed and configured on the Xolo server machine totally separately from Xolo itself. To make a title use AutoPkg, you configure the server with the path to the `autopkg` executable, and the username of the local user that will execute it (autopkg cannot be run as root).  Then you set the title to know the name of the autopkg recipe it will use, and the directory where it will find the new .pkg after the recipe is run.

__IMPORTANT__: AutoPkg recipes are always run with `-k FAIL_RECIPES_WITHOUT_TRUST_INFO=yes`, and will fail if you have not 'trusted' them by making an override. See the [AutoPkg docs](https://github.com/autopkg/autopkg/wiki/Overview-of-Using-AutoPkg) for details.

After the recipe is run, xoloserver looks in the given directory, and uses the most recent .pkg file it finds there. 

Xoloserver then uses that .pkg exactly as it would a .pkg uploaded via `xadm`, uploading it to the distribution point(s). 

### Configuring Xolo to use AutoPkg 

#### Install AutoPkg on the Xolo Server host 

You can install AutoPkg as normal, using the instructions in the [AutoPkg Wiki](https://github.com/autopkg/autopkg/wiki/Getting-Started)

- If needed, create a local user account to install and run autopkg

- Create an override for any recipes you plan to use with Xolo. You don't need to modify the override, but it must exist.

- Run a few recipes manually to make sure things are working
  - Be sure to grant any TCC access required, so that everything works when the xoloserver runs recipes

#### Configure xoloserver to use AutoPkg

 - On the Xolo server machine
   - set the `autopkg_executable`configuration setting: 

      `xoloserver config --set --autopkg-executable '/path/to/autopkg'`

   - set the `autopkg_user`configuration setting: 

      `xoloserver config --set --autopkg-user 'username'`

    - If any recipes will use that user's login keychain (e.g. to sign things) set the `autopkg_user_keychain_pw`configuration setting: 

      `xoloserver config --set --autopkg-user-keychain-pw 'something goes here'`

      If this is set, xoloserver will unlock the keychain before running any recipes.

      Note that you don't need to put the password directly into the configuration, you can use external tools to retrieve it from a secrets-management system, or read it from a separate file. See [Sensitive Values in xoloserver config](installing-xoloserver.md#sensitive-values-in-xoloserver-config)

    - If you would like xoloserver to automatically sign any un-signed .pkg files created by autopkg, set the `sign_autopkg_pkgs` setting: 
      
      `xoloserver config --set --sign-autopkg-pkgs`

      This is similar to, but separate from the general `--sign-pkgs` setting, which only applies to managed titles.

      __WARNING__: Signing packages acquired automatically has inherent security risks - be sure you trust your autopkg recipes before enabling this!

#### Configure a Title to use AutoPkg

When adding or editing a title, set these values:

- `--autopkg-recipe 'RecipeName.pkg` 
  - Usually you'll want `.pkg` or `.download` recipes

- `--autopkg-dir /path/to/dir/with/new/pkg/` 
  - The absolute path to the directory that will contain the .pkg after the recipe has run.

## Subscribed and AutoPkg Together or Not

Subscribed titles and AutoPkg are separate-but-related features. They will often be used together, but don't have to be:

| | Uploaded Pkgs | AutoPkg Pkgs |
|---|---|---|
| __Managed Titles__ | This is the 'normal' kind of xolo title. Versions are added with `xadm add-version` and either then, or later with `edit-version` , someone must use `--pkg-to-upload` to provide a .pkg for the version.  | Versions must still be added with `xadm add-version` but when that happens, the package for the version will be automatically acquired by the server using AutoPkg. If there are problems with the AutoPkg process, a pkg can be manually re-uploaded with `xadm edit-version <title> <version> --pkg-to-upload /path/to/local/installer.pkg` |
| __Subscribed Titles__ | When xoloserver learns that a new version is available, it will automatically do the equivalent of `xadm add-version` and will send notifications and emails telling someone to acquire an appropriate .pkg and upload it with `xadm edit-version <title> <version> --pkg-to-upload /path/to/local/installer.pkg` | When xoloserver learns that a new version is available, it will automatically do the equivalent of xadm add-version and when that happens, the package for the version will be automatically acquired by the server using AutoPkg. Notifications will be sent saying that the new version is available for pilot. (Releasing of versions is never automated, nor should you ever automate it!) |

### Auto-releasing

**WARNING** Be sure you trust the output of your AutoPkg recipes before enabling Auto-Releasing for a title.

If a title is both subscribed, and uses AutoPkg, then you can specify an `--auto-release-delay X`, where X is some number of days between the appearance of a new version, and it being automatically released, as if someone did `xadm release title version`.

Setting this to 7 means that a week after a new version appears as a pilot, it will automatically be released. The delay period should be used for piloting the version, either automatically using pilot-groups, or manually. **USE WITH CAUTION**

Setting it to zero means that new versions will be released at the next nightly auto-release task. This means you probably won't have a chance to pilot it. **USE WITH EXTREME CAUTION**
                                     
To unset, meaning versions are never auto-released, use 'none'
                                     
Auto-release happens during the server's nightly maintenance between 2-3am.


[ [ToC](#toc) ]