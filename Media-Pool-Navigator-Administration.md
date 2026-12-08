This guide provides information for installing and maintaining Media Pool Navigator.

# Installation

## Prerequisites

Before installing, the following requirements must be fulfilled:

- Davinci Resolve Studio 21.2+ installed with a valid license
- Python 3.12+ installed

## Installing Media Pool Navigator

1. From the [Releases](/mjiggidy/resolve-mediapool-navigator/releases) page, spin down the "Assets" group under the release notes to reveal links to download the installers
2. Download the appropriate installer for macOS or Windows
   - *At this time, Blackmagic does not support Workflow Integration plugins on Linux*
3. Run the installer with admin privileges
4. By default, Media Pool Navigator is installed for all users on the system (hence the admin privileges), in Resolve's Workflow Integration Plugins folder:
   - macOS: `/Library/Application Support/Blackmagic Design/DaVinci Resolve/Workflow Integration Plugins/`
   - Windows: `%programdata%/Blackmagic Design/DaVinci Resolve/Support/Workflow Integration Plugins/`
5. If Resolve was running while installation took place, restart Resolve

## Upgrading Media Pool Navigator

Upgrading to a new version of Media Pool Navigator is as simple as [installing](#installing-media-pool-navigator) the new version.  User settings (such as bookmarks) will be maintained, although backups are always encouraged.

# User Settings and Logs

While the plugin itself is installed system-wide, settings are saved per-user.  This means each user on a system maintains their own bookmarks and window settings, as well as their own application logs.

