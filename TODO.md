* ~~User filtering~~ -- **aavci**
    * ~~MinimumUid~~
    * ~~MaximumUid~~
    * ~~HideUsers~~
    * ~~HideShells~~

* ~~Instead of waitForFinished use finished signal in Authenticator~~ -- **aavci** 

* ~~Greeter becomes a zombie process  after login~~ -- **aavci**

* ~~Find an unused display automatically~~ -- **aavci**

* ~~Find an unused virtual terminal automatically~~ -- **aavci**

* ~~Implement fast user switching~~ -- **aavci**

* Implement org.freedesktop.DisplayManager -- **aavci**
    * DisplayManager
        * AddSeat
        * AddLocalXSeat
        * SeatAdded
        * SeatRemoved
        * SessionAdded
        * SesssionRemoved
        * ~~Seats~~
        * ~~Sessions~~
    * DisplayManager.Seat
        * ~~SwitchToGreeter~~
        * SwitchToUser
        * SwitchToGuest
        * Lock
        * ~~CanSwitch~~
        * ~~HasGuestAccount~~
        * ~~Sessions~~
    * DisplayManager.Session
        * Lock
        * ~~Seat~~
        * ~~UserName~~

* aseigo: reloading config on startup might be a reasonable idea .. a file watch with automatic reload would be killer, though.

* Make power management backend selection a runtime choice (can look into razor-qt, needs to find which dbus service is available)

* Add support for .dmrc files with the default session, https://help.gnome.org/admin/gdm/2.32
/configuration.html.en#userconfig
    * Add preferred session and language properties to user model
    * Read .dmrc files when creating the user model
    * Modify themes to respect users preferred session and language
    * Update .dmrc file upon login
 
* Check for which environments variables should be set and how. There is not much documentation about this. we probably need to read kdm/lightdm source code to find out.

* Implement theme.conf.user overriding.

* Login animation/transition

* ~~Convert the bug entry for ubuntu to a wiki entry~~ -- **aavci**, **DistantThunder**

* Suspend on lid close. Not needed for SystemD but for everyone else it's really useful. should be implemented using org.freedesktop.UPower.LidIsClosed property changed.

* Translations...
  Themes use qsTr() for translatable strings, provides translations in .qm format, in a folder pointed by a Translations entry, translations are in locale format e.g tr_TR.qm for turkish
  We need to provide a way to trigger text reload when locale changes
  
* Make PAM optional needed for slackware users and find out how did they manage to have so little memory footprint (the screenshot showed around 200KB \o/)
  Use /etc/passwd, /etc/shadow to authenticate the user

* Think about using plasma package format for themes, brings GHNS, consistency etc. also investigate qmlbundle format for ideas

* Split some classes into a lib (Configuration, {User/Screen/Session/Theme}Models, Messages, etc) with public headers. Make ServerPath, XauthPath, AuthDir etc. compile time options in Constants.h.in.

* Investigate how to run QtQuick2 in xephyr

* Bodega server integration, there seems to be some work on plasma integration

* Maui theme needs a better top panel, icons are not pretty either (a mockup with nice power buttons. http://2.bp.blogspot.com/-Vg8r4E0SWdA/USqdeYRhs6I/AAAAAAAACNI/b_UauHZ-KdM/s1600/more-users-test-sys-buttons-active-logo.png)

* Use a custom settings class, because current one looses comments. OTOH, don't want to re-invent the wheel

* Wayland system compositor support

* XDMCP support

* Remote VNC/RDP support

* Fingerprint reader hardware support with custom pam stack etc.

* Need to register greeter session seperately

* Guest login support. User is created on the fly with a home directory in /var/??* somewhere. Everything removed afterwards

* On screen keyboard using preferably maliit (how does it work* how do we set which interface to use)

* LDAP support

* Automatic multi-seat support (integrated with systemd, should be optional)

* Default to QT5 build when available, fallback to Qt4 (may want to force Qt4 through a cmake flag)

* Plasma theming, probably can be done on the theme/qml level

* Always go through the PAM, Comments we got from d_ed on mail:
  Checking gid's isn't a robust solution.
  Imagine a PAM setup  that starts with "auth sufficient pam_usb.so ", 
  i.e "if I have a special signed USB key" don't prompt me for the password." then in my greeter I want to know that.

  Also if your autologin user doesn't go through pam (and in particular "@include common-session") you'll have problems.
  pam_umask, man_winbind, pam_xdg_support, pam_ck_connector and possibly pam_gnome_keyring  won't get run.

  Some of these are quite important.
  
  That's why the LightDM code goes through PAM all the time including for checking the nopasswdlogin group.

* Session hooks (scripts to run pre-x, post-x,pre-session,post-session, logout ). Essential in corporate deployment (apparently)

* PAM support for more than login(username, password). Mimicing the whole PAM conversation to/from the greeter makes writing themes a lot more difficult, but it needs doing if you have multiple password prompts. Passive prompts (fingerprint etc) are more difficult. 
  Branch (to be merged) of LightDM-KDE shows a login button rather than a password prompt if the user is in the nopasswd group / doesn't need a password. LightDM supports starting a PAM conversation, and aborting straight away so you can see what prompts are needed. 

* ~~You're missing setting some envs. If you don't set GDMSESSION (for example) you break gnome. Yes it's entirely their fault, but it's still becomes our problem. DESKTOP_SESSION too.~~ -- **aavci**

* Integrate accounts service, fix/workaround bugs in it, should be enabled for qt5 only. we can use plfiorini's qt addon.

* AccountsService support. You need the fallback though. In theory this means you don't need the minimumUID and such as you can query accounts service to find out if it's a system account. Based on LightDM bug reports, you still need to filtering in a config file, because some setups are weird.
