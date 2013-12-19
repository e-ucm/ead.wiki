Behaviors relates actor's events (a click, a variable changed, some time passed) with triggered actions. Each scene element has a list of behaviors, that in JSON is represented like this:

```javascript
...
behaviors: [
    {
        event: ...,
        action: ...
    },
    ...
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

### Sequencing

We will not address "event collisions" until a later stage. Right now, behaviour triggering is imposed by event type (say, clicks are processed before timing by LibGDX). When multiple behaviours can be triggered at the same time, triggering of one event may 

At a later stage, we might want to implement a mark/sweep kind of event handling, where event trigger evaluation is separate from the actual behaviour taking place. This could be combined with a priority queue.
