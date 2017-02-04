Quicktime events are events where the player gets presented with a keyboard and arrow keys they have to tap to perform an action. 

* Only one quicktime event can be active at a time.
* The user cannot move or use any movement keys during a quicktime event.

To start a quicktime event. Use the following method: ``Evt$startQuicktimeEvent(targ, numButtons, (float)preDelay, callback)``
Targ is the player UUID. numButtons is how many keys they have to tap to finish. preDelay is time in seconds before the pad shows up (set this somewhere around 1.5s to prevent SL-generated keyclicks from sitting down). callback is a callback  you will receive alongside tasks when the quicktime event is updated.

To stop the quicktime event, use the same method but specify numButtons as 0

### Callbacks
Once you set a quicktime event, your script will start receiving callbacks from script "got Evts" method EvtsMethod$startQuicktimeEvent. The method_arg()s consist of ``(int)type, (var)arg1, (var)arg2...``

The types are as follows:

| Type | Args | Description |
|---|---|---|
| EvtsEvt$QTE$APPLY | (bool)applied | Callbacks immediately when you set or remove a quicktime event. Applied is FALSE if removed, or TRUE if set |
| EvtsEvt$QTE$BUTTON | (bool)success | User has tapped an arrow key button. Success is TRUE if it was the proper button, otherwise FALSE |
| EvtsEvt$QTE_END | (bool)success | The quicktime event has ended. Success will be TRUE if the user pressed all the needed buttons. |
