Go back to [Forum/wiki/iOS-Accessibility-API](https://github.com/freakotivity/Forum/wiki/iOS-Accessibility-API)

## Your Implementation in the Drag Done iOS App

We should integrate as much as possible! Fortunately is most of it already built in into iOS.

#### Your Users Needs

###### Thats System Settings we need to test on our app and fix if not working out of the box.

- Physical and Motor: Switch Control
- Vision: VoiceOver, Low Vision Accommodations and Reduce Motion

###### This the app should be capable of with out one of the Accessibility Settings switched on.
- Mental Illness/Dissorder: VoiceOver and textLabel on the Tasks

### Vision

#### VoiceOver cheat sheet

###### VoiceOver Gestures that should be there even if VoiceOver is not activated

- Tap: select and speak
- Double tap: activate

###### Gestures that should be that should override conflicting gestures when VoiceOver is active

- Swipe right: select and speak the next element 
- Three finger swipe: scroll

#### Low vision accommodations

blabla

#### Reduce Motion

The Tasks drop in animation has to be overwritten when Reduced Motion is activated.

***

