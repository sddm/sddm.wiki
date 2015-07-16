The SDDM team is proud to announce the release 0.12.0 of SDDM, the Simple Desktop Display Manager.

SDDM is made possible thanks to the collaborative work of the Maui Project, KDE and LXDE, as well as the help and contributions from dozens of other developers.

This release features work-in-progress support for Wayland sessions. Note that while Wayland sessions are recognized and listed, they are not usable yet.

Release notes:
 * BACKWARDS-INCOMPATIBLE: SDDM now depends on Qt >= 5.3
 * BACKWARDS-INCOMPATIBLE: Display setup script is now killed if it hasn't finished within 30 seconds.
 * LICENSING: The Maldives non-free background has been replaced by a CC-BY-SA alternative
 * WAYLAND: List Wayland sessions on the greeter
 * CONFIG: New sddm.conf option `XephyrPath` (defaults to /usr/bin/Xephyr)
 * THEMES: Assorted improvements to the default theme
 * BUGFIX: Honor TryExec in Xsession desktop files
 * BUGFIX: Fix session startup on zsh
 * BUILD: Allow setting a custom DBUS_CONFIG_FILENAME at compile time
 * BUILD: Allow SYSTEMD_SYSTEM_UNIT_DIR to be overridden at compile time
 * BUILD: Allow QT_IMPORTS_DIR to be overridden at compile time
 * BUILD: No longer hardcode min/max UIDs, allow setting UID_MIN and UID_MAX at compile time
 * BUILD: Assorted FreeBSD fixes
 * TRANSLATIONS: Added Arabic, contributed by Safa Alfulaij
 * TRANSLATIONS: Added Hungarian, contributed by @mortein79
 * TRANSLATIONS: Various i18n updates and improvements

The list of changes is also available in our CHANGELOG file:
  https://github.com/sddm/sddm/blob/v0.12.0/ChangeLog

The SDDM team is working very hard towards SDDM 1.0.0. Want to help us? Want to join us? Found any bugs? Please file bug reports and pull requests on our Github tracker:
  https://github.com/sddm/sddm/issues

The 0.10.0 sources are hosted on Github. Please see the "INSTALL" file for build instructions.
  https://github.com/sddm/sddm/releases/tag/v0.12.0

We would like to thank the following developers for their contributions to this release:
...