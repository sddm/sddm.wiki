    - Missing
    * Working in progress
    + Done

    * User filtering
      + minimumUid
      + maximumUid
      * hideUsers=nobody nobody4 noaccess 
      * hideShells=/bin/false /usr/sbin/nologin
    - Accounts Service
    - LDAP
    - Guest support
    + Auto login
    - User switching
    - org.freedesktop.DisplayManager

    + Power management

    - XDMCP
    - Remote vnc/rdp
    - On screen keyboard
    - HW/biometrics integration

* Fix logout-login bug -> caused systemd-198, doesn't exist in systemd-197

* KDE startup bug in test mode

* Pick up qt5 when available, fallback to qt4 gracefully
* Translatable messages (%host, %domainname?)
* Qt5 test mode (test xnest, xepyhr doesn't support glx)
* X RandR based display management
* Theme customization
* A barebones theme
