## What is A Plug-In Module
A plug-in module is any component that can interface with Athena or the Sapphire Framework after it's initial install. It can be anything from a skill, a 3rd party app, a replacement for a core feature, etc. In order to interface with Athena and the Sapphire Framework there are a number of requirements that need to be implemented, and there are optional inclusions that change how a plug-in is used by the assistant.

## Plug-In Module Requirements
Android is designed with both security and power efficiency in mind, and this causes a lot of issues for developers not familiar with the system. In order to interface with a plug-in module these things must be implemented in your Android application, otherwise it won't be able to be used by Athena or the Sapphire Framework. These requirements allow applications to be started and run in the background without user notification, so be conscious of what you are doing in your plug-in so that you do not negatively impact the user.

* must implement "action.athena.skill.INITIALIZE" intent-filter
* must implement onBind() to send a PendingIntent to CoreService
  * Because Android imposes restrictions on background services, the Sapphire Framework uses onBind as a way to start dead services, and the returned PendingIntent can be used to start them on demand. Without this design there would be no way to run background services, and whatever is being done would required being user visible
* must retain the ID, and set action to "action.athena.core.PENDING_INTENT (this can probably be reduced to just the ID)
