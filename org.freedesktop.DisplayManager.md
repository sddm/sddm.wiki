There still unimplemented parts but user switching, session etc are working with KDE master now, so we don't need to implmented rest for now. If needed rest can be implemented.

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