Welcome to the Spotify-Alarm wiki!

### Issues

* Alarm is triggered immediately if the set time has already occurred today. Added a condition to add a day if that is the case.

* Using _alarmManager.set(...)_ was not consistently triggering the alarm as needed. Found in the documentation -

    _Beginning with API 19 (KITKAT) alarm delivery is inexact: the OS will shift alarms in order to minimize wakeups and battery use. There are new APIs to support applications which need strict delivery guarantees; see setWindow(int, long, long, PendingIntent) and setExact(int, long, PendingIntent)._

    Switching to setExact fixed it.

* RingtonePlayer must return _START_NOT_STICKY_ to ensure that the alarm is reset at each instance

* Having multiple classes with receiver (even in a separate folder) lead to the receiver class not being read and crashing the app