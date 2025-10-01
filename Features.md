# Features of Xolo

In no particular order...

## Package Signing

The Xolo server can be configured to automatically sign .pkg files uploaded to it, unless it is already signed with a valid signature (by you or the publisher). Doing so will use the same keychain and identiry that it uses to sign the `xolo-client-data.pkg`.

NOTE: While it may seem insecure to allow the server to sign pkgs, consider:
- Users of xadm are authenticated and authorized to use the server (see 'admin_jamf_group')
- You don't need to distribute your signing certificates to a wide group of individual developers.
- While you need to trust your xadm users not to upload a malicious pkg, this would be true
  even if you deployed the certs to them, so keeping the certs on the server is more secure.
  
If this feature olks using xadm do not need to sign their .pkgs. However...

### Don't forget to Sign Your Apps!

While Xolo will sign your .pkg files, it cannot do anything with the contents of those packages. 

If you are installing any apps or other executables that require signing, you probably need to sign them with an appropriate Application signing identity. Xolo will also not sign any embedded component packages. While signing component packages may not be totally necessary, it helps ensure secure package deployment. 


## Pilot, Release, and Excluded Groups

### Pilot Groups
Versions can be configured with one or more 'pilot-groups', Jamf computer groups that will automatically have the version installed as soon as you've created it, before you release it. You can use different groups for different versions.

By default, a new version will inherit the pilot groups from the previous verson.

This can be useful if you have multiple simultaneous branches of development for your software, and want to test them on different groups of Macs at the same time.

When a new version is added, and its status is pilot, the scope-target of the initial auto-install policy is set to the pilot group(s). For those with the title already installed, the scope targets of the patch policy is also set to the pilot group(s). Macs in these groups should get the new version at the next checkin.

The pilot groups only define which Macs will get the new version _automatically_ and immediately. It can be manually installed for piloting on any Mac that isn't excluded, using either `xadm deploy [title] [version] [computer ...]` from your own Mac, or `sudo xolo install [title] [version]` on the desired Mac.

### Release Groups

Release groups can be assigned per title. 

When a version is released the scope-target of the initial auto-install policy is changed to the release group(s). Macs in these groups that do not already have the title installed should get it at the next checkin.

For those with the title already installed, the scope targets of the patch policy is also set to all computers, meaning all computers with an older version installed will get the update. Macs running newer, pilot versions should be unaffected.

### Excluded Groups

Excluded groups can be assigned per title. 

Computers in these groups will never have any version of the title installed via the Xolo-maintained policies. 

It will not be available for manual or self service installation. 

In addition to the excluded groups defined per title, the Xolo server can be configured with a single group that is always excluded from everything in Xolo. 

Computers that are 'frozen' for a title are also excluded from all policies related to the title.


## Releasing to all computers

