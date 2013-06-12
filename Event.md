## `class Event`
> `[[module omega]]`
> wraps [omicron::Event](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomicron_1_1_event.html)

Encapsulates information about input events.
Input events are explained in more detail [here](https://code.google.com/p/omicron-sdk/wiki/EventReference).
This class is used within the context of an event handler function, registered through the `setEventFunction` call. The `EventType`, `EventFlags`, `EventExtraDataType`, `ServiceType` are together with the event class. They encapsulate the [omicron::EventBase::Type](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomicron_1_1_event_base.html#af95879546c1e3486d8b26c24e787dc53) [ http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomicron_1_1_event_base.html#a39f525558912d1fd57b9d0a58a5e4977 omicron::EventBase::Flags] [omicron::EventBase::ExtraDataType](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomicron_1_1_event_base.html#a91f2e2308ea1cec00fe036789a040bb9) [omicron::EventBase::ServiceType](http://omegalib.googlecode.com/svn/refdocs/trunk/html/classomicron_1_1_event_base.html#ab1f3e0a5d901729bf93e3b5ff37a54be) C++ Enumerations.

### Methods


Method(s)| Description
|---|---|
`isKeyDown(key)`, `isKeyUp(key)`| 
`isButtonDown(button)`, `isButtonUp(button)`| 
`getAxis(index)`| Gets the value for the specified axis (if available) Non available axes return 0 by default.
`getSourceId()`| 
`getType()`| 
`getServiceType()`| 
`getPosition()`,	`getOrientation()`| 
`isProcessed()`| Returns `True` if this event has already been handled somewhere else
`setProcessed()`| Marks this event as processed

### Event types

The method `getType()` returns a value from the `EventType` enumeration. The `EventType` enumeration contains the following values: `Select`, `Toggle`, `ChangeValue`, `Update`, `Move`, `Down`, `Up`, `Trace`, `Connect`, `Untrace`, `Disconnect`, `Click`, `Zoom`, `Split`, `Rotate`, `Null`

For more information about event types read the [Event reference page](https://code.google.com/p/omicron-sdk/wiki/EventReference) of the omicron SDK

### Event flags

The methods `isKeyDown()`, `isKeyUp()`, `isButtonDown()`, `isButtonUp()` return a value from the `EventFlags` enumeration. The `EventFlags` enumeration contains the following values: `Left`, `Middle`, `Right`, `Button1`, `Button2`, `Button3`, `Button4`, `Button5`, `Button6`, `Button7`, `SpecialButton1`, `SpecialButton2`, `SpecialButton3`, `Ctrl`, `Alt`, `Shift`, `ButtonDown`, `ButtonUp`, `ButtonLeft`, `ButtonRight`, `Processed`, `User`

For more information about event flags read the [Event reference page](https://code.google.com/p/omicron-sdk/wiki/EventReference) of the omicron SDK

### Event service types

The method `getServiceType()` returns a value from the `ServiceType` enumeration. The `ServiceType` enumeration contains the following values: `Pointer`, `Mocap`, `Keyboard`, `Controller`, `Ui`, `Generic`, `Brain`, `Wand`, `Audio`

For more information about event service types read the [Event reference page](https://code.google.com/p/omicron-sdk/wiki/EventReference) of the omicron SDK

### Example

```python
	def handleEvent():
		e = getEvent()
		print(e.getPosition())
		if(e.isButtonDown(EventFlags.ButtonLeft)): 
			print("Left button pressed")
		if(e.isButtonDown(EventFlags.ButtonUp)): 
			print("Up button pressed")
			
	setEventFunction(handleEvent)
```

