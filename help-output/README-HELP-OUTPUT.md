# Xolo Help Output

Eventually I'll write proper online documentation.

But in the  meantime, here's all the possible help output from `xadm` `xoloserver` and `xolo`

I'll try to keep these pages updated as the output itself is updated.

## xadm

This is the Xolo admin tool, used for managing titles and versions via Xolo. It is a command-line tool, which can be used in a terminal session via CLI options or an interactive menu. It can also be used with CLI options in automated processes like CI/CD tasks and build-scripts.

It is also used by server-admins to perform some server-level tasks on-demand.

Here is the 'help' output for `xadm` itself (including global options for all sub-commands) as well as all possible sub-commands.

- [xadm help](1.0-xadm-help)
- [xadm help config](1.1-xadm-help-config)
- [xadm help list-titles](2.0-xadm-help-list-titles)
- [xadm help add-title](2.1-xadm-help-add-title)
- [xadm help edit-title](2.2-xadm-help-edit-title)
- [xadm help delete-title](2.3-xadm-help-delete-title)
- [xadm help freeze](2.4-xadm-help-freeze)
- [xadm help thaw](2.5-xadm-help-thaw)
- [xadm help list-frozen](2.6-xadm-help-list-frozen)
- [xadm help list-versions](2.7-xadm-help-list-versions)
- [xadm help changelog](2.8-xadm-help-changelog)
- [xadm help add-version](3.0-xadm-help-add-version)
- [xadm help edit-version](3.1-xadm-help-edit-version)
- [xadm help delete-version](3.2-xadm-help-delete-version)
- [xadm help release](3.3-xadm-help-release)
- [xadm help search](4.0-xadm-help-search)
- [xadm help report](4.1-xadm-help-report)
- [xadm help list-groups](4.2-xadm-help-list-groups)
- [xadm help list-categories](4.3-xadm-help-list-categories)
- [xadm help list-available](4.7-xadm-help-list-available)
- [xadm help deploy](4.4-xadm-help-deploy)
- [xadm help repair](4.5-xadm-help-repair)
- [xadm help save-client](4.6-xadm-help-save-client)
- [xadm help server-status](5.0-xadm-help-server-status)
- [xadm help set-server-log-level](5.1-xadm-help-set-server-log-level)
- [xadm help rotate-server-logs](5.2-xadm-help-rotate-server-logs)
- [xadm help update-client-data](5.3-xadm-help-update-client-data)
- [xadm help run-server-cleanup](5.4-xadm-help-run-server-cleanup)
- [xadm help shutdown-server](5.5-xadm-help-shutdown-server)

## xolo

This is the client-side tool for installing, uninstalling and related tasks on managed Macs. Unlike xadm and xoloserver, which are large complex tools written in ruby, xolo itself is a zsh script, basically a glorified wrapper around the `jamf policy` command.

- [xolo help](6.0-xolo-help)

## xoloserver

This is the https server that ties everything together, acting as the communicator between xadm, Jamf Pro, and the Title Editor, and maintaining some of its own info about titles and versions in xolo.

The output of `xoloserver config --help` provides full documentation for all server configuration options.

- [xoloserver help](7.0-xoloserver-help)
- [xoloserver config --help](7.1-xoloserver-config-help)