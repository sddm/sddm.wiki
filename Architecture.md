This document is intended to be design document for the next version of SDDM.

From start SDDM was designed to be as simple as possible architecture-wise. But during the very fast initial development phase lots of features went into the code pretty quickly and some of the initial design lost some of its meaning. Also our knowledge and understanding of the whole process has evolved considerably. 

Now as the feature-set grows and code complexity increases we need to keep things documented to make contribution and maintenance easier. With this document we aim to make a clear definitions of responsibilities of all pieces.

Another reason for a new design is to make SDDM more future-proof for the things coming like systemd and wayland.

SDDM consists of two main parts: daemon (aka backend) and greeter (aka frontend).

# Daemon

Below are the responsibilities of the daemon.

## Seat management
From [freedesktop](http://www.freedesktop.org/wiki/Software/systemd/multiseat):

  > A seat consists of all hardware devices assigned to a specific workplace. It consists of at least one graphics device, and usually also includes keyboard, mouse. It can also include video cameras, sound cards and more.

  Setting up and tearing down seats as they come and go. Managing display managers or session compositors on the seats. This feature depends on systemd login manager interface and can be seperately turned on and off. When this interface is not available we can fall back to regular single seat mode. This feature doesn't have to be existing from start, can be added in the feature.

## Display management
  
This means running the server on X or running a system compositor on Wayland. On wayland daemon may also double as the system compositor.

## Power management.
Executing shutdown, suspend, hibernate commands received from user interface. These commands are actually executed by a backend. Current backends are systemd login manager backend and upower backend. There can also be null backend when we simply want to discard the commands, for example when in test mode.

## Signal management.
  Handling POSIX signals like SIGTERM etc and appropiately tearing down greeters/sessions.

handleall the stuff like bringing the display up, handling authentication, setting environment and starting up the user session. Daemon also gets user input like username and password and commands like shutdown, hibernate etc and handles these appropiately.

There can only be one instance of the daemon at the same time.

# Greeter

Greeter is mainly responsible for displaying the user interface. User interfaces are based on[QML](http://en.wikipedia.org/wiki/QML). Also with SDDM we provide some ready components to ease creation of user interfaces. These components include a combobox, a textbox, a picture box and some others.

Greeter also takes commands like login, shutdown, reboot etc. and transfers these to the daemon.