

# General Usage Tips for `xadm`

The Xolo admin tool `xadm` has many options and sub-commands. For detailed help output, use `xadm help` or `xadm help [command]`. 

All of that help output is also available [here in the wiki](README-HELP-OUTPUT).

The general format of xadm commands is: 

> `xadm [global options] command [target] [command-options]`

The global options affect the overall behavior of xadm. The command options are specific to each xadm command

<!-- TOC -->

- [Walkthru](#walkthru)
- [Descriptions](#descriptions)
- [App Bundles and Version Scripts](#app-bundles-and-version-scripts)
  - [App Bundles - preferred](#app-bundles---preferred)
  - [Version Scripts - if needed](#version-scripts---if-needed)
  - [Best Practices if no App Bundle is installed normally.](#best-practices-if-no-app-bundle-is-installed-normally)
    - [Using a Dummy App to hold the version number](#using-a-dummy-app-to-hold-the-version-number)
    - [Using a two-line version script that reads a file](#using-a-two-line-version-script-that-reads-a-file)
    - [Using an executable deployed by your title](#using-an-executable-deployed-by-your-title)
- [Self Service](#self-service)
  - [Initial Installation](#initial-installation)
  - [Updates](#updates)
- [Pilot, Release, Excluded and Target Groups](#pilot-release-excluded-and-target-groups)
  - [Summary](#summary)
    - [Pilot Groups](#pilot-groups)
    - [Release Groups](#release-groups)
    - [Excluded Groups](#excluded-groups)
    - [Target Groups](#target-groups)
- [Re-uploading .pkg files](#re-uploading-pkg-files)

<!-- /TOC -->

## Walkthru

The `--walkthru`/`-w` global option will run `xadm` in interactive mode. Rather than giving the command options as CLI flags, you will be presented with a menu-driven interface where you can enter the values as needed.

Here's an example using `xadm --walkthru edit-version xolotest 1.0.0`

```
------------------------------------------------
Editing Version '1.0.0' of Xolo Title 'xolotest'
------------------------------------------------
Current Settings => New Settings

1. Publish Date: 2025-09-28 00:00:00 -0700
2. Minimum OS: 13
3. Maximum OS: 
4. Reboot: false
5. Standalone: true
6. KillApps: 
7. Pilot Computer Groups: xolotest-smartgroup
8. Upload Package: xolotest-100.pkg
9. Cancel
10. Done

Your Choice: 
```

When you select a value to enter, a description of the value is shown, followed by a prompt for you to enter the new value.

If the item takes multiple values (e.g. KillApps, or Excluded Groups) you'll just see another prompt after you type enter/return. Just keep entering desired values, and enter an 'x' when you're done.  To remove all values from such an item, use 'none'.

Values you enter are validated as you enter them. If not valid, you'll see an error message and a new prompt. Use 'x' to get out of ongoing error prompts.

[Top](#general-usage-tips-for-xadm)

## Descriptions

When creating a title, you are required to provide a description that is at least 25 characters long.

This may seem arbitrary, but without leveraging some kind of AI to enforce 'good' descriptions, it is a decent workaround.

Why enforce good descriptions?

Because many times over the years we've been frustrated by unfamiliar d3 packages with no description, or even worse, a description that only says "Installs [title]" (llke, really, I wouldn't have known that 🤦 )

What is a 'good' description? Here are some pointers:

- Tells you what the title is, what it does, what it's for.
- Includes, if available, links or pointers to more detailed info about the title
- Anything else that might help the reader know why the title exists in Xolo

Xolo also requires contact email addresses for all titles - usually the team that maintains the title in xolo. Team or group addresses are preferred, since individuals occasionally leave. Xolo also records who adds, edits, releases, or deletes any versions or titles

[Top](#general-usage-tips-for-xadm)

## App Bundles and Version Scripts

Jamf Pro's Patch Management System needs a way to learn not only IF a title is installed on a Mac, but which version is installed. It does this in one of two ways:

- The name and id of an 'App Bundle'
- The output of an 'Extension Attribute' script, which Xolo cals a 'version-script'

[Top](#general-usage-tips-for-xadm)

### App Bundles - preferred

Double-clickable apps in macOS are directories with names ending in .app, containing a standard group of files and executables. One file they contain is called `Info.plist` an xml file which defines many things about the app, including a unique identifier, and the current version.

As part of its normal management process, Jamf Pro gathers data from the Info.plist of all apps installed in known directories. Jamf can then use an app's name, e.g. 'Google Chrome.app' and its "bundle id", e.g. 'com.google.chrome' to know which version of that title is installed.

If a title installs an app bundle into a normal location (e.g. /Applications) and the CFBundleShortVersionString in the Info.plist is the version of the title as a whole, then using the app bundle is the best way for Jamf and Xolo to know what version is installed. 

To do so, you provide `--app-name` and `--app-bundle-id` when running `xadm add-title`. To find those values:

- The app name is what you see in the Finder, including the '.app', e.g. 'Google Chrome.app'
- To find the bundle id, you need to look at the app's Info.plist:
  - Right-click on the app icon and choose 'Show Package Contents'
  - In there will be a 'Contents' folder, and in there will be 'Info.plist'
  - Open Info.plist in a text editor, or view its contents in a terminal - its a normal XML plist look for the key CFBundleIdentifier its value is the bundle id you want. Its usually something like 'com.google.chrome'

> IMPORTANT: Use the correct version <br/>
> When creating versions with `xadm add-version [title] [version]` the [version] string you use MUST match the value in the Info.plist CFBundleShortVersionString key. You can also see this in the Finder by using 'Get Info...' on the .app icon.
> Even if the publisher shows something different on their website or in their documentation, the value in the Info.plist is what Jamf & Xolo look at.

[Top](#general-usage-tips-for-xadm)

### Version Scripts - if needed

If a title doesn't install an app bundle, Jamf Patch Management requires a custom script that it can run on every managed mac to determine which, if any, version of a title is installed. It stores this script in an 'Extension Attribute'. Xolo calls these scripts 'version scripts'.

The script can do whatever it needs to learn the currently installed version. It must send that version to standard output, wrapped in a 'result' xml tag, like so: \<result>1.23.4\</result> (if the title isn't installed, the tag should be empty: \<result>\</result>

This script is run on every managed mac, every time it gathers inventory data to send to Jamf (called 'running a recon'). This can happen several times per day.

Unfortunately, the Extension Attribute data that is part of the Patch Management system is not accessible to other parts of Jamf Pro. But Xolo needs to use that data to maintain a 'smart group' separate from the Patch Management system. This means that Xolo maintains two exact copies of the script in Jamf - the Patch Management Extension Attribute and the 'normal' Extension Attribute - and both of them get run at every recon. So if there are 50 titles that use version scripts, that's 100 scripts that get run on every Mac, at every recon.

As you can see, its wise to limit the number of titles that use version scripts.

Also, as with the important note above, the xolo version string must match the value in the result tag.

[Top](#general-usage-tips-for-xadm)

### Best Practices if no App Bundle is installed normally.

If a title doesn't normally install a real app bundle, here's how to get the right info into Jamf.

#### Using a Dummy App to hold the version number

Using a 'fake' app bundle is the preferred way to do this, since it doesn't add extra overhead to running a recon on all managed Macs. You can think of such an app as a 'receipt' that can be easily inventoried by Jamf Pro.

You can use Script Editor build a simple tiny Applescript .app that does nothing. It will have an Info.plist which you can edit with an appropriate `CFBundleIdentifier` and `CFBundleShortVersionString`

1. Launch Script Editor, creating a new document
2. The script contents should be nothing but the word `return`
3. Save the script as an Application, giving it an appropriate name, e.g. MyTitleXoloVersion.app
4. Edit the Info.plist inside the .app
5. Set the `CFBundleName` key to your chosen name, without the .app, e.g. 'MyTitleXoloVersion'
6. Set the `CFBundleIdentifier` key to your chosen id: 'org.myorg.mytitle'
8. When creating your title in Xolo with xadm, use `--app-name 'MyTitleXoloVersion.app' --app-bundle-id 'org.myorg.mytitle'`
7. Add the app to your project source, deploying it to a folder where it will be seen by Jamf Pro
9. Then every time you package up a new version of your project, update the `CFBundleShortVersionString` key in the Info.plist to the new version string

The last step can be automated in a CI/CD pipeline, XCode build script, or other means.

It is unlikely (TBD) that you need to sign this app - it literally does nothing so there's no reason to run it, and no need to sign it. It exists merely as an efficient way for Jamf Pro to know what version of your title is installed.

[Top](#general-usage-tips-for-xadm)

#### Using a two-line version script that reads a file

If you absolutely need a script, here's a simple, standardized way to do it

- Create a file in your project that contains only the current version.
- Deploy that file via the installer .pkg

Any out-of-the-way directory works as a location for the file.

When packaging a new version of your title, this file can be created/updated by an automated process such as a CI/CD pipeline, XCode build script, or other means.

Then the version-script for your xolo title can be just 2 lines of code:

```shell
#!/bin/zsh
[[ -f '/Library/Application Support/xolo-versions/mytitle' ]] && res=$(< '/Library/Application Support/xolo-versions/mytitle' )
echo "<result>$res</result>"
```

#### Using an executable deployed by your title

If your title installs an executable command-line tool, e.g. `/usr/local/bin/my-cli-tool` and you can make it spit out the version, e.g. with a `--version` option, then your version script can just use that instead of a special file.

```shell
#!/bin/zsh
[[ -x /usr/local/bin/my-cli-tool ]] && res=$( /usr/local/bin/my-cli-tool --version )
echo "<result>$res</result>"
```

[Top](#general-usage-tips-for-xadm)

## Self Service

### Initial Installation

Titles can be made to appear in Self Service for initial installtion using `xadm`, in a specific Category and with an icon. The title's description and display-name are also shown in Self Service.

This is done using the `--self-service` option to `xadm add-title` or `xadm edit-title`. If not already set, you must provide a `--self-service-category` and should provide a `--self-service-icon`.

When a title is configured to be in Self Service, only the currently-released version is availble. If no versions are released yet, it won't appear in Self Service.

It will be visible to all computers that are not excluded, so if you need to limit who can see it, be sure to use `--excluded-groups` for all who should not see it, or use `--target-groups` to limit who can see it.

Initial installation (or re-installation) via Self Service is not available to titles with their `--release-groups` set to `all`.  See [Releasing to all computers](#releasing-to-all-computers)

### Updates

Titles can take the `--self-service-updates` boolean option. This affects whether new versions pushed out via Patch Policies appear in Self Service or not. This setting is independent of the `--self-service` option (see above). Unlike that setting, this can be set when the release-group is 'all'.

By default this is false, Patch Policies for versions will be set to 'Install Automatically'.

If set to true, Patch Policies for versions will be set to 'Make Available in Self Service' and the version will appear in the Updates section of Self Service when available. 

The update won't happen until the user clicks a button, or the 7-day deadline passes. Notifications will be displayed daily.

When installing automatically, or when the Self Service deadline passes, the update will happen at the checkin after the next recon. If the version has any KillApps, the user will be prompted to quit them, with a grace period of 15 minutes before the update starts.

Any Self Service icon uploaded for the title will be used for its versions. If needed, upload one for the title with 'xadm edit-title `--self-service-icon /path/to/image/file'` (the title itself doesn't need to be in Self Service)

For overall simplicity, some related values are hard-coded into Xolo:

- When via Self Service:
  - Install Button Text: 'Update'
  - Notifications: Via Self Service and Notification Center
  - Notification Frequency: 24 hours
  - Update Deadline: 7 days

- When Automatic, or the deadline passes:
  - Grace Period: 15 minutes
  - Alert Subject: 'Important'
  - Alert Message: '$APP_NAMES will quit in $DELAY_MINUTES minutes so that $SOFTWARE_TITLE can be updated. Please save anything you are working on and quit the app(s).'

You are welcome to manually change these in the Xolo-maintained Patch Policy, but remember:
- Manual changes will not carry over to the next version
- When a version is 'repaired' it will be reset to these default vaules.

While we may implement server-side settings to configure these values for all of Xolo, it is unlikely we'll implement them at the level of each version. 

[Top](#general-usage-tips-for-xadm)


## Pilot, Release, Excluded and Target Groups

### Summary

- Pilot and Release groups specify which computers will get things installed _automatically_, and when.
- Excluded and Target groups specify which computers can even see that a title is available in Xolo.
  - See also [Freezing and Thawing](#freezing-and-thawing)

#### Pilot Groups

Versions can be configured with one or more 'pilot-groups', Jamf computer groups that will automatically have the version installed or updated as soon as you've created it, before you release it. You can use different groups for different versions.

By default, a new version will inherit the pilot groups from the previous verson, or use those defined for the title as a whole.

This can be useful if you have multiple simultaneous branches of development for your software, and want to test them on different groups of Macs at the same time.

When a new version is added, and its status is pilot, the scope-target of the initial auto-install policy is set to the pilot group(s). For those with the title already installed, the scope targets of the patch policy is also set to the pilot group(s). Macs in these groups should get the new version at the next checkin.

The pilot groups only define which Macs will get the new version _automatically_ and immediately. It can be manually installed for piloting on any Mac that isn't excluded, using either `xadm deploy [title] [version] [computer ...]` from your own Mac, or `sudo xolo install [title] [version]` on the desired Mac.

#### Release Groups

Release groups can be assigned per title. Release groups define computers that will have the _initial installation_ of the current-release of a title happen automatically.

When a version is released, the scope-target of the initial auto-install policy is changed to the release group(s). Macs in these groups that do not already have the title installed should get it at the next checkin.

The release groups only affect the _automatic_ initial installation of the released version a title. All computers that are not excluded can have any version of any title manually installed via `xadm deploy` or `sudo xolo install`

For those with the title already installed the release group doesn't matter. Upon release, the scope targets of the patch policy is set to all computers, meaning all non-excluded computers with an older version installed will get the update. Macs running newer, pilot versions should be unaffected. This happens regardless of the release groups.

#### Excluded Groups

Excluded groups can be assigned per title. 

Computers in these groups will never have any version of the title installed via the Xolo-maintained policies. The title is not accessible to members of these groups; the groups are part of the Jamf scope-exclusions for all Jamf objects related to the title.

It will not be available for manual or self service installation. 

In addition to the excluded groups defined per title, the Xolo server can be configured with a single group that is always excluded from everything in Xolo. 

Computers that are 'frozen' for a title are also excluded from all policies related to the title (see [Freezing and Thawing](#freezing-and-thawing) below). 

- 'Freezing' is exclusion for individual computers
- 'Exclusion' is freezing for computer groups

#### Target Groups

Target groups can be assigned per title. They are the opposite of excluded groups.

ONLY computers in these groups will ever be able to see the title via the Xolo-maintained policies. The title is only accessible to members of these groups. This allows defining a small-ish group of computers as the only ones for which the title can be installed or updated, as opposed to a large-ish group that contains computers NOT allowed to access the title.

A special smart-group is maintained that contains computers NOT in the target-groups. That smart-group is part of the Jamf scope-exclusions for all Jamf objects related to the title.

The reason for this process is two-fold:

- Using these groups as scope-targets would interfere with how Xolo implements 'release-groups' (see above)
- We really want to use these groups as scope-limitations, but Jamf doesn't allow using computer groups as limitations.

[Top](#general-usage-tips-for-xadm)

## Re-uploading .pkg files

Sometimes the .pkg installer you provide for a version has problems, even if the software it installs doesn't.

Once you have a new, functional .pkg, you don't need to delete the version from xolo and recreate it - just tell it to use your new .pkg:

    xadm edit-version [title] [version] --pkg-to-upload /path/to/new/.pkg

This will upload the new .pkg file, replacing the existing one. 

All xolo .pkg files will be renamed on their way to the final distribution servers. The initial upload for a version will be `xolo-<title>-<version>.pkg` , the first re-upload will be `xolo-<title>-<version>_2_.pkg` , any later re-uploads will increment the integer before the .pkg.

Any normal delay for the new pkg to propagate to all distribution points still applies.

After uploading to the primary dist. point, xoloserver will wait some time for the pkg to propagate to the dist. points. If your primary dist. point is a Cloud Dist. Point, xoloserver will wait until the pkg appears there. If not, it will wait for 15 minutes.

Then it will enable (if needed), and flush the logs for the 'xolo-[title]-[version]-auto-reinstall' policy, causing the new pkg to be installed wherever that version is already installed. This policy is needed because the version string didn't change, so the patch policy won't do anything to re-deploy the new pkg.

[Top](#general-usage-tips-for-xadm)

