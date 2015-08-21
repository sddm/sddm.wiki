The SDDM team is proud to announce the release 0.12.0 of SDDM,
the Simple Desktop Display Manager.

SDDM is made possible thanks to the collaborative work of the Hawaii,
KDE and LXDE projects, as well as the help and contributions from dozens
of other developers.

This release features working Wayland sessions for the first time, but the
greeter is still running on Xorg. This means that you will be able to login
into a Wayland desktop environment without problems however the greeter screen
still depends on X11.

Release notes:
 * BACKWARDS-INCOMPATIBLE: SDDM now depends on Qt >= 5.3
 * BACKWARDS-INCOMPATIBLE: Display setup script is now killed if it hasn't finished within 30 seconds.
 * LICENSING: The Maldives non-free background has been replaced by a CC-BY-SA alternative
 * WAYLAND: Wayland sessions support
 * CONFIG: New sddm.conf option `XephyrPath` (defaults to `/usr/bin/Xephyr`)
 * CONFIG: new sddm.conf option `ServerArguments` (defaults to `-nolisten tcp`)
 * THEMES: Assorted improvements to the default theme
 * BUGFIX: Honor TryExec in Xsession desktop files
 * BUGFIX: Fix session startup on zsh
 * BUILD: Allow setting a custom DBUS_CONFIG_FILENAME at compile time
 * BUILD: Allow SYSTEMD_SYSTEM_UNIT_DIR to be overridden at compile time
 * BUILD: Allow QT_IMPORTS_DIR to be overridden at compile time
 * BUILD: No longer hardcode min/max UIDs, allow setting UID_MIN and UID_MAX at compile time
 * BUILD: Assorted FreeBSD fixes
 * BUILD: Fix build warnings with Qt 5.5.
 * I18N: Added Arabic, contributed by Safa Alfulaij
 * I18N: Added Hungarian, contributed by @mortein79
 * I18N: Various i18n updates and improvements
 * I18N: Full right-to-left languages support.

The list of changes is also available in our CHANGELOG file:
  https://github.com/sddm/sddm/blob/v0.12.0/ChangeLog

The SDDM team is working very hard towards SDDM 1.0.0. Want to help us? Want to join us? Found any bugs? Please file bug reports and pull requests on our Github tracker:
  https://github.com/sddm/sddm/issues

The 0.10.0 sources are hosted on Github. Please see the "INSTALL" file for build instructions.
  https://github.com/sddm/sddm/releases/tag/v0.12.0

We would like to thank the following developers for their contributions to this release:
...