Some titles need to be deployed to all computers (that aren't otherwise excluded).

To do so, set the --release-groups to 'all'

**HOWEVER...**

The server can be configured to only allow a specified group of people to do this.

If so, and you try to set a title's --release-groups to "all" you'll get an error telling you to contact those folks, and explain why you think this title should be automatically installed on every managed Mac. That team can then, if they approve, set the release-groups to 'all'

NOTE: Items in Self Service are available to all except the excluded groups, and do not require approval.

## Self Service

Titles can be made to appear in Self Service using xadm, in a specific Category and with an icon (transparent PNG strongly preferred).

When a title is configured to be in Self Service, only the currently-released version is availble. If no versions are released yet, it won't appear in Self Service.

It will be visible to all computers that are not excluded, so if you need to limit who can see it, be sure to exclude all who should not see it.

## Freezing and Thawing

To 'freeze' a computer or computer group for a title, you use `xadm` and provide the names of the computers or groups. 

Once frozen, whatever version they have currently installed will remain - all updates of the title will be ignored until they are 'thawed' for that title. This means if you freeze a computer that doesn't have the title installed yet, it will never get installed.

This is useful when one or more teams using your software need to be locked in to a specific version for some time, while you continue to develop, pilot, and release new versions to the rest of the organization.

## MDM deployment

If the .pkg uploaded for a version is a 'distribution package' (a.k.a. 'product archive'), then xadm (on your own machine) can be used to install it on any managed anywhere on the internet. See xadm help deploy

Using xadm deploy is all about doing manual initial installs on machines that would not normally have a thing automatically installed. It means that instead of ssh'ing to the target computer and typing `sudo xolo install [title] [version]` you stay at your own machine and type  `xadm deploy [title] [version] [computer ...]`  

The MDM command to install the package will be queued up by Jamf Pro, and will happen whever the target computer comes online, anywhere in the world. This is useful when the target machine is not on the local network and you have no way to ssh into it.

Note: Any automatic installations will already happen anywhere on the internet, without the need for MDM deployment, be that initial installation via membership in pilot or release groups or updates on any machine with a title already installed

## Changelog

The Xolo server maintains a change log of all changes to a title and its versions. See `xadm help changelog`

## JSON output

When using xadm to display info, reports, or lists of any kind, use the --json  global option to get formatted JSON output, rather than text for human eyes. 

This can be useful when automating the use of xadm. 

## Xolo Server API

While `xadm` is the preferred way to interact with the Xolo server, all that interaction is done via an HTTPS API, by exchanging JSON data with specific endpoints on the server. Even though this has many similarities to a REST API, it wasn't developed with the standards of REST in mind, so we refrain from calling it that.

There may be times when you want to access the server using those endpoints yourself, rather than using `xadm`, for example, on a Continuous Integration node where you don't have ruby installed, and can't use xadm.

While doing so is not explicitly supported, the [API documentation](README-API) should help you do that if needed.

Since you'll be replicating some of what xadm does, feel free to look at the xolo-admin code, to see how it does its thing.

## Uninstallation

Jamf Pro sorta-kinda no longers supports un-installing the pkgs it installs. Xolo can be made to do so using Jamf-based scripts and a custom policy-trigger. There are two ways to do this:

- A hand-written script that will run on the client machine.

  It's up to you to do whatever is needed to remove the title. This is useful when the title has it's own uninstaller that gets installed with the title.

- Provide the title with one or more 'uninstall-ids'. 

  These are package-identifiers in the OS's package DB, as shown in the output of `pkgutil --pkgs`. 
  
  Xolo will use the identifiers to create a zsh script that uses `pkgutil` to identify and delete every file installed by the identified packages.

In either case. the end result of the uninstall script should be that the title's app-name and app-bundle-id are no longer on the machine, or if the title uses a version-script, it returns no installed version.

NOTE: While uninstallation is required for a title to be 'expirable', for the most part, uninstall scripts are not needed. Please be sure it is needed before adding one.

## Expiration

Like its predecessor d3, Xolo can uninstall titles when they haven't been used in some period of time. 

To enable expiration:

- Add an uninstall script to the title (see above)
- Set an expiration period (number of days of disuse) for the title with `--expiration` 
- Set one or more paths to executables that must be used within the expiration period, with `--expire-paths`

Xolo's definition of 'usage' is based on the OS's `kMDItemLastUsedDate` which is the last time a thing was opened via LaunchServices (double-click, the 'open' command, a URL, etc).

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


As you can see above, for each Title and Version, there are many  objects kept in jamf - policies, packages, scripts, and more. As of June 2025, there are a total of 525 versions and 300 titles in d3, so that's a good indicator of how many objects Jamf will have to maintain for xolo.
In order to avoid bogging down the Jamf server with excess cruft, please delete any versions, or entire titles, if the are not needed anymore.
Please DO NOT use xolo as an archive of your code. There are far more appropriate ways to store old versions in case you need to roll back, or re-install.

## Improved handling of third party Titles (Coming in v2)
Xolo will eventually (in v2) be able to automate the acquisition and piloting of titles that come from other sources than Pixar and may be hosted on other Patch Sources such as the built-in Jamf Pro patch source maintained by Jamf.com
Titles developed/created at Pixar should be fully maintained by Xolo and hosted in our Title Editor Patch Source.
AutoPilot
This will be based on aurica's existing d3-based AutoPilot code. It uses 'AutoPkg' (https://github.com/autopkg/autopkg) to fetch updates and, if needed, build .pkg installers for them.
There are two scenarios for Xolo using AutoPilot
A third-party title (e.g. Final Draft) is hosted totally by xolo
It is added to our Title Editor instance as the Patch Source for Jamf Pro, just like with Pixar-developed titles
A regular process on the xolo server uses AutoPkg to look for new versions
When a new version is found, the xolo server uses AutoPkg to get the installer.pkg
The xolo server then does the equivalent of xadm add-version
A third-party title (e.g. Firefox) is subscribed-to via some other Patch Source, such as the Jamf built-in Patch Source
When a new version is available, Jamf Pro sends a webhook event to the xolo server
The xolo server uses AutoPkg to get the installer.pkg
The xolo server does the equivalent of xadm add-version
with modifications because we don't host the Patch Source and have minimal control over the title definition.
Appropriate notifications are sent to let someone know the new version is available for piloting
