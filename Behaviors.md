Behaviors relates actor's events (a click, a variable changed, some time passed) with triggered actions. Each scene element has a list of behaviors, that in JSON is represented like this:

```javascript
...
behaviors: [
    // Behavior #1 
    {
        event: ...,
        action: ...
    }
]
...
```
There is an [available list of behaviors in the wiki](https://github.com/e-ucm/ead/wiki/Actions). Regarding the events, in eAdventure, we define the following events:

## Touch
* class: touch
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/behaviors/touch.json?source=cc)

Represents a touch/click event. Includes: touch down, touch up, mouse moved, scrolled, mouse entered, mouse exited...

## Time
* class: time
* [JSON Schema](https://github.com/e-ucm/ead/blob/master/schema/src/main/resources/behaviors/time.json?source=cc)

Represents an event that is produced after some time. It's possible to set how many times the event repeats (a number of times or infinite times).
