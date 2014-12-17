#### [`EventHandler.user.js`](../blob/master/Miscellaneous/EventHandler.user.js)
---

Constructor/library to add, search through and remove event listeners. Supports adding and removing multiple types of events simultaneously.

#### Notes

This constructor can only handle events added using the constructor. It cannot be used to access listeners delegated through other means.

#### Chaining

Methods can be chained until the selection is cleared by either .remove() or .output().

## Usage

#### Initialization

```javascript
var Events = new EventHandler();
```

#### Outputting events

```javascript
Events.output();
```
Returns an Array of event listeners in the current search selection; matches all event listeners if no search has been run

#### Set the selector to handle

```javascript
Events.selector(selector);
```
If unset, defaults to document

#### Add an event

```javascript
Events.add('type1 type2', 'namespace', listener, useCapture);
```
Add event listeners of 'type1' and 'type2' with the listener 'listener', the namespace 'namespace' and the useCapture value 'useCapture' to last selector

#### Remove an event

```javascript
Events.remove();
```
Removes all event listeners in the current search selection; defaults to last selector

```javascript
Events.remove('type1 type2', 'namespace', listener, useCapture);
```
Removes event listeners of 'type1' and 'type2' with the listener 'listener', the namespace 'namespace' and the useCapture value 'useCapture' from last selector

#### Search methods

```javascript
Events.getAllEvents();
```
Gets all existing event listeners

```javascript
Events.getEventsBySelector(selector);
```
Gets existing event listeners on the selector

```javascript
Events.getEventsByType('type');
```
Gets existing event listeners of type 'type'

```javascript
Events.getEventsByName('namespace');
```
Gets existing event listeners with the namespace 'namespace'

```javascript
Event.getEventsByListener(listener);
```
Gets existing event listeners with the listener 'listener'

#### Chaining examples

```javascript
Events.selector(document.getElementById('someID')).add( /* Some event */ );
```
Add Some event to #someID

```javascript
Events.selector(document.getElementById('someID')).remove( /* Some event */ );
```
Remove Some event from #someID

```javascript
Events.getEventsBySelector(document.getElementById('someID')).getEventsByName('myEvents').output();
```
Return all listeners on #someID with the name 'myEvents'

```javascript
Events.getEventsByName('myEvents').getEventsByType('click').remove();
```
Remove all listeners with the name 'myEvents' and type 'click'