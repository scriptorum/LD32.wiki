```haxe
var speed = 0.7;
var e = f.demandEntity(d.holder);
e.remove(Demand);
f.newTween(e.get(Position), { x:88, y:292 }, speed);
f.newTween(e.get(Scale), { x:0.1, y:0.1 }, speed);
f.newActionQueue()
	.delay(speed)
	.removeEntity(f.ash, e)
	.addCallback(function() { getProgress().value++; });
```
This is tweening four properties followed by the removal of the tweened entity and the incrementing of a value. The "delay" is a hack to save me from waiting for one or both of the tweens to finish. newTween() automatically turns on the flag destroyEntity, which removes the entity holding the tween when the tween completes. If I waitForProperty on the tween but its destroyed, what happens? 

```haxe
var tween1 = new Tween(e.get(Position), { x:88, y:292 }, speed);
f.newTween(e.get(Scale), { x:0.1, y:0.1 }, speed);
f.newActionQueue()
	.waitForProperty(tween1, "complete", true)
	.removeEntity(tween1.name)
	.removeEntity(f.ash, e)
	.addCallback(function() { getProgress().value++; });
```

The worst part about this is having to stop and think about these minutia, digging into Flaxen's implementation to be sure of my assumptions, and debug code when it doesn't work. I'd rather have a cleaner workflow. Here's one idea:

```haxe
f.newActionQueue()
	.tween(e.get(Position), { x:88, y:292 }, speed)
	.waitTween(e.get(Scale), { x:0.1, y:0.1 }, speed)
	.removeEntity(e)
	.call(function() { getProgress().value++; });
```

This changes several things:

* Two tween calls, tween() creates an anonymous tween that runs asynchronously and is removed when completed. Whereas waitTween() waits until the tween is complete before continuing the queue.
* The removeEntity() call no longer needs Ash to be passed in. We can assume that newActionQueue() can handle this for us.
* addCallback() has been replaced with just call(). This further tweaks the nomenclature to be the list of actions, instead of commands to modify the list.

The tween integration is nicer, but it opens up the door to other integrations. For example, `.sound()` ... how far do you want to take it? And many integrations need to be waited on, usually with `waitForProperty(prop, "complete", true)``. Perhaps add commands for automatically wrapping components into entities and performing management on that entity. Consider this interface:

```haxe
interface Completable
{
  var complete:Bool;
}
```

Then Tween implements Completable, so we can add this to the ActionQueue API:

```haxe
public function wrap(component:Completable, waitForIt = false): ActionQueue { ... }
```

This reworks our example as follows:

```haxe
	.wrap(new Tween(e.get(Position), { x:88, y:292 }, speed))
	.wrap(new Tween(e.get(Scale), { x:0.1, y:0.1 }, speed), true)
```

Both commands create entities to hold their tweens, and both entities are removed when their tween's "complete" flag goes true. The difference is the second entity holds up the action queue until this happens. The nomenclature for wrap could be further enhanced by adding it to the Flaxen object. Flaxen's version would always run asynchronously, and always destroy itself:

```haxe
public function addWrapper(component:Dynamic): Entity { ... }
```

However `f.addWrapper(new X());` is barely shorter than `f.newEntity().add(new X());`. Also people might find it confusing at Flaxen.addWrapper works on any components, but ActionQueue.wrap only works on completable components. In that case, we can omit the wrap(c,Bool) version and replace it thusly:

```haxe
public function wrap(component:Dynamic): ActionQueue { ... } // or addWrapper
public function waitForWrap(component:Completable): ActionQueue { ... } // or waitForWrapper
```

I have my reservations with this nomenclature but it could also be extended to:

```haxe
public function call(Void -> Void): ActionQueue { ... }
public function waitForCall(Void -> Bool): ActionQueue { ... }
```

And given the profusion of "waits" perhaps renaming delay to wait is also in order.

